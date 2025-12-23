# Performance Optimization & Budget Plan

## 1. Performance Budget

### 1.1 Core Web Vitals Targets

| Metric | Target | Current Baseline | Priority |
|--------|--------|------------------|----------|
| **LCP** (Largest Contentful Paint) | < 2.5s | TBD | Critical |
| **FID** (First Input Delay) | < 100ms | TBD | Critical |
| **CLS** (Cumulative Layout Shift) | < 0.1 | TBD | High |
| **FCP** (First Contentful Paint) | < 1.8s | TBD | Medium |
| **TTI** (Time to Interactive) | < 3.8s | TBD | Medium |

### 1.2 Bundle Size Budget

| Asset Type | Maximum Size | Notes |
|------------|--------------|-------|
| Initial JS Bundle | < 200 KB (gzipped) | Critical path only |
| Total JS (all chunks) | < 500 KB | Code-split by route |
| CSS | < 50 KB | Tailwind purge enabled |
| Fonts | < 100 KB | Subset to Latin + basic symbols |
| Images (per page) | < 300 KB | WebP format, lazy-loaded |

## 2. Optimization Strategies

### 2.1 Code Splitting & Lazy Loading

```typescript
// app/dashboard/page.tsx
import dynamic from 'next/dynamic';

// Heavy chart library loaded only when needed
const SpendingChart = dynamic(() => import('@/components/SpendingChart'), {
  loading: () => <ChartSkeleton />,
  ssr: false // Client-side only
});

export default function Dashboard() {
  return (
    <div>
      <BalanceCard /> {/* Critical, loaded immediately */}
      <SpendingChart /> {/* Lazy-loaded */}
    </div>
  );
}
```

### 2.2 Image Optimization

```typescript
// next.config.js
module.exports = {
  images: {
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [640, 750, 828, 1080, 1200],
    imageSizes: [16, 32, 48, 64, 96],
  },
};
```

**Usage**:

```tsx
<Image 
  src="/hero.png" 
  alt="Dashboard"
  width={800}
  height={600}
  priority // For above-fold images
  placeholder="blur" // For smoother loading
/>
```

### 2.3 Database Query Optimization

**Bad**:

```typescript
// Fetches ALL transactions
const { data } = await supabase.from('transactions').select('*');
```

**Good**:

```typescript
// Paginated, indexed, and filtered
const { data } = await supabase
  .from('transactions')
  .select('id, amount, category, date')
  .eq('user_id', userId)
  .order('date', { ascending: false })
  .range(0, 49); // Only 50 latest
```

**Indexes**:

```sql
CREATE INDEX idx_transactions_user_date ON transactions(user_id, date DESC);
CREATE INDEX idx_goals_user_active ON goals(user_id) WHERE is_archived = false;
```

### 2.4 Caching Strategy

#### Static Generation (SSG)

- Landing page
- Lesson library (regenerate nightly)

#### Server-Side Rendering with Revalidation

```typescript
// app/dashboard/page.tsx
export const revalidate = 60; // Revalidate every 60 seconds

export default async function Dashboard() {
  const summary = await fetchSummary(); // Cached for 60s
  return <DashboardView summary={summary} />;
}
```

#### Client-Side Caching (React Query)

```typescript
const { data: transactions } = useQuery({
  queryKey: ['transactions'],
  queryFn: fetchTransactions,
  staleTime: 5 * 60 * 1000, // 5 minutes
  cacheTime: 10 * 60 * 1000, // 10 minutes in memory
});
```

### 2.5 Service Worker Caching (PWA)

```javascript
// public/sw.js
const CACHE_NAME = 'piso-v1';
const urlsToCache = [
  '/',
  '/dashboard',
  '/static/css/main.css',
  '/static/js/main.js'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(urlsToCache))
  );
});

// Serve from cache, fallback to network
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => response || fetch(event.request))
  );
});
```

## 3. Monitoring & Measurement

### 3.1 Real User Monitoring (RUM)

```typescript
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react';
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  );
}
```

### 3.2 Lighthouse CI

```yaml
# .github/workflows/lighthouse.yml
name: Lighthouse CI
on: [pull_request]
jobs:
  lighthouse:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run build
      - uses: treosh/lighthouse-ci-action@v10
        with:
          urls: |
            http://localhost:3000
            http://localhost:3000/dashboard
          uploadArtifacts: true
```

### 3.3 Bundle Analyzer

```bash
npm install --save-dev @next/bundle-analyzer
```

```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

module.exports = withBundleAnalyzer({
  // ...config
});
```

Run: `ANALYZE=true npm run build`

## 4. Network Optimization

### 4.1 API Response Compression

Vercel automatically enables Brotli compression.

### 4.2 Minimize API Calls

**Bad**: 3 separate calls for dashboard data

```typescript
const transactions = await fetchTransactions();
const goals = await fetchGoals();
const summary = await fetchSummary();
```

**Good**: 1 aggregated call

```typescript
const { transactions, goals, summary } = await fetchDashboardData();
```

### 4.3 Prefetching

```tsx
<Link href="/reports" prefetch>
  View Reports
</Link>
```

## 5. Mobile-Specific Optimizations

### 5.1 Reduce JavaScript Execution Time

- Use `useCallback` and `useMemo` for expensive computations
- Avoid large libraries (use lighter alternatives)

### 5.2 Touch Target Sizes

- Minimum 44x44px for all buttons (WCAG AAA compliance)

### 5.3 Reduce Layout Shifts

```css
/* Reserve space for images */
.image-container {
  aspect-ratio: 16 / 9;
  background: #f0f0f0; /* Placeholder color */
}
```

## 6. Performance Testing Checklist

- [ ] Lighthouse score > 90 on 4G throttled connection
- [ ] Page load < 3s on slow 3G
- [ ] Interaction delay < 50ms
- [ ] Bundle size within budget
- [ ] No unnecessary re-renders (React DevTools Profiler)
- [ ] Database queries < 500ms (p95)
- [ ] API responses < 200ms (p95)
