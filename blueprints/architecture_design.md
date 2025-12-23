# Technical Architecture & System Design - Piso Planner

## 1. Executive Summary

This document outlines the technical foundation for **Piso Planner**, a mobile-first Personal Finance PWA. The architecture is designed to be **scalable**, **modular**, and **future-proof**, specifically catering to Phase 1 (MVP) needs while laying the groundwork for Phase 3 (AI/RAG/OCR) features without requiring major refactors.

## 2. Technology Stack

### Frontend (Mobile-First PWA)

- **Framework**: **Next.js 14+ (App Router)**
  - *Reason*: Robust routing, SSR/SSG capabilities, and easy API integration.
- **Language**: **TypeScript**
  - *Reason*: Type safety is critical for financial data and maintainability.
- **Styling**: **Tailwind CSS**
  - *Reason*: Utility-first, responsive, and enables rapid UI development.
- **State Management**: **Zustand**
  - *Reason*: Lightweight, supports async actions, and easy to persist (good for offline capability).
- **PWA Support**: **next-pwa**
  - *Reason*: Service workers for offline analytics and caching.
- **Visualization**: **Recharts** or **Chart.js**
  - *Reason*: Mobile-responsive charts for reports.

### Backend & Database (BaaS)

- **Platform**: **Supabase** (PostgreSQL)
  - *Reason*: Built-in Auth, Row Level Security (RLS), and Realtime subscriptions.
- **Database Features**:
  - **pgvector**: For storing embeddings (future AI lessons).
  - **Triggers/Functions**: For automated calculations (e.g., updating net savings).

### AI & Future Integrations (Preparedness)

- **OpenAI API / Vision API**: (Planned Phase 3)
- **Vector Store**: Supabase `pgvector` extension enabled from start.

## 3. Data Architecture (Schema Design)

The database schema is designed to be normalized and extensible.

### Core Tables

#### `users`

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key, links to `auth.users` |
| `email` | Text | User's email |
| `display_name` | Text | For personalization |
| `preferences` | JSONB | Theme, notification settings, currency |
| `created_at` | Timestamp | |

#### `transactions`

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `user_id` | UUID | FK to `users` |
| `amount` | Decimal | Transaction value |
| `type` | Enum | `income` or `expense` |
| `category` | Text | `Food`, `Transport`, `Bills`, etc. |
| `date` | Date | Transaction date |
| `notes` | Text | Optional description |
| `is_recurring` | Boolean | Flag for automation (Phase 2) |

#### `goals`

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `user_id` | UUID | FK to `users` |
| `name` | Text | Goal title (e.g., "Emergency Fund") |
| `target_amount` | Decimal | Target savings |
| `current_amount` | Decimal | Current progress |
| `deadline` | Date | Optional target date |

### Content & AI Tables

#### `lessons` (Content Library)

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `title` | Text | Lesson headline |
| `content` | Text | Full tip/lesson content |
| `tags` | Text[] | Keywords for simple matching |
| `embedding` | Vector | **(Phase 3)** 1536d vector for RAG |

#### `notifications`

| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | UUID | Primary Key |
| `user_id` | UUID | FK to `users` |
| `message` | Text | |
| `is_read` | Boolean | |
| `scheduled_for` | Timestamp | For reminders |

## 4. Key Architectural Decisions

### A. Offline-First Strategy

Since Filipino users may have intermittent internet:

- **Write**: Transactions are written to local state (Zustand persist) immediately for UI responsiveness, then synced to Supabase.
- **Read**: Recent data is cached. Service workers (`next-pwa`) cache the app shell.

### B. Modular Component Structure

Components will be built as atoms/molecules to allow reuse in a potential future React Native port.

- **UI**: Buttons, Inputs, Cards (stateless, pure presentation).
- **Features**: TransactionForm, GoalCard (connected to store).

### C. Scalability for AI

- **API Routes**: We will establish `/api/ai/*` structure early.
- **Vector Ready**: The `lessons` table includes an `embedding` column, so we can ingest vector data later without schema migrations.
