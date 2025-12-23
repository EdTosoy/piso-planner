# Product Specification - Phase 1: MVP (Habit-Driven Savings)

## 1. Vision

To enable users to track income and expenses with minimal friction, set simple savings goals, and receive actionable financial "micro-lessons" to reinforce good habits.

## 2. User Stories

### Core Habit Loop

- **As a user**, I want to log an expense in under 5 seconds so that I don't feel lazy doing it.
- **As a user**, I want to see my daily savings progress immediately after logging so that I feel a sense of accomplishment.
- **As a user**, I want to receive a short financial tip relevant to my spending so that I learn while I track.

### Savings & Goals

- **As a user**, I want to create a "Savings Goal" (e.g., New Phone) so I know what I'm saving for.
- **As a user**, I want to see a progress bar for my goals so I stay motivated.

### Analysis

- **As a user**, I want to see a simple pie chart of where my money went efficiently.

## 3. Functional Requirements

### 3.1 Dashboard (Home)

- **Top Card**: Financial Snapshot (Income - Expense = Net Savings).
- **Daily Progress**: A circular or linear visual gauge showing progress towards a daily/weekly saving target.
- **Fab (Floating Action Button)**: "Add Transaction" button always visible.
- **Smart Tip**: A dismissible card showing a "Chinkee Tan-style" tip (e.g., "Maging wais! Save 20% of income").

### 3.2 Add Transaction

- **Input**:
  - Type Toggle: Income (Green) / Expense (Orange).
  - Amount: Large numeric keypad.
  - Category: Icon grid (Food, Transport, Home, Shopping, etc.).
  - Note: Optional text field.
- **Interaction**:
  - Tapping "Save" triggers a localized "Ka-ching!" sound or subtle vibration.
  - Returns user to Dashboard with updated numbers.

### 3.3 Goals

- **List View**: Card for each goal showing Name, Target, Current Amount, and Progress %.
- **Create Goal**: Simple form to add Name and Target Amount.

### 3.4 Reports

- **Visuals**:
  - Pie Chart: Breakdown by category.
  - Bar Chart: Income vs Expense comparison.
- **Filter**: Toggle between "This Week" and "This Month".

## 4. Non-Functional Requirements

- **Performance**: App must load Dashboard in < 2s on 4G networks.
- **Offline**: Users must be able to view their dashboard and add transactions while offline (synced later).
- **Language**: UI copy should be "Taglish" or friendly, accessible English.

## 5. Success Metrics (MVP)

1. **Time-to-Log**: < 5 seconds per transaction.
2. **Retention**: % of users who log at least 1 transaction/day for 7 days.
3. **Goal Creation**: % of users who create at least 1 saving goal.
