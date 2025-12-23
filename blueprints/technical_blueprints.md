# Technical Blueprints & Engineering Specifications

This document contains the visual and technical blueprints for the Piso Planner application. It serves as the "engineering truth" for the implementation phase.

## 1. System Context Diagram (Mermaid)

```mermaid
graph TD
    User((User))
    PisoApp[Piso Planner PWA]
    Supabase[Supabase BaaS]
    Resend[Resend/Firebase]
    OpenAI[OpenAI API]

    User -- "Logs Transactions, Sets Goals" --> PisoApp
    PisoApp -- "Auth, Database, Realtime" --> Supabase
    PisoApp -- "Push Notifications (Phase 2)" --> Resend
    PisoApp -- "Analysis / Chat (Phase 3)" --> OpenAI
    
    subgraph "Supabase Internal"
        Auth[GoTrue Auth]
        DB[(PostgreSQL)]
        Storage[Storage Buckets]
        Vector[pgvector]
        
        Auth --> DB
        DB --> Vector
    end
```

## 2. Entity Relationship Diagram (ERD)

Strict schema definition with foreign keys and relationships.

```mermaid
erDiagram
    USERS ||--o{ TRANSACTIONS : "logs"
    USERS ||--o{ GOALS : "defines"
    USERS ||--o{ NOTIFICATIONS : "receives"
    USERS ||--o{ CHALLENGES_PARTICIPATION : "joins"
    
    USERS {
        uuid id PK
        string email
        string full_name
        jsonb preferences "Settings, Theme"
        timestamp created_at
    }

    TRANSACTIONS {
        uuid id PK
        uuid user_id FK
        decimal amount
        string type "INCOME | EXPENSE"
        string category
        timestamp date
        text notes
        boolean is_recurring
    }

    GOALS {
        uuid id PK
        uuid user_id FK
        string name
        decimal target_amount
        decimal current_amount
        date deadline
        string status "ACTIVE | COMPLETED"
    }

    LESSONS {
        uuid id PK
        string title
        text content
        string category
        vector embedding "1536 dim"
    }
```

## 3. Database Schema (SQL DDL)

Copy-pasteable SQL for Supabase SQL Editor.

```sql
-- Enable necessary extensions
create extension if not exists "vector";

-- USERS (handled by Supabase Auth, but usually we need a public profile table)
create table public.profiles (
  id uuid references auth.users not null primary key,
  full_name text,
  avatar_url text,
  updated_at timestamp with time zone,
  
  constraint username_length check (char_length(full_name) >= 3)
);

-- TRANSACTIONS
create type transaction_type as enum ('income', 'expense');

create table public.transactions (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references public.profiles(id) not null,
  amount decimal(12,2) not null check (amount >= 0),
  type transaction_type not null,
  category text not null, -- e.g. 'Food', 'Transport'
  note text,
  date date default current_date not null,
  created_at timestamp with time zone default now()
);

-- GOALS
create table public.goals (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references public.profiles(id) not null,
  name text not null,
  target_amount decimal(12,2) not null check (target_amount > 0),
  current_amount decimal(12,2) default 0 check (current_amount >= 0),
  deadline date,
  is_archived boolean default false
);

-- RLS POLICIES (Security Blueprint)
alter table public.profiles enable row level security;
alter table public.transactions enable row level security;
alter table public.goals enable row level security;

-- Policy: Users can only see their own data
create policy "Users can view own transactions" 
on public.transactions for select 
using (auth.uid() = user_id);

create policy "Users can insert own transactions" 
on public.transactions for insert 
with check (auth.uid() = user_id);
```

## 4. Component Architecture (Component Tree)

Blueprint for React Component Hierarchy (`Atomic Design` inspired).

```mermaid
graph TD
    AppLayout[Layout / Shell]
    
    subgraph "Pages / Routes"
        DashboardPage
        AddTransactionPage
        GoalsPage
        ReportsPage
    end

    subgraph "Smart Containers (Organisms)"
        TransactionList
        GoalGrid
        SpendingChart
        BalanceCard
    end

    subgraph "UI Components (Molecules/Atoms)"
        Button
        Input
        Select
        ProgressBar
        TransactionItem
        StatCard
        BottomNav
    end

    AppLayout --> DashboardPage
    AppLayout --> AddTransactionPage
    
    DashboardPage --> BalanceCard
    DashboardPage --> TransactionList
    
    TransactionList --> TransactionItem
    
    GoalsPage --> GoalGrid
    GoalGrid --> ProgressBar
    
    ReportsPage --> SpendingChart
```

## 5. User Interaction Flows

### Flow 1: Quick Log Transaction

```mermaid
sequenceDiagram
    actor User
    participant UI as Mobile UI
    participant Store as Zustand Store
    participant DB as Supabase DB

    User->>UI: Taps "Add (+)"
    UI->>UI: Opens Modal/Screen
    User->>UI: Enters Amount, Cat, Notes
    User->>UI: Taps "Save"
    
    rect rgb(200, 255, 200)
    note right of UI: Optimistic Update
    UI->>Store: addTransaction(data)
    Store-->>UI: Update State
    UI-->>User: Show Updated Balance & "Contextual Tip"
    end
    
    par Background Sync
        Store->>DB: INSERT into transactions
        DB-->>Store: Confirm (200 OK)
    and Offline Case
        Store->>Store: Mark as 'pending_sync' (if offline)
    end
```

### Flow 2: Goal Progress Update

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant Logic as Business Logic

    User->>UI: Logs Savings Transaction (Amount: 500)
    UI->>Logic: Check active Goals
    Logic->>Logic: Allocate to "Emergency Fund" (Example)
    Logic-->>UI: Return New Progress %
    
    UI->>User: Animate Progress Bar (20% -> 25%)
    alt Goal Reached?
        UI->>User: Play Confetti Animation
    end
```

## 6. Directory Blueprint (File System)

Exact file structure for the repository.

```text
/
├── app/
│   ├── layout.tsx              # Root layout (Auth check, Contexts)
│   ├── page.tsx                # Landing / Redirect
│   ├── (auth)/                 # Auth Route Group
│   │   ├── login/page.tsx
│   │   └── signup/page.tsx
│   ├── (dashboard)/            # Protected Routes
│   │   ├── dashboard/page.tsx
│   │   ├── transactions/
│   │   │   ├── page.tsx        # List view
│   │   │   └── add/page.tsx    # Add form
│   │   ├── goals/page.tsx
│   │   └── reports/page.tsx
│   └── api/                    # API Routes (for Edge functions)
├── components/
│   ├── ui/                     # Shadcn/Tailwind Atoms (Button, Input)
│   ├── feature/                # Business components (TransactionCard)
│   └── layout/                 # Shell, Nav, Header
├── lib/
│   ├── supabase/
│   │   ├── client.ts           # Client-side singleton
│   │   └── server.ts           # SSR helper
│   ├── store/
│   │   └── useTransaction.ts   # Zustand Store
│   └── utils.ts
├── styles/
│   └── globals.css
└── types/
    └── database.types.ts       # Generated from Supabase
```
