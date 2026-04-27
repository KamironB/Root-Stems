# Root-Stems — Portfolio Analytics SaaS MVP

A product blueprint for a **mobile + web SaaS dashboard** that helps app creators track revenue, subscriptions, and growth across Apple App Store Connect, Google Play Console, and AdMob.

## 1) MVP App Experience

### Onboarding (conversion-critical)
1. Create account
2. Choose a goal:
   - Track my apps
   - Grow revenue
   - Analyze subscriptions
3. Connect first platform (Apple / Google Play / AdMob)

### Dashboard (money screen)
- Total revenue (today / 7d / 30d)
- MRR
- Total apps connected
- Top performing app
- Growth %

Charts:
- Revenue trend
- Install trend
- Subscription growth

### Portfolio View
List all apps across connected platforms with:
- App icon
- Platform badge
- Revenue today
- 30-day revenue
- Trend arrow

Sort by:
- Revenue
- Growth
- Installs

### App Deep Dive
For each app:
- Revenue breakdown (Ads vs IAP vs Subscriptions)
- Install funnel
- Conversion rate
- Country performance
- Retention (Phase 2)

### Alerts (high-value, sticky feature)
Examples:
- Revenue dropped 25%
- Subscriptions spiked
- Crash rate increased

Delivery channels:
- In-app notifications
- Push notifications
- Email digest (optional for MVP+)

### Reports
- CSV export
- PDF summary
- Side-by-side app comparison

---

## 2) Monetization Model

### Free
- 1–2 apps
- Basic metrics
- Delayed data refresh

### Pro ($15–$29/mo)
- Unlimited apps
- Real-time sync
- Alerts
- Exports

### Studio ($49–$99/mo)
- Team access
- Advanced analytics
- API access
- Forecasting

---

## 3) Differentiating Features

1. **Portfolio Score**
   - Composite score using growth, revenue consistency, and retention

2. **Top App Insights (AI-generated)**
   - Example: “Revenue increased 32% driven by subscription growth in Canada.”

3. **App Ranking System**
   - Best performer
   - Fastest growing
   - Most profitable

4. **Kill or Scale Signal**
   - ❌ Kill
   - ⚠️ Improve
   - 🚀 Scale

---

## 4) Technical Architecture

```text
[ Apple API ]
[ Google API ]
[ AdMob API ]
       │
       ▼
[ Integration Layer ]
- OAuth / API Key Manager
- Connector Services
       │
       ▼
[ Queue System (BullMQ + Redis) ]
       │
       ▼
[ Normalization Engine ]
       │
       ▼
[ Metrics Database (PostgreSQL) ]
       │
       ▼
[ Analytics API (NestJS) ]
       │
  ┌────┴───────────────┐
  ▼                    ▼
[ Mobile App ]     [ Web Dashboard ]
(React Native)     (Next.js)
       │
       ▼
[ Alerts / Notifications ]
```

---

## 5) MVP Build Prompt (Copy/Paste)

Use this prompt in Claude / Cursor / Lovable:

> Build a SaaS mobile and web MVP for iOS, Android, and web called a **portfolio analytics dashboard for app creators**.
>
> The platform lets users connect developer accounts (Apple App Store Connect, Google Play Console, and AdMob) and automatically aggregate app performance data into one unified dashboard.
>
> It is a multi-tenant SaaS where each user can create a workspace, connect multiple accounts, and track multiple apps.
>
> **Core Features:**
> - User authentication (email + OAuth)
> - Workspace creation (multi-tenant architecture)
> - Connect external accounts (Apple, Google Play, AdMob)
> - Secure encrypted token storage
> - Background sync jobs (scheduled + manual)
> - Data normalization engine (unified metrics schema)
> - Central metrics database
>
> **Dashboard Features:**
> - Total revenue (daily, weekly, monthly)
> - Net revenue, gross revenue, ad revenue
> - MRR and subscription metrics
> - Installs and growth trends
> - Portfolio overview of all apps
>
> **App Features:**
> - App list with performance metrics
> - App detail analytics view
> - Revenue breakdown (IAP, subscriptions, ads)
> - Country-level insights
>
> **Alerts:**
> - Revenue drop alerts
> - Subscription change alerts
> - Crash rate alerts
>
> **Reports:**
> - CSV export
> - PDF summary
>
> **Architecture:**
> - Frontend: React Native (mobile), Next.js (web)
> - Backend: Node.js (NestJS)
> - Database: PostgreSQL
> - Queue: BullMQ + Redis
> - Auth: Clerk or Supabase
> - Billing: Stripe
>
> **Design Requirements:**
> - Clean, modern SaaS dashboard UI
> - Dark mode by default
> - Fast load times
> - Mobile-first UX
>
> **Security Requirements:**
> - Encrypt all API tokens
> - Isolate user data per workspace
> - Use OAuth wherever possible
>
> **Goal:**
> Deliver a functional MVP that allows users to connect at least one platform, sync app data, visualize core revenue/subscription metrics, and receive at least one alert type.
>
> **Output expected from the build system:**
> 1. Monorepo scaffold (mobile, web, backend, shared types)
> 2. DB schema + migrations
> 3. Connector abstraction with at least one working provider
> 4. Dashboard + portfolio + app detail screens
> 5. Basic subscription paywall tiers (Free / Pro / Studio)
> 6. Seed/demo data path for local testing
> 7. README with local run instructions

---

## 6) Suggested Initial Milestones

1. **Week 1–2:** Auth, workspace model, base schema, one provider connector
2. **Week 3:** Sync jobs + normalization + dashboard metrics
3. **Week 4:** Portfolio and app deep-dive views
4. **Week 5:** Alerts + reports (CSV/PDF)
5. **Week 6:** Billing + tier enforcement + onboarding polish

