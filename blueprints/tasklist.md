# Piso Planner - Complete Task List

## Phase 0: Scalable Architecture & Setup

### Project Initialization

- [ ] Initialize Next.js 14+ with TypeScript and App Router
- [ ] Configure Tailwind CSS with custom design tokens
- [ ] Set up project directory structure (`/components`, `/lib`, `/store`, etc.)
- [ ] Configure ESLint and Prettier
- [ ] Set up Git repository and `.gitignore`

### PWA Configuration

- [ ] Install and configure `next-pwa`
- [ ] Create `manifest.json` with app icons
- [ ] Configure service worker for offline support
- [ ] Test PWA installation on mobile device

### Backend & Database Setup

- [ ] Create Supabase project
- [ ] Design and implement database schema (SQL migrations)
  - [ ] `profiles` table
  - [ ] `transactions` table with indexes
  - [ ] `goals` table
  - [ ] `lessons` table (with vector column for Phase 3)
  - [ ] `notifications` table
- [ ] Enable pgvector extension for future AI features
- [ ] Configure Row Level Security (RLS) policies
- [ ] Set up Supabase client in Next.js (client + server)
- [ ] Implement authentication system (Supabase Auth)
- [ ] Create test user accounts

### State Management & Data Layer

- [ ] Install and configure Zustand
- [ ] Create `useAuthStore` for user session
- [ ] Create `useTransactionStore` for transactions
- [ ] Create `useGoalStore` for goals
- [ ] Implement persistence middleware for offline sync
- [ ] Set up React Query for server state management

### Testing Infrastructure

- [ ] Install Jest and React Testing Library
- [ ] Configure test environment
- [ ] Write initial utility function tests
- [ ] Set up test coverage reporting

### CI/CD Pipeline

- [ ] Create GitHub Actions workflow for testing
- [ ] Create GitHub Actions workflow for linting
- [ ] Set up Vercel project and connect to GitHub
- [ ] Configure environment variables in Vercel
- [ ] Test deployment to staging environment

---

## Phase 1: MVP (Core Habit-Driven Savings)

### Authentication & Onboarding

- [ ] Build login page UI
- [ ] Build signup page UI
- [ ] Implement email/password authentication flow
- [ ] Create onboarding flow (welcome, set first goal, tour)
- [ ] Add loading states and error handling

### Dashboard / Home Screen

- [ ] Create dashboard layout component
- [ ] Build balance summary card (Income, Expenses, Net Savings)
- [ ] Add circular progress indicator for savings goal
- [ ] Create mini habit tracker (streak display)
- [ ] Build contextual tip card component
- [ ] Add floating "Add Transaction" button
- [ ] Implement real-time data fetching
- [ ] Add pull-to-refresh functionality

### Add Transaction Feature

- [ ] Create transaction form UI
- [ ] Build income/expense toggle component
- [ ] Create category selection grid with icons
- [ ] Implement amount input with numeric keypad
- [ ] Add optional note field
- [ ] Implement transaction creation API
- [ ] Add optimistic UI updates
- [ ] Create success animation and feedback
- [ ] Show contextual tip after transaction

### Goals / Savings Feature

- [ ] Create goals list view
- [ ] Build individual goal card with progress bar
- [ ] Implement "Create Goal" form
- [ ] Add goal progress tracking logic
- [ ] Create goal detail view
- [ ] Add edit/archive goal functionality
- [ ] Implement goal completion celebration (confetti)

### Reports / Analytics

- [ ] Create reports page layout
- [ ] Implement pie chart for category breakdown
- [ ] Build bar chart for income vs expenses
- [ ] Add week/month filter toggle
- [ ] Create "Top Spending" insight card
- [ ] Implement transaction list by category drill-down
- [ ] Add export functionality (CSV/JSON)

### Lessons / Tips Library

- [ ] Seed database with Chinkee Tan lessons
- [ ] Create lessons library page
- [ ] Build lesson card component
- [ ] Implement search functionality
- [ ] Add category filter
- [ ] Create lesson detail modal
- [ ] Add bookmark/favorite feature

### Navigation & Layout

- [ ] Build bottom tab navigation
- [ ] Create app shell/layout component
- [ ] Add responsive header
- [ ] Implement route transitions
- [ ] Add loading skeletons for all pages

### Testing & Polish

- [ ] Write unit tests for store logic
- [ ] Write component tests for critical paths
- [ ] E2E test: Sign up and first transaction
- [ ] E2E test: Create goal and track progress
- [ ] Fix accessibility violations
- [ ] Test on iOS Safari and Android Chrome
- [ ] Optimize bundle size and performance

---

## Phase 2: Enhanced Engagement & Habit Reinforcement

### Habit Streaks & Gamification

- [ ] Create `user_streaks` and `achievements` tables
- [ ] Implement streak calculation logic
- [ ] Build streak display component
- [ ] Create achievements system
- [ ] Design and add achievement badges
- [ ] Implement badge unlock animations
- [ ] Add achievement notification system

### Challenges System

- [ ] Create `challenges` and `user_challenges` tables
- [ ] Build challenges library (predefined challenges)
- [ ] Implement challenge tracking logic
- [ ] Create active challenges widget on dashboard
- [ ] Add challenge completion rewards
- [ ] Build challenge detail page

### Transaction Templates / Quick Add

- [ ] Create `transaction_templates` table
- [ ] Build template creation UI
- [ ] Implement quick-add buttons on dashboard
- [ ] Add template usage tracking
- [ ] Create template management page
- [ ] Auto-suggest templates based on usage

### Push Notifications

- [ ] Configure Firebase Cloud Messaging (FCM)
- [ ] Implement push notification subscription
- [ ] Create notification preferences UI
- [ ] Build Supabase Edge Function for reminders
- [ ] Set up cron job for daily reminders
- [ ] Test notification delivery on mobile
- [ ] Add notification action handling

### Recurring Transactions

- [ ] Add `recurrence_frequency` column to transactions
- [ ] Build recurring transaction UI
- [ ] Implement recurrence calculation logic
- [ ] Create Edge Function to process recurring transactions
- [ ] Set up cron job for auto-logging
- [ ] Add recurring transaction management page
- [ ] Allow users to skip/edit auto-generated transactions

### Enhanced Dashboard & Insights

- [ ] Add weekly/monthly insights card
- [ ] Implement "Top Category" highlight
- [ ] Create savings opportunity suggestions
- [ ] Build comparison view (week-over-week)
- [ ] Add spending trend visualizations

### Testing Phase 2

- [ ] Write tests for streak logic
- [ ] Test notification delivery
- [ ] E2E test: Complete a challenge
- [ ] E2E test: Use quick-add template
- [ ] Test recurring transaction automation

---

## Phase 3: AI & Automation

### Receipt Scanning (OCR)

- [ ] Set up OpenAI API account
- [ ] Implement receipt upload UI (camera + gallery)
- [ ] Create API route for GPT-4 Vision OCR
- [ ] Build transaction preview/edit screen
- [ ] Add confidence score display
- [ ] Implement error handling and retry logic
- [ ] Test with various receipt types
- [ ] Optimize cost (caching, rate limiting)

### RAG-Based Personalized Lessons

- [ ] Enable pgvector extension in database
- [ ] Embed all lessons using OpenAI embeddings
- [ ] Create vector search SQL function
- [ ] Build context aggregation logic
- [ ] Implement RAG API endpoint
- [ ] Create personalized tip generation flow
- [ ] Add user feedback mechanism (helpful/not helpful)
- [ ] Monitor and improve tip quality

### Predictive Categorization

- [ ] Build categorization API endpoint
- [ ] Implement few-shot prompting logic
- [ ] Add auto-categorization to transaction form
- [ ] Allow user corrections to improve accuracy
- [ ] Track categorization accuracy metrics

### AI Weekly Insights

- [ ] Create weekly summary generation API
- [ ] Build Supabase Edge Function for weekly reports
- [ ] Set up cron job (every Monday)
- [ ] Create AI insights display component
- [ ] Add actionable recommendations
- [ ] Implement email/notification for weekly summary

### Voice/Text Input (Optional)

- [ ] Add voice-to-text transaction logging
- [ ] Implement natural language parsing
- [ ] Create quick-add via chat interface

### Cost Optimization & Monitoring

- [ ] Implement request rate limiting
- [ ] Add caching for common queries
- [ ] Monitor OpenAI API usage and costs
- [ ] Set up budget alerts

### Testing Phase 3

- [ ] Test OCR with 50+ receipts
- [ ] Validate RAG lesson relevance
- [ ] Measure categorization accuracy
- [ ] E2E test: Receipt scan to transaction
- [ ] Performance test AI endpoints

---

## Production Launch

### Security Audit

- [ ] Run security scan (Snyk)
- [ ] Review all RLS policies
- [ ] Test authentication edge cases
- [ ] Implement rate limiting on all APIs
- [ ] Add CORS restrictions
- [ ] Enable CSP headers

### Performance Optimization

- [ ] Achieve Lighthouse score > 90
- [ ] Optimize bundle size < 200 KB initial
- [ ] Test on slow 3G connection
- [ ] Implement lazy loading for images
- [ ] Add database query optimizations

### Legal & Compliance

- [ ] Write Privacy Policy
- [ ] Write Terms of Service
- [ ] Add GDPR data export feature
- [ ] Implement account deletion flow
- [ ] Add cookie consent (if applicable)

### Marketing & Launch

- [ ] Create landing page
- [ ] Set up analytics (Vercel Analytics)
- [ ] Prepare app store listings (if native)
- [ ] Create demo video/screenshots
- [ ] Plan beta testing program
- [ ] Prepare launch announcement

---

## Ongoing Maintenance

### Monitoring

- [ ] Set up Sentry error tracking
- [ ] Configure uptime monitoring
- [ ] Create dashboard for key metrics
- [ ] Set up alerting for critical errors

### User Feedback

- [ ] Add in-app feedback mechanism
- [ ] Monitor user reviews
- [ ] Track feature usage analytics
- [ ] Conduct user interviews

### Iteration

- [ ] Review and prioritize feature requests
- [ ] Fix bugs based on user reports
- [ ] Optimize based on performance data
- [ ] Plan future phases and features
