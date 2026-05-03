# NanoFindings

An academic research collaboration platform where researchers share findings, discuss discoveries, and collaborate on scientific work.

**Stack:** React 19 · TypeScript · Vite · Tailwind CSS · shadcn/ui · Supabase · TanStack Query

---

## Core Features

### Research Sharing
- **Post Types:** Share findings, hypotheses, methodologies, negative results, and literature reviews
- **Rich Editor:** Full-text content with file attachments (images, PDFs, datasets)
- **Research Lineage:** Link posts as continuations or responses to prior research
- **Drafts:** Save work-in-progress posts before publishing
- **Tags & Categories:** Organize posts by research field and topic

### Discovery & Search
- **Full-Text Search:** PostgreSQL-powered search across titles, content, and authors
- **Trending Algorithm:** Surface popular and recent content via trending scores
- **Tag Explorer:** Browse posts by research tags
- **Feed Algorithms:** Hot, new, and top sorting options

### Communities
- **Research Groups:** Create and join topic-specific communities
- **Roles & Moderation:** Admin, moderator, and member roles with ban capabilities
- **Community Rules:** Custom guidelines per community
- **Discussion Posts:** Community-specific discussions separate from research posts

### Collaboration
- **Collaboration Requests:** Send/receive requests to work together on research
- **Collaboration Workspace:** Shared space with milestones, messages, and file sharing
- **Find Collaborators:** Discovery page to find researchers by expertise

### Social Features
- **Following System:** Follow researchers and see their posts in your feed
- **Direct Messaging:** Private conversations (restricted to collaborators)
- **Voting:** Upvote/downvote posts and comments
- **Bookmarks:** Save posts for later reference
- **Nested Comments:** Threaded discussions on posts

### User Profiles
- **Public Profiles:** Username-based URLs (`/username`)
- **Academic Credentials:** Add institution, degree, h-index, citations, publications
- **Avatar Upload:** Custom profile pictures
- **Activity Stats:** Post count, follower/following counts

### Notifications
- **Comprehensive Alerts:** Votes, comments, follows, collaboration requests, mentions
- **Read/Unread Management:** Mark notifications as read

### Admin Dashboard
- **User Management:** View and manage platform users
- **Content Moderation:** Overview of posts and communities
- **Platform Metrics:** User growth, post activity, engagement stats

### Gamification *(Currently Disabled via Feature Flag)*
- **Research Points (RP):** Earn points for platform activity
- **Badges:** Achievement system with rarity tiers
- **Leaderboard:** Rank researchers by contributions
- **Academic Awards:** Track Nobel prizes, grants, fellowships

---

## Pages (44 Total)

| Category | Pages |
|----------|-------|
| **Core** | Index, Search, Post Detail, Share Finding |
| **Discovery** | Trending, Trending Topics, Tag Detail, Leaderboard |
| **Communities** | Communities, Community Detail, Create Community, Active Communities |
| **Collaboration** | Collaborations, Collaboration Workspace, Find Collaborators |
| **User** | Profile, Public Profile, Settings, Following, Bookmarks, Drafts |
| **Communication** | Notifications, Messages, Conversation View |
| **Auth** | Login, Sign Up, Forgot Password, Reset Password, Auth Confirm |
| **Admin** | Admin Dashboard, Test Academic Badges |
| **Legal** | Privacy Policy, Terms of Service, Cookie Policy, Acceptable Use, GDPR Compliance |
| **Info** | About Us, Help Center, Contact Us, Community Guidelines, FAQ |

---

## Tech Stack

### Frontend
- **React 19** with Suspense & lazy loading
- **TypeScript** for type safety
- **Vite** for fast builds
- **Tailwind CSS** for styling
- **shadcn/ui** (49 components)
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

## Architecture

```
src/
├── components/
│   ├── ui/              # 49 shadcn/ui components
│   ├── admin/           # Admin dashboard components
│   ├── gamification/    # Badges, leaderboards, stats
│   ├── guidance/        # Onboarding, tips, empty states
│   └── *.tsx            # Feature components (Header, Footer, etc.)
├── pages/               # 44 page components
├── lib/
│   └── api/             # 18 API modules (posts, comments, etc.)
├── hooks/               # Custom React hooks
├── contexts/            # Auth & Posts data contexts
├── config/              # Feature flags
└── App.tsx              # Routes & providers
```

---

## Security

- Row Level Security on all database tables
- Protected routes for authenticated actions
- Password requirements (8+ chars, mixed case, number)
- Secure file upload validation

---

## License

MIT
