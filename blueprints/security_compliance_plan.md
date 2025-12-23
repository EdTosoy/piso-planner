# Security & Compliance Plan

## 1. Executive Summary

Piso Planner handles sensitive financial data and must adhere to strict security standards. This document outlines authentication, authorization, data protection, and compliance strategies.

## 2. Authentication & Authorization

### 2.1 Authentication Strategy

- **Provider**: Supabase Auth (GoTrue)
- **Methods**: Email/Password (Phase 1), Optional Social OAuth (Phase 2+)
- **Session Management**: JWT tokens with 1-hour expiry, refresh tokens for 30-day validity
- **MFA**: Optional Two-Factor Authentication (Phase 2)

### 2.2 Row Level Security (RLS) Policies

All database tables enforce strict RLS policies.

#### Profiles Table

```sql
-- Users can only view and edit their own profile
CREATE POLICY "Users view own profile"
  ON public.profiles FOR SELECT
  USING (auth.uid() = id);

CREATE POLICY "Users update own profile"
  ON public.profiles FOR UPDATE
  USING (auth.uid() = id);
```

#### Transactions Table

```sql
-- Users can only access their own transactions
CREATE POLICY "Users view own transactions"
  ON public.transactions FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users insert own transactions"
  ON public.transactions FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own transactions"
  ON public.transactions FOR UPDATE
  USING (auth.uid() = user_id);

CREATE POLICY "Users delete own transactions"
  ON public.transactions FOR DELETE
  USING (auth.uid() = user_id);
```

#### Goals Table

```sql
CREATE POLICY "Users manage own goals"
  ON public.goals FOR ALL
  USING (auth.uid() = user_id);
```

### 2.3 API Route Protection

All custom API routes validate authentication:

```typescript
// middleware.ts
export async function middleware(request: NextRequest) {
  const supabase = createServerClient(request);
  const { data: { session } } = await supabase.auth.getSession();
  
  if (!session) {
    return NextResponse.json(
      { error: { code: 'UNAUTHORIZED', message: 'Not authenticated' } },
      { status: 401 }
    );
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: ['/api/analytics/:path*', '/api/tips/:path*', '/api/ai/:path*']
};
```

## 3. Data Protection

### 3.1 Encryption

- **In Transit**: All connections use HTTPS/TLS 1.3
- **At Rest**: Supabase PostgreSQL encrypts data at rest using AES-256
- **Sensitive Fields**: User passwords are hashed using bcrypt (handled by Supabase Auth)

### 3.2 Data Retention

- **User Data**: Retained until account deletion
- **Soft Deletes**: Transactions and goals are archived, not hard-deleted (for 90 days)
- **Logs**: API logs retained for 30 days for debugging

### 3.3 Data Backup

- **Automated Backups**: Supabase performs daily automated backups with 7-day retention
- **Point-in-Time Recovery**: Enabled on production database

## 4. Input Validation & Sanitization

### 4.1 Client-Side Validation

Using Zod schemas for type-safe validation:

```typescript
import { z } from 'zod';

export const TransactionSchema = z.object({
  amount: z.number().positive().max(999999999),
  type: z.enum(['income', 'expense']),
  category: z.string().min(1).max(50),
  note: z.string().max(500).optional(),
  date: z.string().datetime()
});
```

### 4.2 SQL Injection Prevention

- All queries use **parameterized statements** via Supabase client
- Never concatenate user input directly into SQL

### 4.3 XSS Prevention

- React's JSX automatically escapes output
- Sanitize user notes using DOMPurify before rendering

## 5. Compliance

### 5.1 GDPR Compliance (if serving EU users)

**Right to Access**: Users can export all their data via Settings
**Right to Deletion**: Account deletion permanently removes all user data after 90-day grace period
**Data Portability**: Export feature provides JSON dump of all user data

```typescript
// Export user data
GET /api/user/export
Response: {
  profile: Profile,
  transactions: Transaction[],
  goals: Goal[]
}
```

### 5.2 Data Privacy Policy Requirements

- **Transparency**: Privacy policy clearly states what data is collected
- **Third-Party Sharing**: No data is shared with third parties except:
  - OpenAI (for AI features, anonymized)
  - Analytics providers (anonymized metrics only)

### 5.3 PCI Compliance

- **No Card Storage**: App does not handle credit card transactions directly
- If payment features are added (Phase 3+), use Stripe/PayPal (PCI-compliant processors)

## 6. Security Monitoring

### 6.1 Audit Logging

Track sensitive operations:

- Login attempts (successful and failed)
- Account changes (email, password)
- Large transactions (> ₱10,000)

```sql
CREATE TABLE public.audit_logs (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES public.profiles(id),
  action text NOT NULL,
  metadata jsonb,
  ip_address inet,
  created_at timestamp with time zone DEFAULT now()
);
```

### 6.2 Anomaly Detection

- Monitor for unusual transaction patterns (e.g., 50+ transactions in 1 minute)
- Alert users of login from new devices/locations

## 7. Incident Response Plan

### 7.1 Data Breach Protocol

1. **Detect**: Automated alerts via Supabase monitoring
2. **Contain**: Immediately revoke compromised tokens, force password reset
3. **Notify**: Inform affected users within 72 hours (GDPR requirement)
4. **Remediate**: Patch vulnerability, review logs

### 7.2 Responsible Disclosure

- Security contact: <security@piso-planner.app>
- Bug bounty program (Phase 3)

## 8. Security Checklist

- [x] RLS policies on all tables
- [x] HTTPS enforced
- [x] JWT token expiry set
- [x] Input validation on all forms
- [x] XSS protection via React
- [x] SQL injection prevention (parameterized queries)
- [ ] CSP headers configured (Phase 1)
- [ ] CORS restricted to production domain
- [ ] Rate limiting on API routes
- [ ] MFA option for users (Phase 2)
- [ ] Security audit by third party (Pre-launch)
