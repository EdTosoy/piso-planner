# API Specifications & Contracts

## Overview

This document defines the complete API surface for Piso Planner, including Supabase database operations, custom API routes, and third-party integrations.

## 1. Supabase Database API

### Authentication Endpoints

Handled by Supabase Auth (GoTrue).

```typescript
// Sign Up
POST /auth/v1/signup
Body: { email: string, password: string }
Response: { user: User, session: Session }

// Sign In
POST /auth/v1/token?grant_type=password
Body: { email: string, password: string }
Response: { access_token: string, refresh_token: string, user: User }

// Sign Out
POST /auth/v1/logout
Headers: { Authorization: "Bearer {access_token}" }
Response: 204 No Content
```

### Transactions API

```typescript
// Get all transactions for current user
GET /rest/v1/transactions
Headers: { Authorization: "Bearer {token}" }
Query Params: 
  - order=date.desc
  - limit=50
  - offset=0
Response: Transaction[]

// Create transaction
POST /rest/v1/transactions
Headers: { Authorization: "Bearer {token}" }
Body: {
  amount: number,
  type: 'income' | 'expense',
  category: string,
  note?: string,
  date: string (ISO),
  is_recurring?: boolean
}
Response: Transaction

// Update transaction
PATCH /rest/v1/transactions?id=eq.{uuid}
Body: Partial<Transaction>
Response: Transaction

// Delete transaction
DELETE /rest/v1/transactions?id=eq.{uuid}
Response: 204 No Content
```

### Goals API

```typescript
// Get all goals
GET /rest/v1/goals?is_archived=eq.false
Response: Goal[]

// Create goal
POST /rest/v1/goals
Body: {
  name: string,
  target_amount: number,
  current_amount?: number,
  deadline?: string
}
Response: Goal

// Update goal progress
PATCH /rest/v1/goals?id=eq.{uuid}
Body: { current_amount: number }
Response: Goal
```

## 2. Custom API Routes (Next.js)

Located in `/app/api/*`

### Analytics Endpoint

```typescript
GET /api/analytics/summary
Query Params:
  - period: 'week' | 'month' | 'year'
  - start_date?: string
  
Response: {
  total_income: number,
  total_expenses: number,
  net_savings: number,
  categories: {
    category: string,
    amount: number,
    percentage: number
  }[],
  trends: {
    date: string,
    income: number,
    expense: number
  }[]
}
```

### Smart Tips (Phase 2)

```typescript
POST /api/tips/contextual
Body: {
  last_transaction: Transaction,
  user_spending_pattern: SpendingPattern
}
Response: {
  tip_id: string,
  message: string,
  type: 'warning' | 'encouragement' | 'insight'
}
```

### Receipt OCR (Phase 3)

```typescript
POST /api/ocr/scan-receipt
Headers: { Content-Type: multipart/form-data }
Body: FormData { image: File }
Response: {
  amount: number,
  merchant?: string,
  date?: string,
  suggested_category: string,
  confidence: number
}
```

### AI Chat / RAG (Phase 3)

```typescript
POST /api/ai/chat
Body: {
  message: string,
  context: {
    recent_transactions: Transaction[],
    active_goals: Goal[]
  }
}
Response: {
  reply: string,
  suggested_actions?: Action[],
  related_lessons?: Lesson[]
}
```

## 3. TypeScript Types

```typescript
// Core Domain Types
export interface User {
  id: string;
  email: string;
  full_name: string;
  created_at: string;
  preferences?: UserPreferences;
}

export interface Transaction {
  id: string;
  user_id: string;
  amount: number;
  type: 'income' | 'expense';
  category: string;
  note?: string;
  date: string;
  is_recurring: boolean;
  created_at: string;
}

export interface Goal {
  id: string;
  user_id: string;
  name: string;
  target_amount: number;
  current_amount: number;
  deadline?: string;
  is_archived: boolean;
}

export interface Lesson {
  id: string;
  title: string;
  content: string;
  category: string;
  tags: string[];
}

// Analytics Types
export interface SpendingPattern {
  avg_daily_expense: number;
  top_categories: { category: string; total: number }[];
  saving_rate: number;
}
```

## 4. Error Handling Contract

All API endpoints follow this error format:

```typescript
interface APIError {
  error: {
    code: string;           // e.g., "VALIDATION_ERROR", "UNAUTHORIZED"
    message: string;        // Human-readable message
    details?: Record<string, any>; // Additional context
  }
}

// Example
{
  "error": {
    "code": "INSUFFICIENT_FUNDS",
    "message": "Cannot allocate to goal: exceeds available savings",
    "details": { "available": 500, "requested": 1000 }
  }
}
```

## 5. Rate Limiting & Security

- **Supabase RLS**: All database access is protected by Row Level Security policies.
- **Rate Limiting**: Custom API routes are limited to 100 requests/minute per user (using Vercel Edge Config or Upstash).
- **CORS**: Only allow requests from production domain `piso-planner.app` (configurable).

## 6. Webhooks (Future)

For integrations like bank syncing or Telegram notifications:

```typescript
POST /api/webhooks/bank-transaction
Headers: { X-Webhook-Secret: string }
Body: {
  external_id: string,
  amount: number,
  description: string,
  timestamp: string
}
```
