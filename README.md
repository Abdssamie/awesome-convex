<!--lint ignore awesome-gitbook-age-->
<a href="https://www.convex.dev/">
  <img src="https://raw.githubusercontent.com/Abdssamie/awesome-convex/main/logos/SVG/logo-white.svg" align="right" width="200" alt="Convex logo" />
</a>

# Awesome Convex  [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of [Convex](https://www.convex.dev/) resources for building reactive full-stack applications.

[Convex](https://www.convex.dev/) is an open-source reactive database and backend platform that keeps your app in sync. Write your database schema and server functions in TypeScript.

## Contents

- [Official Resources](#official-resources)
- [Documentation](#documentation)
- [Getting Started](#getting-started)
- [Templates & Starters](#templates--starters)
- [Official Libraries & Components](#official-libraries--components)
- [Integrations](#integrations)
- [Community & Learning](#community--learning)
- [Videos & Tutorials](#videos--tutorials)
- [Example Projects](#example-projects)
- [Open Source Projects](#open-source-projects)

## Official Resources

- [Website](https://www.convex.dev/) - Official Convex website
- [GitHub Organization](https://github.com/get-convex) - Official Convex GitHub
- [Open Source Backend](https://github.com/get-convex/convex-backend) - Open-source Convex backend (Rust/TypeScript)
- [Convex Cloud](https://dashboard.convex.dev/) - Cloud dashboard

## Documentation

- [Convex Docs](https://docs.convex.dev/) - Full documentation
- [Database](https://docs.convex.dev/database) - Database schema and queries
- [Functions](https://docs.convex.dev/functions) - Queries, mutations, and actions
- [Authentication](https://docs.convex.dev/auth) - Authentication guide
- [HTTP Actions](https://docs.convex.dev/functions/http-actions) - HTTP endpoints and webhooks
- [Scheduling](https://docs.convex.dev/scheduling) - Cron jobs and scheduled functions

## Getting Started

- [Quickstart](https://docs.convex.dev/quickstart) - Official quickstart guide
- [Tutorial: Build a Chat App](https://docs.convex.dev/tutorial/) - Step-by-step chat app tutorial
- [React Quickstart](https://docs.convex.dev/quickstart/react) - Web React apps
- [Next.js Quickstart](https://docs.convex.dev/quickstart/nextjs) - Next.js integration
- [React Native Quickstart](https://docs.convex.dev/quickstart/react-native) - Mobile apps with Expo

## Templates & Starters

### Official Templates

- [Convex Templates](https://github.com/get-convex/templates) - Official template repository
- [Bare Template](https://github.com/get-convex/template-bare) - Minimal Convex + TypeScript setup
- [Template Gallery](https://www.convex.dev/templates) - All official templates

### Community Templates

- [Convex TanStack SaaS Starter](https://www.convex.dev/templates/convex-saas) - Production-ready SaaS starter with Stripe, TanStack, Resend
- [v1 Open-source Starter Kit](https://www.convex.dev/templates/v1-run) - Production-ready SaaS based on Midday
- [Next.js Starter Kit with Convex](https://github.com/acelords/nextjs-starter-kit-convex) - Modern Next.js 15 + Tailwind + Convex
- [Next.js + Clerk Template](https://github.com/get-convex/convex-nextauth-template) - Auth.js (NextAuth) integration
- [Turbo Monorepo](https://github.com/get-convex/turbo-expo-nextjs-clerk-convex-monorepo) - Turborepo with Next.js, Expo, Clerk
- [Product Plate](https://github.com/rodrgds/productplate) - SvelteKit and Convex starter with auth, billing, realtime data, AI, tests, and deployment setup

### AI Templates

- [Template Gallery](https://www.convex.dev/templates) - Includes AI chatbot template with OpenAI
- [Convex + ChatGPT Tutorial](https://stack.convex.dev/real-time-ai-chat-with-convex-and-chatgpt) - Building AI chat systems

## Official Libraries & Components

### Client Libraries

- [convex-js](https://github.com/get-convex/convex-js) - TypeScript/JavaScript client (official)
- [convex-py](https://github.com/get-convex/convex-py) - Python client library
- [convex-rs](https://github.com/get-convex/convex-rs) - Rust client library

### Official Components

- [convex-helpers](https://github.com/get-convex/convex-helpers) - Reusable backend components
- [convex-resend](https://github.com/get-convex/resend) - Email integration component
- [convex-stripe](https://github.com/get-convex/stripe) - Stripe payment integration
- [convex-rate-limiter](https://github.com/get-convex/rate-limiter) - Rate limiting
- [convex-crons](https://github.com/get-convex/crons) - Scheduled functions
- [convex-action-retrier](https://github.com/get-convex/action-retrier) - Retry mechanism for actions

### Demo Apps

- [convex-demos](https://github.com/get-convex/convex-demos) - Official demo applications
- [Stripe Demo](https://github.com/get-convex/convex-stripe-demo) - Stripe integration example
- [Resend Demo](https://github.com/get-convex/resend-demo) - Email integration example

## Integrations

### Authentication

- [Clerk](https://docs.convex.dev/auth/clerk) - Official Clerk integration
- [Auth.js (NextAuth)](https://stack.convex.dev/nextauth) - Convex with Auth.js
- [Auth0](https://www.convex.dev/templates/fullstack) - Auth0 example

### Payments

- [Stripe](https://github.com/get-convex/stripe) - Official Stripe component
- [Stripe Demo](https://github.com/get-convex/convex-stripe-demo) - Full Stripe integration example

### Email

- [Resend](https://www.convex.dev/components/resend) - Official Resend component
- [Resend Blog Post](https://stack.convex.dev/convex-resend) - Setup guide
- [Transactional Email with Bluefox](https://stack.convex.dev/bluefox-convex-developers-email-integration-guide) - AWS SES alternative

### External APIs & Services

- [HTTP Actions](https://docs.convex.dev/functions/http-actions) - Webhooks and API endpoints
- [Twilio Integration](https://codetv.dev/blog/react-sms-to-database-convex-twilio-clerk) - SMS handling with Twilio
- [Vercel AI SDK](https://github.com/sshader/next-openai-app-with-convex) - OpenAI integration

### UI & Frameworks

- [Next.js](https://docs.convex.dev/quickstart/nextjs) - Official Next.js integration
- [React Native & Expo](https://docs.convex.dev/quickstart/react-native) - Mobile development
- [TanStack](https://www.convex.dev/templates/convex-saas) - TanStack Router integration

## Community & Learning

### Developer Portal

- [Stack](https://stack.convex.dev/) - Developer blog with articles, tutorials, and patterns
- [Stack: Articles](https://stack.convex.dev/articles) - All articles
- [Stack: Walkthroughs](https://stack.convex.dev/tag/Walkthroughs) - Step-by-step guides
- [Stack: AI](https://stack.convex.dev/tag/AI) - AI-related content
- [Stack: Patterns](https://stack.convex.dev/tag/Patterns) - Best practices

### Community

- [Discord](https://discord.gg/convex) - Official Discord community
- [Convex Champions](https://www.convex.dev/community) - Community ambassadors program
- [Open Source Program](https://www.convex.dev/open-source-program) - OSS support and credits

### Articles & Blog Posts

- [Why I picked Convex over Firebase, Supabase, and Neon](https://stack.convex.dev/why-choose-convex-database-for-backend) - Comparison article
- [Convex vs Supabase](https://www.convex.dev/compare/supabase) - Feature comparison
- [Authentication Best Practices](https://stack.convex.dev/authentication-best-practices-convex-clerk-and-nextjs) - Clerk + Convex guide
- [Self-hosting Convex](https://stack.convex.dev/developing-with-the-oss-backend) - Open source backend guide

## Videos & Tutorials

### Official YouTube

- [Convex YouTube Channel](https://www.youtube.com/@convex-dev) - Official channel
- [Convex Tutorials Playlist](https://www.youtube.com/playlist?list=PLMwCFr4NqgMqmRXchE4InE1RWjpecfN9E) - Official tutorials

### Community Tutorials

- [Build a Real-Time Google Docs Clone](https://www.youtube.com/watch?v=S39r0TuSnNc) - HackMIT 2024 Workshop
- [Real-Time Slack Clone](https://www.youtube.com/playlist?list=PLMwCFr4NqgMqmRXchE4InE1RWjpecfN9E) - Next.js + Convex tutorial
- [Next.js + Convex + ShadCN + Stripe](https://www.youtube.com/watch?v=bTY0fa8p8D0) - Full stack setup
- [Building a Subscription SaaS](https://www.youtube.com/watch?v=Vjtn9pWAZDI) - Stripe integration tutorial
- [React Native + Convex Tutorial](https://www.youtube.com/watch?v=UgLN9O930vE) - Expo + Convex mobile app
- [AI Caption Editor with React Native](https://www.youtube.com/watch?v=Snw0b-PMhsU) - Convex + ElevenLabs + Expo
- [The Ultimate Convex Beginner Tutorial](https://www.youtube.com/watch?v=608khv7qqOI) - Beginner-friendly intro

## Example Projects

- [Convex Demos](https://github.com/get-convex/convex-demos) - Official demo apps
- [Fullstack Project Management](https://www.convex.dev/templates/fullstack) - Task management example
- [Real-time Chat](https://docs.convex.dev/tutorial/) - Built in official tutorial
- [AI Chat with ChatGPT](https://stack.convex.dev/real-time-ai-chat-with-convex-and-chatgpt) - AI-powered chat
- [Cross-platform Expo App](https://www.convex.dev/can-do/mobile-apps) - Web + mobile example

## Open Source Projects

- [Self-hosted Convex Backend](https://github.com/get-convex/convex-backend) - Open source database
- [Convex Agent Plugins](https://github.com/get-convex/convex-agent-plugins) - AI coding agent tools
- [Prosemirror Sync](https://github.com/get-convex/prosemirror-sync) - Rich text editor sync
- [Sharded Counter](https://github.com/get-convex/sharded-counter) - Distributed counters
- [Workflow](https://github.com/get-convex/workflow) - Workflow abstractions

## Contributing

Contributions are welcome! Please read the [contribution guidelines](CONTRIBUTING.md) first.

---

This list is not affiliated with Convex. All resources belong to their respective owners.
