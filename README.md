# 🤝 LearnMate AI - Intelligent Community Learning Platform

LearnMate AI is a modern AI-powered community learning platform that helps learners discover compatible study partners based on learning goals, interests, experience level, and preferred learning style.

Instead of relying on keyword matching, LearnMate AI uses semantic AI matching to connect users with the most suitable learning partners, making collaborative learning more engaging and productive.

---

# ✨ Features

## 🔐 Authentication & User Management

- Secure authentication using Clerk
- Login with Google, GitHub and Email
- Protected Routes
- User Profile Management
- Role-based Access
- Secure Session Handling

---

# 🤖 AI Powered Matching

- Intelligent semantic matching
- Learning goal analysis
- Personalized recommendations
- Compatible study partner suggestions
- Duplicate match prevention

---

# 👥 Community System

- Create Communities
- Join Communities
- Community Feed
- Community Categories
- Member Management

---

# 🎯 Learning Goals

- Create Learning Goals
- Goal Categories
- Progress Tracking
- Learning Preferences
- Goal Visibility

---

# 💬 Real-time Conversations

- One-to-one Chat
- AI Generated Conversation Summary
- Key Discussion Points
- Action Items
- Future Learning Suggestions

---

# 👑 Subscription System

### Free Plan

- Join 1 Community
- Create 1 Goal
- Up to 3 Active Matches
- Unlimited Messaging

### Pro Plan

- Unlimited Communities
- Unlimited Goals
- Unlimited Matches
- Priority AI Matching
- Premium Features

---

# 📱 User Experience

- Responsive Design
- Mobile Friendly
- Dark Mode
- Light Mode
- Toast Notifications
- Smooth Animations
- Loading Skeletons
- Error Handling

---

# 🚀 Tech Stack

## Frontend

- Next.js 16
- React 19
- TypeScript
- TailwindCSS v4
- ShadCN UI
- Framer Motion
- TanStack Query

---

## Backend

- Next.js Route Handlers
- Hono API

---

## Database

- PostgreSQL
- Prisma ORM

---

## Authentication

- Clerk

---

## AI

- OpenAI GPT-4o-mini

---

## Validation

- Zod

---

## Deployment

- Vercel

---

# 📂 Project Structure

```
src
│
├── app
│   ├── (auth)
│   ├── (dashboard)
│   ├── (public)
│   ├── api
│   └── layout.tsx
│
├── components
│
├── features
│
├── hooks
│
├── lib
│
├── prisma
│   ├── schema.prisma
│   └── seed.ts
│
├── services
│
├── types
│
└── utils
```

---

# 🧠 AI Features

## Smart Partner Matching

The AI analyzes

- Learning Goals
- Skills
- Interests
- Experience Level
- Learning Style

to recommend the most compatible learning partners.

---

## AI Conversation Summary

After conversations AI automatically generates

- Summary
- Key Points
- Action Items
- Recommended Next Steps

---

# 💾 Database

Database powered by

- PostgreSQL
- Prisma ORM

Main Models

- User
- Community
- Goal
- Match
- Conversation
- Message
- Summary
- Subscription

---

# 🔒 Security

- Clerk Authentication
- Protected Routes
- Secure Cookies
- Server Actions
- Input Validation
- Prisma Query Safety

---

# 📦 Installation

Clone Repository

```bash
git clone https://github.com/yourusername/learnmate-ai.git
```

Install Dependencies

```bash
npm install
```

or

```bash
pnpm install
```

or

```bash
bun install
```

---

# ⚙ Environment Variables

Create

```
.env
```

```
DATABASE_URL=

DIRECT_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=

CLERK_SECRET_KEY=

CLERK_WEBHOOK_SECRET=

OPENAI_API_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in

NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
```

---

# 🗄 Prisma Commands

Generate Prisma Client

```bash
npx prisma generate
```

Run Migration

```bash
npx prisma migrate dev
```

Open Prisma Studio

```bash
npx prisma studio
```

Seed Database

```bash
npm run seed
```

---

# 🚀 Run Project

Development

```bash
npm run dev
```

Production

```bash
npm run build
```

```bash
npm run start
```

---

# 📌 Main Functionalities

- Authentication
- AI Matching
- Community Management
- Learning Goals
- Real-time Chat
- AI Summary
- Subscription
- Responsive UI
- Protected Routes
- Dark Mode
- Notifications
- Search & Filtering

---

# 📈 Future Improvements

- Video Calling
- Screen Sharing
- Calendar Integration
- Learning Analytics
- Achievement System
- Email Notifications
- Push Notifications
- Mobile App
- Payment Gateway
- Team Learning

---

# 👨‍💻 Developed By

**Ragib Nehal Mahi**

Full Stack Developer

Email:
ragibnehalmahi504@gmail.com

---

# 📄 License

This project is licensed under the MIT License.
