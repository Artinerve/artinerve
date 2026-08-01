# The Marketing Memory Company

> **AI isn't the product. It's the interface.**
>
> We are building the memory layer for modern marketing.

---

## Overview

The Marketing Memory Company is building a persistent **Business Brain** that enables AI to understand a company's complete marketing history instead of starting from zero every conversation.

Unlike traditional AI assistants, every interaction contributes to an evolving body of organizational knowledge.

The platform remembers:

- Brand voice
- Products and services
- Customers
- Competitors
- Campaign history
- Landing pages
- Content
- Marketing playbooks
- Experiments
- Wins and failures
- Strategic decisions

Over time, the Business Brain becomes more valuable as it continuously compounds marketing knowledge.

---

## Vision

Most AI products answer questions.

We are building an AI-powered marketing operating system that helps businesses remember everything, make better decisions, and continuously improve.

The long-term goal is to become the first application marketers open every morning—not because they need another chatbot, but because it tells them what matters and what to do next.

See:

`docs/vision.md`

---

## Core Principles

- Memory is the product.
- AI is replaceable.
- Context beats prompts.
- Knowledge compounds over time.
- Every interaction improves future decisions.
- Structured data is more valuable than chat history.

---

## Repository Structure

```
marketing-memory/

├── apps/
│   └── web/
│       ├── app/
│       ├── components/
│       ├── lib/
│       ├── hooks/
│       └── types/
│
├── docs/
│   ├── vision.md
│   ├── product-requirements.md
│   ├── technical-architecture.md
│   ├── database-schema.md
│   ├── api-spec.md
│   ├── ui-ux.md
│   ├── claude.md
│   └── roadmap.md
│
├── packages/
│
└── README.md
```

---

## Technology Stack

| Layer | Technology |
|--------|------------|
| Frontend | Next.js (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Database | PostgreSQL (Supabase) |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| Vector Search | pgvector |
| Payments | Stripe |
| Email | Resend |
| AI Provider | LLM API (Anthropic initially) |
| Hosting | Vercel |
| Source Control | GitHub |

---

## High-Level Architecture

```
User

↓

Dashboard

↓

Business Brain

↓

Memory Retrieval

↓

LLM

↓

Response

↓

Knowledge Saved

↓

Business Brain becomes smarter
```

The application owns the memory.

The language model generates responses.

---

## Project Status

Current Phase:

**MVP Development**

Primary objective:

Prove that persistent marketing memory produces better marketing decisions than a generic AI chatbot.

---

## Getting Started

```bash
git clone <repository>

cd apps/web

npm install

cp .env.example .env.local

npm run dev
```

Configure:

- Supabase
- Stripe
- Resend
- LLM Provider

---

## Documentation

All project documentation lives inside `/docs`.

Every significant architectural decision should be documented before implementation.

Documentation is considered part of the source code.

---

## Development Roadmap

Development follows the milestones defined in:

`docs/roadmap.md`

Do not build features outside the roadmap without updating the documentation first.

---

## AI Development Guidelines

Before writing code, every AI coding assistant must read:

`docs/claude.md`

The documentation defines:

- architecture
- coding standards
- project conventions
- implementation priorities
- non-negotiable engineering rules

---

## Long-Term Vision

The language model may change.

The accumulated marketing knowledge does not.

Every campaign, every experiment, every lesson learned, and every strategic decision becomes part of a company's permanent Business Brain.

That persistent knowledge—not the AI model—is the foundation of this platform.
