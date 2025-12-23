# DevOps & Deployment Plan

## 1. Infrastructure Overview

```mermaid
graph LR
    Developer[Developer] -->|Push| GitHub[GitHub Repo]
    GitHub -->|Trigger| Actions[GitHub Actions]
    Actions -->|Build & Test| Vercel[Vercel Edge]
    Vercel -->|Deploy| Production[Production App]
    Production --> Supabase[Supabase Cloud]
    Vercel --> Staging[Staging Env]
```

## 2. Environments

### 2.1 Environment Strategy

| Environment | Purpose | URL | Branch | Auto-Deploy |
|-------------|---------|-----|--------|-------------|
| **Development** | Local dev | localhost:3000 | N/A | Manual |
| **Preview** | PR reviews | `pr-123.vercel.app` | Feature branches | Auto (on PR) |
| **Staging** | Pre-production testing | `staging.piso-planner.app` | `develop` | Auto |
| **Production** | Live app | `piso-planner.app` | `main` | Manual approval |

### 2.2 Environment Variables

```bash
# .env.local (Development)
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ... # Server-side only

# Phase 3 additions
OPENAI_API_KEY=sk-...
NEXT_PUBLIC_ANALYTICS_ID=G-...
```

**Security**: Never commit `.env` files. Use Vercel Environment Variables for production.

## 3. CI/CD Pipeline

### 3.1 GitHub Actions Workflow

```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    needs: lint
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run test:ci
      - name: Upload coverage
        uses: codecov/codecov-action@v4

  build:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run build
      - name: Check bundle size
        run: npm run analyze

  deploy-staging:
    if: github.ref == 'refs/heads/develop'
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          scope: staging

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: production
      url: https://piso-planner.app
    steps:
      - uses: actions/checkout@v4
      - uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

### 3.2 Vercel Configuration

```json
// vercel.json
{
  "buildCommand": "npm run build",
  "devCommand": "npm run dev",
  "installCommand": "npm ci",
  "framework": "nextjs",
  "regions": ["sin1"], // Singapore (closest to PH)
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        {
          "key": "X-Frame-Options",
          "value": "DENY"
        },
        {
          "key": "X-Content-Type-Options",
          "value": "nosniff"
        },
        {
          "key": "Referrer-Policy",
          "value": "strict-origin-when-cross-origin"
        }
      ]
    }
  ]
}
```

## 4. Database Migrations

### 4.1 Migration Strategy

- **Tool**: Supabase CLI + SQL migrations
- **Versioning**: Migrations stored in `/supabase/migrations/`
- **Process**:
  1. Develop migration locally
  2. Test on staging
  3uto-apply to production on merge

### 4.2 Example Migration Workflow

```bash
# Create migration
supabase migration new add_recurring_transactions

# Apply to local
supabase db reset

# Push to staging
supabase db push --db-url $STAGING_DATABASE_URL

# Push to production (after approval)
supabase db push --db-url $PRODUCTION_DATABASE_URL
```

### 4.3 Rollback Plan

```sql
-- Every migration has a corresponding down.sql
-- Example: 20240115_add_recurring_transactions_down.sql
ALTER TABLE transactions DROP COLUMN is_recurring;
```

## 5. Monitoring & Observability

### 5.1 Application Monitoring

- **Tool**: Vercel Analytics (built-in)
- **Metrics**: Core Web Vitals, Error Rate, Page Load Times

### 5.2 Error Tracking

- **Tool**: Sentry
- **Setup**:

```typescript
// sentry.client.config.ts
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.VERCEL_ENV || 'development',
  tracesSampleRate: 1.0,
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});
```

### 5.3 Database Monitoring

- **Supabase Dashboard**: Query performance, slow queries, connection pool
- **Alerts**: Email if query time > 500ms or connection pool > 80%

### 5.4 Uptime Monitoring

- **Tool**: UptimeRobot (free tier)
- **Check**: `/api/health` endpoint every 5 minutes
- **Alerts**: Email + Telegram if down for > 2 minutes

```typescript
// app/api/health/route.ts
export async function GET() {
  const supabase = createClient();
  const { error } = await supabase.from('profiles').select('id').limit(1);
  
  if (error) {
    return Response.json({ status: 'unhealthy', db: 'down' }, { status: 503 });
  }
  
  return Response.json({ status: 'healthy', db: 'up' });
}
```

## 6. Backup & Disaster Recovery

### 6.1 Database Backups

- **Automated**: Supabase daily backups (7-day retention on free tier, 90 days on Pro)
- **Manual**: Weekly exports to encrypted S3 bucket

### 6.2 Code Backups

- **GitHub**: Primary repository
- **Mirror**: GitLab (automated daily sync)

### 6.3 Recovery Time Objectives (RTO)

- **Database**: < 1 hour (restore from Supabase backup)
- **Application**: < 15 minutes (redeploy from main branch)

## 7. Scaling Strategy

### 7.1 Frontend (Vercel)

- **Auto-scaling**: Vercel Edge Network handles traffic spikes automatically
- **Expected Load**: 1,000 concurrent users → No action needed
- **10,000+ users**: Upgrade to Vercel Pro

### 7.2 Database (Supabase)

- **Free Tier Limits**: 500 MB storage, 2 GB egress
- **Phase 1-2**: Free tier sufficient
- **Phase 3**: Upgrade to Pro ($25/month) for:
  - 8 GB storage
  - 50 GB egress
  - Point-in-Time Recovery

### 7.3 Caching Strategy

- **Static Assets**: CDN caching (Vercel Edge)
- **API Responses**: Stale-While-Revalidate for analytics

```typescript
export const revalidate = 300; // Cache for 5 minutes
```

## 8. Security Hardening

### 8.1 Secrets Management

- **Never commit**: API keys, database passwords
- **Use**: Vercel Environment Variables (encrypted at rest)
- **Rotation**: Quarterly key rotation for production

### 8.2 Dependency Scanning

```yaml
# .github/workflows/security.yml
- name: Run Snyk Security Scan
  uses: snyk/actions/node@master
  env:
    SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### 8.3 SSL/TLS

- **Certificate**: Auto-provisioned by Vercel (Let's Encrypt)
- **HTTPS**: Enforced (HTTP redirects to HTTPS)

## 9. Release Process

### 9.1 Semantic Versioning

- **Format**: `MAJOR.MINOR.PATCH` (e.g., `1.0.0`)
- **Phase 1 Launch**: `1.0.0`
- **Phase 2 Features**: `2.0.0`
- **Bug Fixes**: `1.0.1`, `1.0.2`, etc.

### 9.2 Release Checklist

```markdown
- [ ] All tests passing
- [ ] Changelog updated
- [ ] Database migrations tested on staging
- [ ] Performance budget met (Lighthouse > 90)
- [ ] Security scan passed
- [ ] Manual smoke test on staging
- [ ] Product owner approval
- [ ] Tag release in GitHub
- [ ] Deploy to production
- [ ] Monitor error rates for 1 hour
- [ ] Announce release (if user-facing changes)
```

## 10. Cost Estimation

| Service | Tier | Monthly Cost | Notes |
|---------|------|--------------|-------|
| **Vercel** | Hobby | $0 | Free for personal projects |
| **Supabase** | Free | $0 | < 500 MB, 2 GB egress |
| **Domain** | Namecheap | $12/year | `piso-planner.app` |
| **Monitoring** | UptimeRobot Free | $0 | 50 monitors |
| **Total Phase 1** | | **$1/month** | |
| **Phase 3 (Pro)** | | **~$50/month** | Vercel Pro + Supabase Pro |
