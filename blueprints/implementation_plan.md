# Phase 0 Implementation Plan - Scalable Architecture & Setup

## Goal Description

The objective of Phase 0 is to build a solid, modular, and scalable foundation for the **Piso Planner** app. This includes setting up the Next.js PWA environment, Supabase backend, state management, and testing infrastructure. This foundation supports future AI integrations and native mobile expansion.

## User Review Required
>
> [!IMPORTANT]
> **Tech Stack Confirmation**: We are proceeding with **Next.js (App Router)**, **Tailwind CSS**, **Supabase**, and **Zustand**. Please confirm if there are any deviations desired.
> [!NOTE]
> **Database Schema**: The schema is designed to support future AI features (e.g., `vector_embedding` in Lessons).

## Proposed Changes

### 1. Project Initialization

- **Framework**: Next.js 14+ (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **PWA**: Configure `next-pwa` to generate manifest and service workers for offline capability.

### 2. Project Structure

We will enforce a modular structure to ensure maintainability:

```text
/app
  /components   # Reusable UI components (Atoms, Molecules, Organisms)
  /hooks        # Custom React hooks
  /lib          # Supabase client, API helpers, Utilities
  /store        # Zustand stores (Global state)
  /services     # Business logic (Auth, Transactions, AI)
  /types        # TypeScript interfaces & database types
/public         # Static assets (icons, manifest.json)
```

### 3. Database & Data Modeling (Supabase)

We will define the following initial tables in Supabase:

#### [NEW] Database Schema

- **`users`**:
  - `id` (UUID, PK) -> Links to Supabase Auth
  - `full_name` (Text)
  - `created_at` (Timestamp)

- **`transactions`**:
  - `id` (UUID, PK)
  - `user_id` (UUID, FK)
  - `amount` (Decimal)
  - `category` (Text) - Enum: Food, Transport, Bills, etc.
  - `type` (Text) - Enum: Income, Expense
  - `date` (Date)
  - `note` (Text, Optional)
  - `is_recurring` (Boolean)

- **`goals`**:
  - `id` (UUID, PK)
  - `user_id` (UUID, FK)
  - `name` (Text)
  - `target_amount` (Decimal)
  - `current_amount` (Decimal)
  - `deadline` (Date, Optional)

- **`lessons`** (Future-proofed):
  - `id` (UUID, PK)
  - `title` (Text)
  - `content` (Text)
  - `category` (Text)
  - `embedding` (Vector) - *Reserved for Phase 3 RAG*

### 4. State Management

- **Library**: Zustand
- **Stores**:
  - `useAuthStore`: Manage user session and profile.
  - `useTransactionStore`: Manage transactions list with local persistence.
  - `useUIStore`: Manage theme, sidebar state, etc.

### 5. Testing Infrastructure

- **Unit Testing**: Jest + React Testing Library
- **Linting**: ESLint + Prettier

## Verification Plan

### Automated Tests

- Run `npm run dev` to verify the development server starts without errors.
- Run `npm run build` to ensure the build process (including PWA generation) completes successfully.
- Run `npm test` to execute initial unit tests.

### Manual Verification

- Check browser console for hydration errors.
- Verify `manifest.json` is generated and accessible.
- Verify Supabase connection by successfully fetching a test record or authenticating a dummy user.
