# NanoFindings

An innovative academic research collaboration platform designed to modernize how researchers share findings, discuss discoveries, and collaborate on scientific work. **NanoFindings directly addresses modern academia's biggest issues, such as the File Drawer Problem and broken credit attribution.**

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS · shadcn/ui · Supabase · TanStack Query

---

## 🌟 Core Innovations & Features

### 🌱 Research Trees (Git for Science)
A revolutionary branching system for scientific research, bringing version-control concepts to academia:
- **Build on Others' Work:** Find influential research and branch from it with your own experiments.
- **Continuation Types:** Clearly label your work as a *Replication*, *Extension*, *Alternative Approach*, or *Completion*.
- **Credit Flow:** Original authors receive automatic recognition for every continuation in their tree, tracking the true impact of foundational research.

### 🚫 Failed Experiments (Solving the File Drawer Problem)
A dedicated space where negative results, null findings, and failed methods find a home.
- **Save Billions:** Prevent other researchers from wasting years and grant money on the same dead ends.
- **Categorized Failures:** Share and filter by Negative Results, Null Findings, Inconclusive data, or Method Failures.
- **Build Collective Knowledge:** Promote transparency and a culture where all experimental data is valuable.

### 🔬 Research Sharing
- **Rich Post Types:** Share findings, hypotheses, methodologies, and literature reviews
- **Rich Editor:** Full-text content with file attachments (images, PDFs, datasets)
- **Drafts:** Save work-in-progress posts before publishing
- **Tags & Categories:** Organize posts by research field and topic

### 🤝 Communities & Collaboration
- **Research Groups:** Create and join topic-specific communities with member roles and custom rules.
- **Collaboration Workspace:** Shared spaces with project milestones, internal messages, and file sharing.
- **Find Collaborators:** A dedicated discovery engine to find researchers by expertise.

### 👤 Social & Profiles
- **Academic Profiles:** Showcase your institution, degree, h-index, citations, and publications.
- **Following System:** Follow researchers and curate your feed.
- **Comprehensive Alerts:** Notifications for votes, comments, follows, and collaboration requests.
- **Gamification (Feature Flag):** Earn Research Points (RP), unlock badges, and track academic awards (Nobel prizes, grants, fellowships).

---

## 🗺️ Pages Overview

| Category | Pages |
|----------|-------|
| **Core Innovations** | Research Trees, Failed Experiments |
| **Main Content** | Index, Search, Post Detail, Share Finding |
| **Discovery** | Trending, Trending Topics, Tag Detail, Leaderboard |
| **Communities** | Communities, Community Detail, Create Community, Active Communities |
| **Collaboration** | Collaborations, Collaboration Workspace, Find Collaborators |
| **User Settings** | Profile, Public Profile, Settings, Following, Bookmarks, Drafts |
| **Communication** | Notifications, Messages, Conversation View |
| **Auth** | Login, Sign Up, Forgot Password, Reset Password, Auth Confirm |
| **Admin** | Admin Dashboard, Test Academic Badges |
| **Legal** | Privacy Policy, Terms of Service, Cookie Policy, Acceptable Use, GDPR Compliance |
| **Info** | About Us, Help Center, Contact Us, Community Guidelines, FAQ |

---

## 🛠️ Tech Stack

### Frontend
- **React 19** with Suspense & lazy loading
- **TypeScript** for type safety
- **Vite** for fast builds
- **Tailwind CSS** for styling
- **shadcn/ui** (49+ components)
- **React Router 7** with username-based routing
- **TanStack Query** for data fetching & caching
- **Framer Motion** for animations
- **Recharts** for data visualization
- **React Hook Form + Zod** for forms

### Backend (Supabase)
- **PostgreSQL** database with full-text search
- **Row Level Security (RLS)** on all tables
- **Supabase Auth** (email/password)
- **Supabase Storage** for file uploads

### Monitoring
- **Sentry** for error tracking
- **Custom Analytics** module

---

## 🏗️ Architecture

```
src/
├── components/
│   ├── ui/              # shadcn/ui components
│   ├── admin/           # Admin dashboard components
│   ├── gamification/    # Badges, leaderboards, stats
│   ├── guidance/        # Onboarding, tips, empty states
│   └── *.tsx            # Feature components (Header, Footer, etc.)
├── pages/               # 46+ page components
├── lib/
│   └── api/             # API modules (posts, comments, etc.)
├── hooks/               # Custom React hooks
├── contexts/            # Auth & Posts data contexts
├── config/              # Feature flags
└── App.tsx              # Routes & providers
```

---

## 🔒 Security

- Row Level Security on all database tables
- Protected routes for authenticated actions
- Password requirements (8+ chars, mixed case, number)
- Secure file upload validation

---

## 📄 License

MIT
