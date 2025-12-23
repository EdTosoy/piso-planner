# Testing Strategy & Quality Assurance Plan

## 1. Testing Pyramid

```
                    /\
                   /  \
                  / E2E \ 
                 /______\
                /        \
               / Integr.  \
              /____________\
             /              \
            /  Unit Tests    \
           /                  \
          /____________________\
```

- **Unit Tests**: 70% coverage target
- **Integration Tests**: 20% coverage
- **E2E Tests**: 10% coverage (critical user paths)

## 2. Unit Testing

### 2.1 Framework

- **Jest** for test runner
- **React Testing Library** for component tests
- **@testing-library/user-event** for user interactions

### 2.2 What to Test

#### Utility Functions

```typescript
// lib/utils/currency.test.ts
describe('formatCurrency', () => {
  it('formats Philippine Peso correctly', () => {
    expect(formatCurrency(1000)).toBe('₱1,000.00');
  });
  
  it('handles negative values', () => {
    expect(formatCurrency(-500)).toBe('-₱500.00');
  });
});
```

#### Store Logic (Zustand)

```typescript
// store/useTransactionStore.test.ts
import { renderHook, act } from '@testing-library/react';
import { useTransactionStore } from './useTransactionStore';

describe('useTransactionStore', () => {
  it('adds transaction correctly', () => {
    const { result } = renderHook(() => useTransactionStore());
    
    act(() => {
      result.current.addTransaction({
        amount: 500,
        type: 'expense',
        category: 'Food'
      });
    });
    
    expect(result.current.transactions).toHaveLength(1);
    expect(result.current.transactions[0].amount).toBe(500);
  });
});
```

#### Components

```typescript
// components/TransactionCard.test.tsx
import { render, screen } from '@testing-library/react';
import TransactionCard from './TransactionCard';

describe('TransactionCard', () => {
  it('renders transaction details', () => {
    const transaction = {
      id: '1',
      amount: 250,
      type: 'expense',
      category: 'Food',
      date: '2024-01-15'
    };
    
    render(<TransactionCard transaction={transaction} />);
    
    expect(screen.getByText('₱250.00')).toBeInTheDocument();
    expect(screen.getByText('Food')).toBeInTheDocument();
  });
  
  it('applies correct styling for expense', () => {
    const transaction = { type: 'expense', amount: 100 };
    const { container } = render(<TransactionCard transaction={transaction} />);
    
    expect(container.querySelector('.text-red-500')).toBeInTheDocument();
  });
});
```

## 3. Integration Testing

### 3.1 API Route Tests

```typescript
// app/api/analytics/summary/route.test.ts
import { GET } from './route';
import { createMocks } from 'node-mocks-http';

describe('/api/analytics/summary', () => {
  it('returns correct summary for weekly period', async () => {
    const { req } = createMocks({
      method: 'GET',
      query: { period: 'week' }
    });
    
    const response = await GET(req);
    const data = await response.json();
    
    expect(data).toHaveProperty('total_income');
    expect(data).toHaveProperty('total_expenses');
  });
});
```

### 3.2 Database Integration Tests

```typescript
// lib/supabase/transactions.test.ts
import { createClient } from '@/lib/supabase/server';
import { addTransaction } from './transactions';

describe('Transaction Database Operations', () => {
  let supabase;
  
  beforeAll(() => {
    supabase = createClient();
  });
  
  it('inserts transaction and retrieves it', async () => {
    const newTransaction = {
      amount: 1000,
      type: 'income',
      category: 'Salary'
    };
    
    const inserted = await addTransaction(newTransaction);
    expect(inserted.id).toBeDefined();
    
    const { data } = await supabase
      .from('transactions')
      .select()
      .eq('id', inserted.id)
      .single();
      
    expect(data.amount).toBe(1000);
  });
});
```

## 4. End-to-End (E2E) Testing

### 4.1 Framework

- **Playwright** (fast, reliable, multi-browser)

### 4.2 Critical User Journeys

#### Test 1: Sign Up & First Transaction

```typescript
// e2e/onboarding.spec.ts
import { test, expect } from '@playwright/test';

test('user can sign up and log first transaction', async ({ page }) => {
  await page.goto('/signup');
  
  // Sign up
  await page.fill('[name="email"]', 'test@example.com');
  await page.fill('[name="password"]', 'SecurePassword123!');
  await page.click('button[type="submit"]');
  
  // Should redirect to dashboard
  await expect(page).toHaveURL('/dashboard');
  
  // Add transaction
  await page.click('[aria-label="Add Transaction"]');
  await page.fill('[name="amount"]', '500');
  await page.click('[data-category="Food"]');
  await page.click('button:has-text("Save")');
  
  // Verify transaction appears
  await expect(page.locator('text=₱500.00')).toBeVisible();
});
```

#### Test 2: Goal Creation & Progress

```typescript
test('user can create and track goal', async ({ page }) => {
  await page.goto('/goals');
  
  await page.click('button:has-text("New Goal")');
  await page.fill('[name="name"]', 'Emergency Fund');
  await page.fill('[name="target_amount"]', '50000');
  await page.click('button:has-text("Create")');
  
  // Verify goal appears with 0% progress
  await expect(page.locator('text=Emergency Fund')).toBeVisible();
  await expect(page.locator('text=0%')).toBeVisible();
});
```

## 5. Visual Regression Testing

### 5.1 Tool

- **Chromatic** (Storybook + Visual Regression)

### 5.2 Components to Monitor

- Dashboard layout
- Charts and graphs
- Transaction forms
- Goal cards

## 6. Performance Testing

### 6.1 Metrics

- **Lighthouse Score**: Target 90+ for Performance, Accessibility, Best Practices
- **Core Web Vitals**:
  - LCP (Largest Contentful Paint): < 2.5s
  - FID (First Input Delay): < 100ms
  - CLS (Cumulative Layout Shift): < 0.1

### 6.2 Load Testing

```bash
# Using Artillery
artillery quick --count 100 --num 10 https://piso-planner.app/api/analytics/summary
```

Expected: 95% of requests complete in < 500ms

## 7. Accessibility Testing

### 7.1 Automated Tools

- **axe-core** (integrated in Jest)
- **eslint-plugin-jsx-a11y**

```typescript
// Example accessibility test
import { axe } from 'jest-axe';

test('Dashboard has no accessibility violations', async () => {
  const { container } = render(<Dashboard />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### 7.2 Manual Testing

- Screen reader testing (NVDA, VoiceOver)
- Keyboard navigation (all features accessible via Tab/Enter)
- Color contrast validation (WCAG AA standard)

## 8. Test Coverage Goals

| Phase | Unit | Integration | E2E |
|-------|------|-------------|-----|
| Phase 0 | 60% | 40% | 0% |
| Phase 1 | 70% | 50% | 3 critical paths |
| Phase 2 | 75% | 60% | 5 paths |
| Phase 3 | 80% | 70% | 8 paths |

## 9. CI/CD Integration

### 9.1 GitHub Actions Workflow

```yaml
name: Test Suite
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration
      - run: npm run test:e2e
      - run: npm run lint
```

### 9.2 Pre-commit Hooks

```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged && npm run test:unit"
    }
  }
}
```

## 10. Bug Tracking & Reporting

- **Issue Template**: All bugs must include steps to reproduce, expected vs actual behavior
- **Severity Levels**:
  - **Critical**: Data loss, security vulnerability → Fix immediately
  - **High**: Feature broken → Fix within 24h
  - **Medium**: UI glitch → Fix within 1 week
  - **Low**: Minor cosmetic issue → Backlog
