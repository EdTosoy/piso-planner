# Phase 2 Detailed Specification - Enhanced Engagement

## 1. Overview

Phase 2 builds on the Phase 1 MVP by adding features that significantly improve user retention and reduce friction. The goal is to make logging transactions feel effortless and rewarding.

## 2. Feature Breakdown

### 2.1 Habit Streaks & Gamification

#### User Stories

- **As a user**, I want to see my logging streak so I feel motivated to maintain the habit.
- **As a user**, I want to earn badges for achievements so I feel a sense of accomplishment.

#### Technical Specification

**Database Schema Addition:**

```sql
CREATE TABLE public.user_streaks (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES public.profiles(id),
  current_streak int DEFAULT 0,
  longest_streak int DEFAULT 0,
  last_logged_date date,
  created_at timestamp with time zone DEFAULT now()
);

CREATE TABLE public.achievements (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  code text UNIQUE NOT NULL, -- e.g., "first_week", "goal_master"
  title text,
  description text,
  icon_url text
);

CREATE TABLE public.user_achievements (
  user_id uuid REFERENCES public.profiles(id),
  achievement_id uuid REFERENCES public.achievements(id),
  earned_at timestamp with time zone DEFAULT now(),
  PRIMARY KEY (user_id, achievement_id)
);
```

**Streak Logic:**

```typescript
// lib/streaks/calculateStreak.ts
export function updateStreak(lastLoggedDate: Date, todayDate: Date): {
  current: number;
  broke: boolean;
} {
  const daysDiff = differenceInDays(todayDate, lastLoggedDate);
  
  if (daysDiff === 1) {
    return { current: current + 1, broke: false };
  } else if (daysDiff === 0) {
    return { current, broke: false }; // Same day, no change
  } else {
    return { current: 0, broke: true }; // Streak broken
  }
}
```

**UI Component:**

```typescript
// components/StreakBadge.tsx
export function StreakBadge({ streak }: { streak: number }) {
  return (
    <div className="flex items-center gap-2 bg-orange-50 p-3 rounded-lg">
      <FireIcon className="h-6 w-6 text-orange-500" />
      <div>
        <p className="text-sm text-gray-600">Current Streak</p>
        <p className="text-2xl font-bold text-orange-600">{streak} days</p>
      </div>
    </div>
  );
}
```

### 2.2 Quick Add / Transaction Templates

#### User Stories

- **As a user**, I want to log recurring expenses (like daily coffee) in one tap.

#### Technical Specification

**Database Schema:**

```sql
CREATE TABLE public.transaction_templates (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id uuid REFERENCES public.profiles(id),
  name text NOT NULL, -- e.g., "Morning Coffee"
  amount decimal(12,2),
  type transaction_type,
  category text,
  is_favorite boolean DEFAULT false,
  usage_count int DEFAULT 0
);
```

**API Endpoint:**

```typescript
// app/api/templates/route.ts
export async function POST(request: Request) {
  const { template_id } = await request.json();
  
  // Fetch template
  const { data: template } = await supabase
    .from('transaction_templates')
    .select()
    .eq('id', template_id)
    .single();
  
  // Create transaction from template
  const { data: transaction } = await supabase
    .from('transactions')
    .insert({
      user_id: session.user.id,
      amount: template.amount,
      type: template.type,
      category: template.category,
      note: `Quick add: ${template.name}`
    })
    .select()
    .single();
  
  // Increment usage count
  await supabase
    .from('transaction_templates')
    .update({ usage_count: template.usage_count + 1 })
    .eq('id', template_id);
  
  return Response.json({ transaction });
}
```

**UI Component:**

```typescript
// components/QuickAddButtons.tsx
export function QuickAddButtons() {
  const { data: templates } = useQuery({
    queryKey: ['templates'],
    queryFn: async () => {
      const { data } = await supabase
        .from('transaction_templates')
        .select()
        .eq('is_favorite', true)
        .limit(4);
      return data;
    }
  });
  
  return (
    <div className="grid grid-cols-2 gap-2">
      {templates?.map(t => (
        <button
          key={t.id}
          onClick={() => logFromTemplate(t.id)}
          className="p-4 bg-white rounded-xl shadow-sm"
        >
          <span className="text-lg">{t.name}</span>
          <span className="text-sm text-gray-500">₱{t.amount}</span>
        </button>
      ))}
    </div>
  );
}
```

### 2.3 Push Notifications

#### User Stories

- **As a user**, I want a gentle reminder to log my transactions each day.

#### Technical Specification

**Service Worker (PWA):**

```javascript
// public/sw.js
self.addEventListener('push', (event) => {
  const data = event.data.json();
  
  self.registration.showNotification(data.title, {
    body: data.body,
    icon: '/icon-192x192.png',
    badge: '/badge-72x72.png',
    tag: 'piso-reminder',
    data: { url: '/dashboard' }
  });
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  event.waitUntil(
    clients.openWindow(event.notification.data.url)
  );
});
```

**Backend (Supabase Edge Function):**

```typescript
// supabase/functions/send-reminders/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts";

serve(async (req) => {
  // Fetch users who haven't logged today
  const { data: users } = await supabaseAdmin
    .from('profiles')
    .select('id, push_subscription')
    .not('push_subscription', 'is', null);
  
  for (const user of users) {
    // Check if user logged today
    const { data: logs } = await supabaseAdmin
      .from('transactions')
      .select('id')
      .eq('user_id', user.id)
      .gte('date', new Date().toISOString().split('T')[0])
      .limit(1);
    
    if (logs.length === 0) {
      // Send push notification
      await fetch('https://fcm.googleapis.com/fcm/send', {
        method: 'POST',
        headers: {
          'Authorization': `key=${Deno.env.get('FCM_SERVER_KEY')}`,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify({
          to: user.push_subscription,
          notification: {
            title: 'Piso Planner Reminder',
            body: 'Log your transactions today! Keep your streak going! 🔥'
          }
        })
      });
    }
  }
  
  return new Response('Reminders sent', { status: 200 });
});
```

**Scheduled Trigger (Supabase SQL):**

```sql
-- Run every day at 7 PM (Philippine time)
SELECT cron.schedule(
  'daily-reminders',
  '0 19 * * *',
  $$ SELECT net.http_post(
    url:='https://xxxx.supabase.co/functions/v1/send-reminders',
    headers:='{"Authorization": "Bearer SERVICE_ROLE_KEY"}'::jsonb
  ); $$
);
```

### 2.4 Recurring Transactions

#### User Stories

- **As a user**, I want my monthly bills to auto-log so I don't have to remember them.

#### Technical Specification

**Database Schema:**

```sql
CREATE TYPE recurrence_frequency AS ENUM ('daily', 'weekly', 'monthly');

ALTER TABLE transactions ADD COLUMN recurrence_frequency recurrence_frequency;
ALTER TABLE transactions ADD COLUMN next_occurrence_date date;
```

**Cron Job (Edge Function):**

```typescript
// supabase/functions/process-recurring/index.ts
serve(async (req) => {
  const today = new Date().toISOString().split('T')[0];
  
  // Find recurring transactions due today
  const { data: recurring } = await supabaseAdmin
    .from('transactions')
    .select()
    .eq('is_recurring', true)
    .lte('next_occurrence_date', today);
  
  for (const txn of recurring) {
    // Create new transaction
    await supabaseAdmin.from('transactions').insert({
      user_id: txn.user_id,
      amount: txn.amount,
      type: txn.type,
      category: txn.category,
      note: `Recurring: ${txn.note}`,
      is_recurring: false // The copy is not recurring
    });
    
    // Update next occurrence
    const nextDate = calculateNextOccurrence(txn.next_occurrence_date, txn.recurrence_frequency);
    await supabaseAdmin
      .from('transactions')
      .update({ next_occurrence_date: nextDate })
      .eq('id', txn.id);
  }
  
  return new Response('Processed', { status: 200 });
});
```

## 3. Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Average Streak** | 7+ days | Track `user_streaks.current_streak` |
| **Template Usage** | 40% of transactions | `transaction_templates.usage_count` / total transactions |
| **Push Notification CTR** | 25% | Notification clicks / sent |
| **Recurring Auto-Logs** | 90% success rate | Logs created / expected |

## 4. UI/UX Enhancements

### Enhanced Dashboard

- **Streak Widget**: Prominent "fire" icon showing current streak
- **Quick Add Row**: Horizontal scrollable row of favorite templates
- **Weekly Insight Card**: "You saved 15% more than last week!"

### Onboarding Improvements

- **Step 3**: "Set up your first recurring transaction (e.g., rent)"
- **Step 4**: "Enable notifications to stay on track"

## 5. Development Timeline

| Task | Estimated Time | Dependencies |
|------|---------------|--------------|
| Streaks DB + Logic | 3 days | Phase 1 complete |
| Achievements System | 2 days | Streaks complete |
| Transaction Templates | 2 days | - |
| Push Notifications Setup | 4 days | PWA configured |
| Recurring Transactions | 3 days | - |
| Testing & QA | 3 days | All features complete |
| **Total** | **~3 weeks** | |
