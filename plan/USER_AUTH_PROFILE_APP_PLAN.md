# User Auth & Profile Management App — Comprehensive Plan

> **Date:** May 2026  
> **Purpose:** Demonstrate user authentication, profile creation, editing, and viewing using a modern full-stack architecture.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Tech Stack Analysis & Justification](#2-tech-stack-analysis--justification)
3. [System Architecture Overview](#3-system-architecture-overview)
4. [Authentication Flow](#4-authentication-flow)
5. [Profile CRUD Flow](#5-profile-crud-flow)
6. [API Layer Integration](#6-api-layer-integration)
7. [Caching Strategy](#7-caching-strategy)
8. [Database Models](#8-database-models)
9. [Project Structure](#9-project-structure)
10. [Testing Strategy](#10-testing-strategy)
11. [Cloud Infrastructure](#11-cloud-infrastructure)

---

## 1. Executive Summary

This app is a **User Identity & Profile Management Platform** built on a cloud-native, type-safe, full-stack architecture. It demonstrates:

- **OAuth 2.0 / OIDC authentication** via Microsoft Entra ID (Azure AD)
- **Session management** using JWT + NextAuth 5
- **Profile CRUD** (Create / Read / Update / Delete)
- **Optimistic UI** via TanStack Query
- **AI-assisted interactions** via CopilotKit v2
- **Secure, auditable** data layer with Prisma 7 + PostgreSQL 17 (Aurora)
- **Edge-ready caching** with Redis 7 (ElastiCache)
- **End-to-end type safety** through TypeScript strict mode

---

## 2. Tech Stack Analysis & Justification

### 2.1 Frontend Framework — Next.js 16

| Framework      | Rendering          | DX        | Community     | Auth Integration | Chosen?    |
| -------------- | ------------------ | --------- | ------------- | ---------------- | ---------- |
| **Next.js 16** | SSR, SSG, RSC, ISR | Excellent | Largest       | Native           | ✅ **YES** |
| Remix v3       | SSR-first, no SSG  | Good      | Mid-size      | Manual setup     | ❌         |
| SvelteKit 3    | SSR + SSG          | Excellent | Growing       | Manual setup     | ❌         |
| Nuxt 4         | SSR + SSG          | Good      | Vue ecosystem | Manual setup     | ❌         |

**Why Next.js 16:**

- **React Server Components (RSC)** allow server-side data fetching eliminating client waterfalls — profile data loads instantly on first paint.
- **Server Actions** remove the need for a separate Express/Fastify API layer for mutations (profile update hits a server action directly).
- **App Router** provides collocated layouts, loading/error states, and route groups — critical for separating `(auth)` and `(dashboard)` segments.
- **Edge Middleware** intercepts every request for JWT verification before a single line of page code runs.
- **Remix** is excellent but lacks RSC and has a smaller ecosystem for Radix/shadcn patterns.
- **SvelteKit** has no React ecosystem — incompatible with Radix UI, TanStack, CopilotKit.
- **Nuxt** is Vue-based — same incompatibility issue.

---

### 2.2 UI Library — React 19

| Library      | Concurrent Mode | RSC Support | Ecosystem  | Chosen?    |
| ------------ | --------------- | ----------- | ---------- | ---------- |
| **React 19** | ✅ Full         | ✅ Native   | Largest    | ✅ **YES** |
| Vue 3        | N/A             | N/A         | Large      | ❌         |
| Svelte 5     | N/A             | Partial     | Growing    | ❌         |
| Angular 18   | Signals-based   | No          | Enterprise | ❌         |

**Why React 19:**

- `useOptimistic` is native — profile edits update the UI instantly before the server responds.
- `use()` hook eliminates boilerplate for suspense + context consumption.
- **Actions API** integrates seamlessly with Next.js Server Actions for form handling without extra libraries.
- `useFormStatus` gives real-time pending states for submit buttons.
- Vue/Svelte/Angular don't integrate with Radix UI, CopilotKit, or Next.js RSC — core requirements of this stack.

---

### 2.3 Component Library — Radix UI

| Library           | Accessibility      | Headless       | Design System Control | Bundle Size           | Chosen?    |
| ----------------- | ------------------ | -------------- | --------------------- | --------------------- | ---------- |
| **Radix UI**      | WAI-ARIA compliant | ✅ Full        | ✅ Full               | Tiny (tree-shakeable) | ✅ **YES** |
| MUI (Material UI) | Good               | ❌ Opinionated | Limited               | Large (~300KB)        | ❌         |
| Ant Design        | Good               | ❌ Opinionated | Limited               | Very large            | ❌         |
| Chakra UI v3      | Good               | Partial        | Medium                | Medium                | ❌         |

**Why Radix UI:**

- **Unstyled by design** — Tailwind CSS 4 applies all visual styling, maintaining a single source of truth.
- Every primitive (Dialog, DropdownMenu, Avatar, Tabs) is **keyboard navigable and screen-reader compatible** out of the box — WCAG 2.2 AA compliance without manual ARIA wrangling.
- **Zero runtime CSS** — pairs perfectly with Tailwind's compile-time stylesheet.
- Profile modals (edit dialog), avatar dropdowns, and tab panels are built from Radix primitives without fighting a design system's opinions.
- MUI forces Material Design aesthetics — not suitable for a custom brand.
- Ant Design adds >500KB gzipped; unacceptable for a performance-focused app.

---

### 2.4 CSS Framework — Tailwind CSS 4

| Framework            | Build Speed         | Bundle Size       | DX        | Customization | Chosen?    |
| -------------------- | ------------------- | ----------------- | --------- | ------------- | ---------- |
| **Tailwind CSS 4**   | Oxide engine (Rust) | CSS-only, minimal | Excellent | Full          | ✅ **YES** |
| styled-components v6 | Slow (runtime)      | Large (JS in CSS) | Good      | Good          | ❌         |
| CSS Modules          | Fast                | Minimal           | Average   | Full          | ❌         |
| UnoCSS               | Very fast           | Minimal           | Good      | Full          | ❌         |

**Why Tailwind CSS 4:**

- The **Oxide engine** (Rust-based) makes full rebuilds instant — critical during rapid profile UI iteration.
- **CSS-first config** (`@theme` directive) replaces `tailwind.config.js` entirely — cleaner project root.
- Native **container queries**, **cascade layers**, and **`@starting-style`** transitions without plugins.
- Pairs with Radix UI perfectly: unstyled components + utility classes = full design control.
- styled-components creates runtime CSS injection — increases hydration cost and breaks RSC compatibility.
- CSS Modules requires context-switching between JSX and `.module.css` files — slower development.

---

### 2.5 Data Visualization — D3.js v7

| Library      | Customization | Bundle Size          | Learning Curve | RSC Compatible          | Chosen?    |
| ------------ | ------------- | -------------------- | -------------- | ----------------------- | ---------- |
| **D3.js v7** | Unlimited     | Modular (tree-shake) | Steep          | ✅ (render server-side) | ✅ **YES** |
| Chart.js 4   | Limited       | ~200KB               | Low            | ❌ (canvas/DOM)         | ❌         |
| Recharts 3   | Medium        | ~300KB               | Low            | Partial                 | ❌         |
| Victory 5    | Medium        | Large                | Medium         | ❌                      | ❌         |

**Why D3.js:**

- Profile analytics (login frequency heatmaps, activity timelines) require **pixel-perfect custom layouts** that charting libraries cannot produce.
- D3's modular imports mean only `d3-scale`, `d3-shape`, and `d3-axis` are bundled — ~15KB total.
- D3 can render to SVG on the server (RSC), shipping static markup before any JS loads.
- Recharts wraps D3 but adds its own abstraction layer — less control, more bundle.
- Chart.js uses `<canvas>` — not accessible, not server-renderable.

---

### 2.6 Server State — TanStack React Query v5

| Library               | Cache Invalidation    | Optimistic Updates        | DevTools       | Chosen?    |
| --------------------- | --------------------- | ------------------------- | -------------- | ---------- |
| **TanStack Query v5** | Intelligent key-based | ✅ Native `useOptimistic` | Excellent      | ✅ **YES** |
| SWR 3                 | Basic                 | Manual                    | Basic          | ❌         |
| RTK Query             | Good                  | Manual                    | Redux DevTools | ❌         |
| Apollo Client 4       | GraphQL-only          | Good                      | Good           | ❌         |

**Why TanStack Query:**

- `useMutation` + `invalidateQueries` means editing a profile auto-refreshes the view page without manual state management.
- **Background refetching** keeps profile data fresh across multiple browser tabs.
- Integrates directly with Next.js App Router via `HydrationBoundary` — server prefetches profile data, client hydrates seamlessly.
- SWR lacks mutation helpers and optimistic update primitives.
- RTK Query requires Redux boilerplate inconsistent with a React Context state model.
- Apollo Client is designed for GraphQL — adding overhead for a REST/Server Action app.

---

### 2.7 Client State — React Context

| Solution          | Bundle Size     | Boilerplate | DevTools       | Chosen?    |
| ----------------- | --------------- | ----------- | -------------- | ---------- |
| **React Context** | Zero (built-in) | Minimal     | React DevTools | ✅ **YES** |
| Zustand 5         | ~1KB            | Minimal     | Good           | ❌         |
| Jotai 3           | ~3KB            | Low         | Good           | ❌         |
| Redux Toolkit 3   | ~50KB           | High        | Excellent      | ❌         |

**Why React Context:**

- The only client state needed is **user session** (name, email, avatar, role) — available from NextAuth's `SessionProvider` which is React Context under the hood.
- No complex shared state mutations that would warrant Zustand/Jotai.
- Adding Zustand for session data is over-engineering a solved problem.
- Redux adds 50KB+ for simple auth state — unjustifiable.

---

### 2.8 Runtime — Node.js 24

| Runtime        | Performance       | ESM Support | Native APIs          | Ecosystem | Chosen?    |
| -------------- | ----------------- | ----------- | -------------------- | --------- | ---------- |
| **Node.js 24** | Excellent (V8 12) | ✅ Full     | ✅ Fetch, WebStreams | Largest   | ✅ **YES** |
| Deno 2         | Excellent         | ✅ Full     | ✅ Excellent         | Small     | ❌         |
| Bun 2          | Fastest raw       | ✅ Full     | Good                 | Growing   | ❌         |
| Python FastAPI | N/A               | N/A         | N/A                  | Different | ❌         |

**Why Node.js 24:**

- Next.js 16's runtime **is Node.js** — no adapter layer.
- **Prisma 7** ORM is Node.js-native; Deno/Bun compatibility requires extra shims.
- AWS ECS images are built on Node.js — consistent local dev and production runtime.
- LTS designation ensures stability and security patches for the app's lifetime.
- Bun is faster for raw compute but **Prisma's query engine** (Rust binary) is the real bottleneck — not the JS runtime.

---

### 2.9 Authentication — NextAuth 5

| Solution       | OAuth Providers | Session Strategy | Self-hosted | Next.js Integration | Chosen?    |
| -------------- | --------------- | ---------------- | ----------- | ------------------- | ---------- |
| **NextAuth 5** | 50+ providers   | JWT + Database   | ✅ Yes      | Native              | ✅ **YES** |
| Clerk v5       | 15+ providers   | Managed          | ❌ SaaS     | Good                | ❌         |
| Auth0          | 30+ providers   | Managed          | ❌ SaaS     | Good                | ❌         |
| Supabase Auth  | Limited         | Managed          | Partial     | Good                | ❌         |

**Why NextAuth 5:**

- **Fully self-hosted** — JWT tokens never leave our AWS infrastructure; critical for enterprise/HIPAA-adjacent data.
- Native **Microsoft Entra ID provider** built-in — zero custom OAuth flow implementation.
- **App Router compatible** `auth()` helper works in RSC, Server Actions, Middleware — consistent API everywhere.
- `callbacks.jwt` and `callbacks.session` allow injecting custom claims (role, profileId) into the JWT.
- Clerk/Auth0 are SaaS — monthly costs scale with MAU; vendor lock-in risk for token format changes.
- Supabase Auth ties you to Supabase's database — incompatible with AWS Aurora requirement.

---

### 2.10 Identity Provider — Microsoft Entra ID (Azure AD)

| Provider               | Enterprise SSO | MFA           | B2B Federation    | Chosen?    |
| ---------------------- | -------------- | ------------- | ----------------- | ---------- |
| **Microsoft Entra ID** | ✅ Native      | ✅ TOTP/FIDO2 | ✅ Guest accounts | ✅ **YES** |
| Google Workspace       | Limited B2B    | ✅            | Limited           | ❌         |
| Okta                   | ✅ Excellent   | ✅            | ✅                | ❌         |
| AWS Cognito            | Limited        | ✅            | Limited           | ❌         |

**Why Entra ID:**

- Most enterprise organizations (Syngenta target audience) are already on **Microsoft 365** — employees use existing credentials, no new password to manage.
- **Conditional Access Policies** enforce MFA, device compliance, location restrictions server-side — not in our app code.
- **App Roles** in the Entra manifest map to `role` in JWT claims — role-based access without a custom roles table.
- Okta has equivalent features but costs significantly more per identity.
- AWS Cognito lacks advanced B2B federation and has a dated UI.

---

### 2.11 Database — PostgreSQL 17 / Aurora

| Database                   | ACID             | JSON Support | Scalability         | Schema Strictness | Chosen?    |
| -------------------------- | ---------------- | ------------ | ------------------- | ----------------- | ---------- |
| **PostgreSQL 17 / Aurora** | ✅ Full          | ✅ JSONB     | Horizontal (Aurora) | Strict            | ✅ **YES** |
| MySQL 8                    | ✅ Full          | ✅ Limited   | Limited             | Strict            | ❌         |
| MongoDB 7                  | ✅ (replica set) | Native       | Excellent           | Schema-less       | ❌         |
| CockroachDB                | ✅ Distributed   | ✅           | Excellent           | Strict            | ❌         |

**Why PostgreSQL 17 / Aurora:**

- **Aurora PostgreSQL** is wire-compatible with PostgreSQL 17 — local dev uses `docker compose` Postgres 17, production uses Aurora without code changes.
- Aurora **Global Database** provides cross-region read replicas — sub-10ms profile reads worldwide.
- **JSONB** columns store profile preferences and social links with indexable, queryable structure — no schema migration needed for each new preference key.
- `pg_trgm` extension enables **fuzzy profile search** on name/bio fields.
- MongoDB is schema-less — dangerous for user/auth data where referential integrity matters.
- CockroachDB adds distributed transaction complexity not needed at this scale.

---

### 2.12 ORM — Prisma 7

| ORM           | Type Safety             | Migrations          | Query API       | Performance        | Chosen?    |
| ------------- | ----------------------- | ------------------- | --------------- | ------------------ | ---------- |
| **Prisma 7**  | ✅ Full generated types | ✅ `prisma migrate` | Intuitive       | Good (Rust engine) | ✅ **YES** |
| Drizzle ORM 2 | ✅ Inferred from schema | ✅ `drizzle-kit`    | SQL-like        | Excellent          | ❌         |
| TypeORM 1     | Partial                 | ✅                  | Decorator-based | Average            | ❌         |
| Knex.js       | ❌ Manual types         | ✅                  | Raw SQL-like    | Good               | ❌         |

**Why Prisma 7:**

- **`prisma generate`** produces TypeScript types directly from the schema — `User`, `Profile`, `Account` types auto-update when schema changes, catching breaking changes at compile time.
- `prisma migrate dev` creates timestamped SQL migration files that are committed to git — full audit trail of schema evolution.
- **Prisma Studio** gives a visual database browser in development.
- **Drizzle ORM** is a strong alternative (better performance, smaller bundle) but its developer experience for complex relation queries is less ergonomic than Prisma's `include`.
- TypeORM's decorator pattern conflicts with Prisma's schema-first approach and has poor Next.js RSC compatibility.

---

### 2.13 Caching — Redis 7 / ElastiCache

| Solution                  | Data Structures        | Pub/Sub | Persistence | Managed on AWS | Chosen?    |
| ------------------------- | ---------------------- | ------- | ----------- | -------------- | ---------- |
| **Redis 7 / ElastiCache** | Rich (Hash, Set, ZSet) | ✅      | ✅ AOF/RDB  | ✅ ElastiCache | ✅ **YES** |
| Memcached                 | Key-Value only         | ❌      | ❌          | ✅ ElastiCache | ❌         |
| DynamoDB DAX              | Key-Value              | ❌      | ✅          | ✅ Native      | ❌         |
| Varnish                   | HTTP only              | ❌      | ❌          | Self-managed   | ❌         |

**Why Redis 7:**

- **Hash data structure** stores profile cache fields individually — update one field without re-fetching the full profile object.
- **TTL per key** — profile cache expires in 5 minutes; JWT blocklist entries expire at token expiration time.
- **`SETNX` (SET if Not eXists)** implements distributed rate limiting for login attempts.
- Pub/Sub notifies other ECS instances when a profile is updated — cache invalidation across the cluster.
- Memcached cannot store complex structures or support Pub/Sub.
- DynamoDB DAX only caches DynamoDB reads — incompatible with Aurora/PostgreSQL.

---

### 2.14 Testing — Vitest 4, MSW 2, Playwright

| Tool           | Type             | Speed                | Mocking           | Chosen?    |
| -------------- | ---------------- | -------------------- | ----------------- | ---------- |
| **Vitest 4**   | Unit/Integration | Fastest (Vite)       | ✅ vi.mock        | ✅ **YES** |
| Jest 30        | Unit/Integration | Slower (Jest runner) | ✅ jest.mock      | ❌         |
| **MSW 2**      | API Mocking      | N/A                  | Service Worker    | ✅ **YES** |
| nock           | API Mocking      | N/A                  | Node intercept    | ❌         |
| **Playwright** | E2E              | Fast (parallel)      | Network intercept | ✅ **YES** |
| Cypress 14     | E2E              | Slower               | cy.intercept      | ❌         |

**Why this testing triad:**

- **Vitest** shares the Vite config — no separate Babel/ts-jest setup. ESM-native. Runs 10x faster than Jest for the same test suite.
- **MSW 2** mocks API calls at the network layer (Service Worker in browser, `node-fetch` intercept in Node) — same mocks work in both Vitest and Playwright.
- **Playwright** runs auth flows, profile edits, and navigation tests in real Chromium/Firefox/WebKit — catches cross-browser regressions Jest/Vitest cannot.

---

## 3. System Architecture Overview

```mermaid
flowchart TB
    subgraph Client["Browser / Client"]
        RC[React 19 Components]
        TQ[TanStack Query Cache]
        CTX[React Context - Session]
        CK[CopilotKit v2 UI]
    end

    subgraph NextJS["Next.js 16 Server (ECS)"]
        MW[Edge Middleware - JWT Guard]
        RSC[React Server Components]
        SA[Server Actions]
        AR[App Router API Routes]
        PROXY[Catch-All Proxy /api/proxy/*]
        SDK[Custom SDK Layer]
        CKBE[CopilotKit Runtime]
    end

    subgraph Auth["Auth Layer"]
        NA[NextAuth 5]
        ENTRA[Microsoft Entra ID]
        JWT_S[JWT Signing - KMS]
    end

    subgraph Data["Data Layer"]
        PG[(PostgreSQL 17 / Aurora)]
        PR[Prisma 7 ORM]
        RD[(Redis 7 / ElastiCache)]
    end

    subgraph AWS["AWS Infrastructure"]
        ECS[ECS Fargate Cluster]
        KMS[KMS - Key Management]
        SM[Secrets Manager]
        S3[S3 - Avatar Storage]
        ALB[Application Load Balancer]
    end

    Browser -->|HTTPS| ALB
    ALB --> ECS
    ECS --> NextJS

    RC <-->|fetch / mutations| TQ
    TQ <-->|Server Actions / API| NextJS
    CK --> CKBE

    MW -->|Verify JWT| JWT_S
    MW -->|Block unauthenticated| NA
    NA -->|OAuth 2.0 PKCE| ENTRA
    ENTRA -->|id_token + access_token| NA
    NA -->|Sign JWT| JWT_S
    JWT_S -->|KMS Encrypt| KMS

    RSC --> PR
    SA --> PR
    PR --> PG
    SA -->|Cache read/write| RD
    PROXY --> SDK
    SDK -->|External API calls| AR

    SM -->|DB credentials, secrets| PR
    S3 <-->|Avatar upload/download| SA
```

---

## 4. Authentication Flow

### 4.1 Initial Login Flow (OAuth 2.0 + PKCE + Entra ID)

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Middleware as Edge Middleware (JWT Guard)
    participant NextAuth as NextAuth 5
    participant Entra as Microsoft Entra ID
    participant KMS as AWS KMS
    participant Redis
    participant DB as PostgreSQL/Aurora
    participant Prisma

    User->>Browser: Navigate to /dashboard/profile
    Browser->>Middleware: GET /dashboard/profile
    Middleware->>Middleware: Check JWT cookie
    Middleware-->>Browser: Redirect 302 → /login
    Browser->>User: Render /login page

    User->>Browser: Click "Sign in with Microsoft"
    Browser->>NextAuth: GET /api/auth/signin/azure-ad
    NextAuth->>NextAuth: Generate PKCE code_verifier + code_challenge
    NextAuth->>Entra: Redirect → /oauth2/v2.0/authorize?response_type=code&code_challenge=...
    Entra->>User: Microsoft Login Page (MFA if required)
    User->>Entra: Enter credentials + MFA

    Entra->>NextAuth: GET /api/auth/callback/azure-ad?code=AUTH_CODE
    NextAuth->>Entra: POST /oauth2/v2.0/token (code + code_verifier)
    Entra-->>NextAuth: { id_token, access_token, refresh_token }
    NextAuth->>NextAuth: Validate id_token signature (JWKS)
    NextAuth->>NextAuth: Extract claims: sub, email, name, roles[]

    NextAuth->>Prisma: upsert User { email, name, image }
    Prisma->>DB: INSERT ... ON CONFLICT DO UPDATE
    DB-->>Prisma: User { id, email, role, profileId? }
    Prisma-->>NextAuth: User record

    NextAuth->>NextAuth: callbacks.jwt() → build JWT payload
    NextAuth->>KMS: Sign JWT with RSA-256 (KMS key)
    KMS-->>NextAuth: Signed JWT
    NextAuth->>Redis: SET session:{userId} = metadata (TTL: 7d)
    NextAuth-->>Browser: Set-Cookie: __Secure-next-auth.session-token (HttpOnly, Secure, SameSite=Lax)
    Browser->>Middleware: GET /dashboard/profile (with cookie)
    Middleware->>KMS: Verify JWT signature
    KMS-->>Middleware: Valid
    Middleware-->>Browser: Pass through → Render profile page
```

### 4.2 JWT Refresh Flow

```mermaid
flowchart TD
    A[Request with JWT Cookie] --> B{Is JWT expired?}
    B -- No --> C[Pass to RSC/Server Action]
    B -- Yes --> D{Is refresh_token valid?}
    D -- No --> E[Clear cookies → Redirect /login]
    D -- Yes --> F[POST /oauth2/v2.0/token with refresh_token]
    F --> G{Entra returns new tokens?}
    G -- No --> E
    G -- Yes --> H[Sign new JWT via KMS]
    H --> I[Update Redis session metadata]
    I --> J[Set new cookie]
    J --> C
```

### 4.3 Middleware Route Guard

```mermaid
flowchart LR
    subgraph Routes
        PUB["Public Routes\n/login\n/api/auth/*\n/api/health"]
        PROT["Protected Routes\n/dashboard/*\n/api/profile/*"]
        API["API Proxy Routes\n/api/proxy/*"]
    end

    REQ[Incoming Request] --> MW[Edge Middleware]
    MW --> CHK{Is public route?}
    CHK -- Yes --> PUB --> SRV[Next.js Server]
    CHK -- No --> JWT{Valid JWT?}
    JWT -- Yes --> ROLE{Has required role?}
    ROLE -- Yes --> PROT --> SRV
    ROLE -- No --> ERR403[403 Forbidden]
    JWT -- No --> LOGIN[Redirect /login]

    MW --> APICHK{Is /api/proxy/*?}
    APICHK -- Yes --> JWT
    JWT -- Yes (API) --> API --> SRV
```

---

## 5. Profile CRUD Flow

### 5.1 Profile Creation Flow (First Login)

```mermaid
sequenceDiagram
    participant NextAuth as NextAuth 5 callback
    participant SA as Server Action: createProfile
    participant Prisma
    participant DB as Aurora PostgreSQL
    participant Redis
    participant TQ as TanStack Query (Client)

    NextAuth->>SA: signIn callback → user.profileId is null
    SA->>Prisma: profile.create({ userId, bio: '', ... })
    Prisma->>DB: INSERT INTO "Profile" (userId, ...) RETURNING *
    DB-->>Prisma: Profile { id, userId, ... }
    Prisma-->>SA: Profile record
    SA->>Prisma: user.update({ profileId })
    Prisma->>DB: UPDATE "User" SET profileId WHERE id
    SA->>Redis: DEL profile:{userId}  (invalidate stale cache)
    SA-->>NextAuth: Profile created
    NextAuth-->>Browser: Redirect /dashboard/profile/setup
    Browser->>TQ: useQuery(['profile', userId])
    TQ->>SA: GET profile data (Server Action / RSC)
    SA-->>TQ: Fresh Profile data
    TQ-->>Browser: Render profile setup wizard
```

### 5.2 Profile View Flow

```mermaid
flowchart TD
    A[User navigates to /dashboard/profile] --> B[Edge Middleware - JWT check]
    B --> C[RSC: ProfilePage renders on server]
    C --> D{Check Redis cache\nprofile-userId}
    D -- Cache HIT --> E[Return cached Profile JSON]
    D -- Cache MISS --> F[Prisma: profile.findUnique\ninclude: user, socialLinks]
    F --> G[Aurora PostgreSQL query]
    G --> H[Profile data returned]
    H --> I[Store in Redis\nTTL: 300s]
    I --> E
    E --> J[RSC serializes data → HTML + RSC Payload]
    J --> K[Stream to Browser]
    K --> L[React hydrates client components]
    L --> M[TanStack Query HydrationBoundary\nseeds client cache]
    M --> N[Profile UI rendered\nName, Avatar, Bio, Social Links]
```

### 5.3 Profile Edit Flow (Optimistic Update)

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI (Client)
    participant TQ as TanStack Query
    participant SA as Server Action: updateProfile
    participant Prisma
    participant DB as Aurora PostgreSQL
    participant Redis
    participant S3

    User->>UI: Open Edit Dialog (Radix Dialog)
    User->>UI: Edit bio, location, upload avatar
    UI->>UI: useOptimistic → snapshot current state

    User->>UI: Click "Save"
    UI->>TQ: mutate({ bio, location, avatarFile })
    TQ->>UI: onMutate → apply optimistic update (UI shows new values instantly)

    TQ->>SA: Call updateProfile(formData)
    SA->>SA: Validate with Zod schema

    alt Avatar file present
        SA->>S3: Upload avatar to S3 (pre-signed PUT URL via KMS)
        S3-->>SA: avatarUrl (CloudFront CDN URL)
    end

    SA->>Prisma: profile.update({ bio, location, avatarUrl, ... })
    Prisma->>DB: UPDATE "Profile" WHERE userId = ?
    DB-->>Prisma: Updated Profile
    Prisma-->>SA: Profile record

    SA->>Redis: SET profile:{userId} = JSON(profile) TTL:300
    SA-->>TQ: { success: true, data: Profile }

    alt Success
        TQ->>TQ: invalidateQueries(['profile'])
        TQ->>UI: Re-fetch → confirms optimistic update
        UI->>User: Show success toast (Radix Toast)
    else Error
        TQ->>UI: onError → rollback optimistic state
        UI->>User: Show error toast with reason
    end
```

### 5.4 Profile Delete Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as React UI
    participant SA as Server Action: deleteAccount
    participant Prisma
    participant DB as Aurora PostgreSQL
    participant Redis
    participant NextAuth
    participant S3

    User->>UI: Click "Delete Account"
    UI->>UI: Radix AlertDialog — confirm prompt
    User->>UI: Type "DELETE" to confirm
    UI->>SA: deleteAccount({ userId, confirmText })
    SA->>SA: Verify confirmText === "DELETE"
    SA->>SA: Verify JWT userId matches request

    SA->>S3: Delete all avatar objects for userId
    SA->>Redis: DEL profile:{userId}
    SA->>Redis: DEL session:{userId}
    SA->>Prisma: profile.delete({ where: { userId } })
    Prisma->>DB: DELETE FROM "Profile" WHERE userId
    SA->>Prisma: user.delete({ where: { id: userId } })
    Prisma->>DB: DELETE FROM "User" WHERE id (cascades Account, Session)
    DB-->>Prisma: Deleted

    SA->>NextAuth: Trigger signOut (invalidate JWT)
    NextAuth-->>UI: Clear cookies
    UI-->>User: Redirect → /login with "Account deleted" message
```

---

## 6. API Layer Integration

### 6.1 Custom SDK + Catch-All Proxy Flow

```mermaid
flowchart TD
    subgraph Client
        UI[React Component]
        HOOK[useExternalData hook]
        TQ[TanStack Query]
    end

    subgraph NextJS_Server["Next.js Server"]
        PROXY["Catch-All Route\n/api/proxy/[...path]/route.ts"]
        SDK["Custom SDK\nsrc/lib/sdk/index.ts"]
        SDKM["SDK Methods:\n.get(), .post(), .patch()"]
        AUTH_HDR["Inject Auth Headers\nAuthorization: Bearer {service_token}\nX-Request-ID: uuid\nX-User-ID: userId"]
    end

    subgraph External["External Services"]
        EXT_API["External API Service"]
        RATE["Rate Limiter (Redis)"]
    end

    UI --> HOOK
    HOOK --> TQ
    TQ -->|"GET /api/proxy/users/profile-stats"| PROXY
    PROXY -->|Verify JWT cookie| AUTH_HDR
    AUTH_HDR --> SDK
    SDK --> SDKM
    SDKM -->|"HTTP request with service credentials"| RATE
    RATE --> EXT_API
    EXT_API -->|Response| SDKM
    SDKM -->|Transform + sanitize| PROXY
    PROXY -->|Sanitized JSON| TQ
    TQ --> UI
```

**Catch-All Proxy — Security Model:**

```mermaid
flowchart LR
    REQ["Client Request\n/api/proxy/**"] --> V1{JWT Valid?}
    V1 -- No --> R401[401 Unauthorized]
    V1 -- Yes --> V2{Path in allowlist?}
    V2 -- No --> R403[403 Forbidden]
    V2 -- Yes --> V3{Rate limit check\nRedis INCR}
    V3 -- Exceeded --> R429[429 Too Many Requests]
    V3 -- OK --> STRIP["Strip sensitive headers\nForward to SDK"]
    STRIP --> INJECT["Inject service credentials\nfrom Secrets Manager"]
    INJECT --> FWD[Forward to External API]
    FWD --> RESP[Return sanitized response]
```

### 6.2 CopilotKit v2 Integration

```mermaid
sequenceDiagram
    participant User
    participant CK_UI as CopilotKit UI\n(CopilotSidebar)
    participant CK_RT as CopilotKit Runtime\n(/api/copilotkit)
    participant ACTIONS as CopilotKit Actions
    participant SA as Server Actions
    participant DB as Aurora PostgreSQL

    User->>CK_UI: "Update my bio to [new bio]"
    CK_UI->>CK_RT: POST /api/copilotkit { messages, tools }
    CK_RT->>CK_RT: LLM processes intent (GPT-4o / Claude)
    CK_RT->>ACTIONS: Call tool: updateProfileBio({ bio: "new bio" })
    ACTIONS->>SA: updateProfile({ bio })
    SA->>DB: UPDATE Profile SET bio WHERE userId
    DB-->>SA: Updated
    SA-->>ACTIONS: { success: true }
    ACTIONS-->>CK_RT: Tool result
    CK_RT-->>CK_UI: Stream: "Your bio has been updated to..."
    CK_UI->>User: Show AI response + trigger TQ invalidation
    CK_UI->>CK_UI: useCopilotReadable syncs profile state → AI always has fresh context
```

---

## 7. Caching Strategy

```mermaid
flowchart TD
    subgraph Caching["Redis 7 Cache Layers"]
        PC["Profile Cache\nKey: profile:{userId}\nTTL: 300s\nType: JSON String"]
        SES["Session Metadata\nKey: session:{userId}\nTTL: 7d\nType: Hash"]
        RL["Rate Limiter\nKey: rl:{ip}:{route}\nTTL: 60s\nType: Counter"]
        BL["JWT Blocklist\nKey: jwtblock:{jti}\nTTL: token expiry\nType: String"]
        LOCK["Distributed Lock\nKey: lock:{resource}\nTTL: 30s\nType: String (NX)"]
    end

    subgraph Events
        LOGIN[User Login] --> SES
        LOGIN --> BL
        PROFILE_VIEW[Profile View] --> PC
        PROFILE_EDIT[Profile Edit] -->|DEL + SET| PC
        LOGOUT[Logout] --> BL
        LOGOUT -->|DEL| SES
        API_CALL[API Proxy Call] --> RL
        CONCURRENT_EDIT[Concurrent Edit] --> LOCK
    end
```

**Cache invalidation strategy:**

```mermaid
flowchart LR
    EDIT[Server Action: updateProfile] --> A[Write to PostgreSQL]
    A --> B{Success?}
    B -- Yes --> C[DEL profile:{userId}]
    C --> D[SET profile:{userId} = new data, TTL 300s]
    D --> E[Pub/Sub PUBLISH profile.updated userId]
    E --> F[Other ECS instances receive event]
    F --> G[DEL their local Redis cache entry]
    B -- No --> H[Return error, no cache change]
```

---

## 8. Database Models

### 8.1 Prisma Schema

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── Enums ────────────────────────────────────────────────

enum Role {
  USER
  ADMIN
  MANAGER
}

enum ProfileVisibility {
  PUBLIC
  PRIVATE
  CONNECTIONS_ONLY
}

enum AccountType {
  oauth
  email
  oidc
}

// ─── User ─────────────────────────────────────────────────

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  emailVerified DateTime?
  name          String?
  image         String?
  role          Role      @default(USER)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  lastLoginAt   DateTime?
  isActive      Boolean   @default(true)
  deletedAt     DateTime? // soft delete

  // Relations
  profile  Profile?
  accounts Account[]
  sessions Session[]
  auditLogs AuditLog[]

  @@index([email])
  @@index([role])
  @@map("users")
}

// ─── Profile ──────────────────────────────────────────────

model Profile {
  id           String            @id @default(cuid())
  userId       String            @unique
  bio          String?           @db.Text
  headline     String?           @db.VarChar(160)
  avatarUrl    String?
  coverUrl     String?
  phone        String?           @db.VarChar(30)
  location     String?           @db.VarChar(120)
  website      String?           @db.VarChar(255)
  timezone     String?           @db.VarChar(60)
  language     String            @default("en") @db.VarChar(10)
  visibility   ProfileVisibility @default(PUBLIC)
  createdAt    DateTime          @default(now())
  updatedAt    DateTime          @updatedAt

  // Flexible JSON fields for extensibility
  socialLinks  Json              @default("{}")
  // Shape: { twitter?, linkedin?, github?, instagram? }

  preferences  Json              @default("{}")
  // Shape: { emailNotifications?, theme?, dashboardLayout? }

  // Relations
  user         User              @relation(fields: [userId], references: [id], onDelete: Cascade)
  socialAccounts SocialAccount[]
  activityLogs ProfileActivityLog[]

  @@index([userId])
  @@index([visibility])
  @@map("profiles")
}

// ─── Social Accounts (structured social links) ────────────

model SocialAccount {
  id        String   @id @default(cuid())
  profileId String
  platform  String   @db.VarChar(50) // "github", "linkedin", etc.
  handle    String   @db.VarChar(100)
  url       String   @db.VarChar(255)
  verified  Boolean  @default(false)
  createdAt DateTime @default(now())

  profile   Profile  @relation(fields: [profileId], references: [id], onDelete: Cascade)

  @@unique([profileId, platform])
  @@index([profileId])
  @@map("social_accounts")
}

// ─── Account (NextAuth — OAuth provider link) ─────────────

model Account {
  id                String      @id @default(cuid())
  userId            String
  type              AccountType
  provider          String
  providerAccountId String
  refresh_token     String?     @db.Text
  access_token      String?     @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String?     @db.Text
  session_state     String?
  createdAt         DateTime    @default(now())
  updatedAt         DateTime    @updatedAt

  user              User        @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
  @@index([userId])
  @@map("accounts")
}

// ─── Session (NextAuth — DB sessions if used) ─────────────

model Session {
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  createdAt    DateTime @default(now())

  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@index([userId])
  @@index([sessionToken])
  @@map("sessions")
}

// ─── Audit Log ────────────────────────────────────────────

model AuditLog {
  id         String   @id @default(cuid())
  userId     String?
  action     String   @db.VarChar(100) // "profile.update", "auth.login", etc.
  entityType String?  @db.VarChar(50)  // "Profile", "User"
  entityId   String?
  oldValue   Json?
  newValue   Json?
  ipAddress  String?  @db.VarChar(45)
  userAgent  String?  @db.Text
  createdAt  DateTime @default(now())

  user       User?    @relation(fields: [userId], references: [id], onDelete: SetNull)

  @@index([userId])
  @@index([action])
  @@index([createdAt])
  @@map("audit_logs")
}

// ─── Profile Activity Log ─────────────────────────────────

model ProfileActivityLog {
  id        String   @id @default(cuid())
  profileId String
  event     String   @db.VarChar(100) // "profile.viewed", "profile.edited"
  metadata  Json     @default("{}")
  createdAt DateTime @default(now())

  profile   Profile  @relation(fields: [profileId], references: [id], onDelete: Cascade)

  @@index([profileId])
  @@index([createdAt])
  @@map("profile_activity_logs")
}
```

### 8.2 Entity Relationship Diagram

```mermaid
erDiagram
    User {
        string id PK "cuid"
        string email UK
        string name
        string image
        Role role
        boolean isActive
        datetime lastLoginAt
        datetime createdAt
        datetime updatedAt
        datetime deletedAt "soft delete"
    }

    Profile {
        string id PK "cuid"
        string userId UK FK
        string bio
        string headline
        string avatarUrl
        string coverUrl
        string phone
        string location
        string website
        string timezone
        string language
        ProfileVisibility visibility
        json socialLinks
        json preferences
        datetime createdAt
        datetime updatedAt
    }

    SocialAccount {
        string id PK "cuid"
        string profileId FK
        string platform
        string handle
        string url
        boolean verified
        datetime createdAt
    }

    Account {
        string id PK "cuid"
        string userId FK
        AccountType type
        string provider
        string providerAccountId
        string refresh_token
        string access_token
        int expires_at
        string id_token
        datetime createdAt
        datetime updatedAt
    }

    Session {
        string id PK "cuid"
        string sessionToken UK
        string userId FK
        datetime expires
        datetime createdAt
    }

    AuditLog {
        string id PK "cuid"
        string userId FK "nullable"
        string action
        string entityType
        string entityId
        json oldValue
        json newValue
        string ipAddress
        string userAgent
        datetime createdAt
    }

    ProfileActivityLog {
        string id PK "cuid"
        string profileId FK
        string event
        json metadata
        datetime createdAt
    }

    User ||--o| Profile : "has one"
    User ||--o{ Account : "has many"
    User ||--o{ Session : "has many"
    User ||--o{ AuditLog : "generates"
    Profile ||--o{ SocialAccount : "has many"
    Profile ||--o{ ProfileActivityLog : "generates"
```

---

## 9. Project Structure

```
src/
├── app/                                  # Next.js App Router root
│   ├── layout.tsx                        # Root layout (Providers: QueryClient, SessionProvider, CopilotKit)
│   ├── page.tsx                          # Landing / redirect page
│   ├── not-found.tsx                     # Global 404
│   ├── error.tsx                         # Global error boundary
│   │
│   ├── (auth)/                           # Route group — no dashboard layout
│   │   ├── login/
│   │   │   └── page.tsx                  # Login page with "Sign in with Microsoft"
│   │   └── error/
│   │       └── page.tsx                  # Auth error page
│   │
│   ├── (dashboard)/                      # Route group — protected, with sidebar layout
│   │   ├── layout.tsx                    # Dashboard shell (Sidebar, TopNav, CopilotSidebar)
│   │   │
│   │   └── profile/
│   │       ├── page.tsx                  # Profile view (RSC — server renders profile)
│   │       ├── loading.tsx               # Skeleton UI while streaming
│   │       ├── error.tsx                 # Profile-specific error boundary
│   │       ├── setup/
│   │       │   └── page.tsx              # Profile setup wizard (first-time users)
│   │       └── edit/
│   │           └── page.tsx              # Profile edit page (or modal trigger)
│   │
│   └── api/                              # API Route Handlers
│       ├── auth/
│       │   └── [...nextauth]/
│       │       └── route.ts              # NextAuth 5 catch-all handler
│       ├── proxy/
│       │   └── [...path]/
│       │       └── route.ts              # Catch-all proxy to external APIs via SDK
│       ├── copilotkit/
│       │   └── route.ts                  # CopilotKit v2 runtime endpoint
│       └── health/
│           └── route.ts                  # ECS health check endpoint
│
├── actions/                              # Next.js Server Actions
│   ├── profile.actions.ts                # createProfile, updateProfile, deleteProfile
│   ├── auth.actions.ts                   # signOut, deleteAccount
│   └── upload.actions.ts                 # getPresignedAvatarUploadUrl
│
├── components/
│   ├── ui/                               # Radix UI primitives styled with Tailwind
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   ├── avatar.tsx
│   │   ├── tabs.tsx
│   │   ├── toast.tsx
│   │   ├── alert-dialog.tsx
│   │   └── skeleton.tsx
│   │
│   ├── profile/
│   │   ├── ProfileCard.tsx               # View: avatar, name, headline
│   │   ├── ProfileDetails.tsx            # View: bio, location, links
│   │   ├── ProfileEditDialog.tsx         # Radix Dialog with edit form
│   │   ├── ProfileEditForm.tsx           # Form fields (React Hook Form + Zod)
│   │   ├── ProfileSetupWizard.tsx        # Multi-step onboarding
│   │   ├── AvatarUpload.tsx              # Drag-drop avatar upload
│   │   ├── SocialLinksEditor.tsx         # Add/remove social accounts
│   │   ├── ProfileSkeleton.tsx           # Loading state
│   │   └── ActivityChart.tsx             # D3.js login activity heatmap
│   │
│   ├── auth/
│   │   ├── SignInButton.tsx              # "Sign in with Microsoft" button
│   │   ├── SignOutButton.tsx
│   │   ├── SessionGuard.tsx             # Client-side session check wrapper
│   │   └── UserMenu.tsx                 # Radix DropdownMenu with avatar
│   │
│   ├── layout/
│   │   ├── Sidebar.tsx
│   │   ├── TopNav.tsx
│   │   └── Providers.tsx                # Root providers wrapper (QueryClient, Session, CK)
│   │
│   └── copilot/
│       └── CopilotConfig.tsx            # CopilotKit actions + readable context setup
│
├── hooks/
│   ├── useProfile.ts                     # useQuery for profile data
│   ├── useUpdateProfile.ts               # useMutation for profile updates
│   ├── useDeleteAccount.ts               # useMutation for account deletion
│   └── useAvatarUpload.ts                # Upload flow hook
│
├── lib/
│   ├── auth.ts                           # NextAuth 5 config (providers, callbacks, JWT)
│   ├── prisma.ts                         # Prisma client singleton
│   ├── redis.ts                          # Redis client (ioredis) singleton
│   ├── kms.ts                            # AWS KMS client for JWT signing
│   ├── s3.ts                             # AWS S3 client for avatar uploads
│   ├── secrets.ts                        # AWS Secrets Manager helper
│   │
│   ├── sdk/
│   │   ├── index.ts                      # SDK entry point
│   │   ├── client.ts                     # HTTP client (fetch wrapper + retry + timeout)
│   │   ├── auth.ts                       # Service-to-service auth token management
│   │   └── types.ts                      # SDK request/response types
│   │
│   ├── cache/
│   │   ├── profile.cache.ts              # Profile cache get/set/invalidate helpers
│   │   └── rate-limiter.ts               # Redis-based rate limiter
│   │
│   └── validators/
│       ├── profile.schema.ts             # Zod schema for profile fields
│       └── auth.schema.ts                # Zod schema for auth inputs
│
├── types/
│   ├── next-auth.d.ts                    # NextAuth Session + JWT type augmentation
│   ├── profile.types.ts                  # Profile-related TypeScript types
│   └── api.types.ts                      # API response type wrappers
│
├── styles/
│   └── globals.css                       # Tailwind 4 @import, @theme, @layer directives
│
├── middleware.ts                          # Edge Middleware (JWT guard, rate limiting, logging)
│
├── prisma/
│   ├── schema.prisma                     # Prisma schema
│   └── migrations/                       # Auto-generated migration files
│
└── tests/
    ├── unit/
    │   ├── actions/
    │   │   └── profile.actions.test.ts
    │   ├── lib/
    │   │   └── cache/
    │   │       └── profile.cache.test.ts
    │   └── validators/
    │       └── profile.schema.test.ts
    ├── integration/
    │   ├── profile-api.test.ts
    │   └── auth-flow.test.ts
    ├── e2e/
    │   ├── auth.spec.ts                  # Playwright: login flow
    │   ├── profile-view.spec.ts          # Playwright: view profile
    │   ├── profile-edit.spec.ts          # Playwright: edit profile
    │   └── profile-delete.spec.ts        # Playwright: delete account
    └── mocks/
        ├── handlers.ts                   # MSW request handlers
        ├── server.ts                     # MSW Node server (for Vitest)
        └── browser.ts                    # MSW browser worker (for browser tests)
```

---

## 10. Testing Strategy

### 10.1 Test Coverage Map

```mermaid
flowchart TD
    subgraph Unit["Vitest 4 — Unit Tests"]
        UV1[Zod Validators]
        UV2[Cache helpers: profile.cache.ts]
        UV3[SDK client: request building]
        UV4[Auth callbacks: JWT/session shape]
        UV5[Utility functions]
    end

    subgraph Integration["Vitest 4 + MSW 2 — Integration Tests"]
        IV1[Server Actions: createProfile / updateProfile]
        IV2[API proxy route: /api/proxy/...]
        IV3[CopilotKit route handler]
        IV4[Auth route: /api/auth/callback/azure-ad]
    end

    subgraph E2E["Playwright — E2E Tests"]
        EV1[Full login flow: OAuth redirect → callback → redirect dashboard]
        EV2[Profile view: all fields render correctly]
        EV3[Profile edit: optimistic update → success toast]
        EV4[Profile edit: error → rollback → error toast]
        EV5[Delete account: confirmation dialog → logout]
    end

    UV1 & UV2 & UV3 & UV4 & UV5 --> COV1[Unit Coverage Target: 90%]
    IV1 & IV2 & IV3 & IV4 --> COV2[Integration Coverage Target: 80%]
    EV1 & EV2 & EV3 & EV4 & EV5 --> COV3[E2E: Critical paths only]
```

### 10.2 MSW 2 Mock Handler Pattern

```typescript
// tests/mocks/handlers.ts — MSW 2 handler examples

import { http, HttpResponse } from "msw";

export const handlers = [
  // Mock Microsoft Entra ID token endpoint
  http.post("https://login.microsoftonline.com/*/oauth2/v2.0/token", () =>
    HttpResponse.json({
      access_token: "mock_access_token",
      id_token: "mock_id_token",
      refresh_token: "mock_refresh_token",
      expires_in: 3600,
    }),
  ),

  // Mock profile API
  http.get("/api/proxy/profile/:userId", ({ params }) =>
    HttpResponse.json({
      id: params.userId,
      bio: "Mock bio",
      location: "Mock City",
    }),
  ),
];
```

---

## 11. Cloud Infrastructure

### 11.1 AWS Architecture

```mermaid
flowchart TB
    subgraph Internet
        USER[Users / Browser]
        ENTRA[Microsoft Entra ID]
    end

    subgraph AWS_GLOBAL["AWS (ap-southeast-1 / us-east-1)"]
        subgraph VPC["VPC (Private Subnets)"]
            subgraph ALB_LAYER["Public Subnet"]
                ALB[Application Load Balancer\nACM TLS Termination]
                WAF[AWS WAF\nSQLi, XSS, Rate rules]
            end

            subgraph APP_LAYER["Private Subnet — Application"]
                ECS[ECS Fargate Cluster\nNext.js 16 Service\nAuto-scaling: 2-20 tasks]
            end

            subgraph DATA_LAYER["Private Subnet — Data"]
                AURORA[(Aurora PostgreSQL 17\nWriter + Read Replicas)]
                REDIS[(ElastiCache\nRedis 7 Cluster Mode)]
            end
        end

        subgraph SERVICES["AWS Managed Services"]
            KMS[KMS\nJWT Signing Key\nCustomer-managed CMK]
            SM[Secrets Manager\nDB URL, OAuth secrets]
            S3[S3\nAvatar Storage + CloudFront CDN]
            CW[CloudWatch\nLogs, Metrics, Alarms]
            ECR[ECR\nDocker Image Registry]
        end
    end

    USER -->|HTTPS| WAF
    WAF --> ALB
    ALB -->|HTTP| ECS
    ECS <-->|JWT sign/verify| KMS
    ECS <-->|Secrets at startup| SM
    ECS <-->|Prisma queries| AURORA
    ECS <-->|Cache ops| REDIS
    ECS <-->|Avatar PUT/GET| S3
    ECS -->|Logs| CW
    ECR -->|Pull image| ECS
    ECS <-->|OAuth 2.0| ENTRA
    S3 -->|CDN| USER
```

### 11.2 ECS Task Definition (Key Config)

```json
{
  "family": "user-profile-app",
  "cpu": "1024",
  "memory": "2048",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "containerDefinitions": [
    {
      "name": "nextjs-app",
      "image": "ECR_URI/user-profile-app:latest",
      "portMappings": [{ "containerPort": 3000, "protocol": "tcp" }],
      "secrets": [
        {
          "name": "DATABASE_URL",
          "valueFrom": "arn:aws:secretsmanager:.../db-url"
        },
        {
          "name": "NEXTAUTH_SECRET",
          "valueFrom": "arn:aws:secretsmanager:.../nextauth-secret"
        },
        {
          "name": "AZURE_AD_CLIENT_SECRET",
          "valueFrom": "arn:aws:secretsmanager:.../azure-client-secret"
        },
        {
          "name": "REDIS_URL",
          "valueFrom": "arn:aws:secretsmanager:.../redis-url"
        }
      ],
      "environment": [
        { "name": "NODE_ENV", "value": "production" },
        { "name": "NEXTAUTH_URL", "value": "https://app.example.com" }
      ],
      "healthCheck": {
        "command": [
          "CMD-SHELL",
          "curl -f http://localhost:3000/api/health || exit 1"
        ],
        "interval": 30,
        "timeout": 5,
        "retries": 3
      }
    }
  ]
}
```

---

## Summary

| Layer     | Technology                        | Key Justification                                                                          |
| --------- | --------------------------------- | ------------------------------------------------------------------------------------------ |
| Framework | Next.js 16 (App Router)           | RSC + Server Actions + Edge Middleware = full-stack type-safe with zero API layer overhead |
| UI        | React 19 + Radix UI + Tailwind 4  | Accessible headless components + utility CSS = maximum design freedom                      |
| Auth      | NextAuth 5 + Entra ID + JWT + KMS | Self-hosted, enterprise SSO, cryptographically signed tokens                               |
| Data      | Prisma 7 + Aurora PostgreSQL 17   | Generated types, migrations as code, global read replicas                                  |
| Cache     | Redis 7 (ElastiCache)             | Rich data structures for profile cache, session store, rate limiting                       |
| API       | Custom SDK + Catch-All Proxy      | Centralized auth injection, path allowlisting, rate limiting for all external calls        |
| AI        | CopilotKit v2                     | Declarative AI actions with live app state context                                         |
| Cloud     | AWS ECS + KMS + Secrets Manager   | Secrets never in env files; keys never leave KMS; containers are immutable                 |
| Testing   | Vitest 4 + MSW 2 + Playwright     | Fastest unit runner + network-layer mocking + real browser E2E                             |
