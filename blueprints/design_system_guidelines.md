# Design System & UX Guidelines - Piso Planner

## 1. Design Philosophy

- **Friendly & Approachable**: The app should feel like a supportive friend, not a strict accountant. Use rounded corners, soft shadows, and encouraging copy.
- **Minimalist & Fast**: The interface must not be cluttered. "One tap is better than two."
- **Visual Reward**: Every positive action (saving, logging) should have a visual payoff (animation, color fill).

## 2. Color Palette

Drawing inspiration from "Piso Planner" branding (Physical book aesthetic) and modern fintech trends.

### Primary Colors

- **Savings / Income (Growth)**: `Pastel Green` (#10B981 or similar soft variant)
  - Used for: Income toggle, Savings Goal progress, Positive balances.
- **Expenses (Alert)**: `Pastel Orange / Soft Red` (#F97316 or #EF4444 soft variant)
  - Used for: Expense toggle, "Over budget" alerts.
- **Brand / Accent**: `Teal / Indigo`
  - Used for: Primary buttons, Active tab icons.

### Neutral Colors

- **Background**: `Off-White / Light Gray` (#F3F4F6) - Easy on the eyes.
- **Cards/Surface**: `White` (#FFFFFF) with soft shadow (`shadow-md`).
- **Text**: `Dark Slate` (#1F2937) for readability, avoiding pure black.

## 3. Typography

- **Font Family**: **Inter** or **Poppins** (Google Fonts).
  - *Reason*: Clean, modern, and highly readable on small screens.
- **Hierarchy**:
  - **H1 (Headings)**: Bold, 24px (Dashboard Totals).
  - **H2 (Section Titles)**: Semi-bold, 18px (e.g., "Recent Transactions").
  - **Body**: Regular, 14px/16px.
  - **Micro**: 12px (Timestamps, secondary labels).

## 4. UI Components

### Cards & Containers

- **Border Radius**: `rounded-xl` or `rounded-2xl` (16px/24px).
- **Shadows**: Soft, diffuse shadows (`shadow-sm`, `shadow-md`) to create depth without harshness.

### Buttons

- **Primary**: Full width on mobile, rounded pills (`rounded-full`).
- **Floating Action Button (FAB)**: Bottom right, distinct shadow, used for main "Add" action.

### Feedback & Animations

- **Micro-interactions**:
  - Button press scale effect (`active:scale-95`).
  - Progress bars usually "fill up" with a smooth ease-in animation when the page loads.
  - "Confetti" or "Sparkle" icon animation when a goal is reached.

## 5. Mobile-First Layout

- **Touch Targets**: All interactive elements must be at least 44x44px.
- **Bottom Navigation**: Primary navigation (Home, Add, Reports, Settings) sits at the bottom for thumb reachability.
- **SafeArea**: Layouts must respect notches and home indicator bars on modern phones.
