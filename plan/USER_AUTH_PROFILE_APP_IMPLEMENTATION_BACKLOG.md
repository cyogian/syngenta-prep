# User Auth & Profile App Implementation Backlog

## 1. Epic 1 — Authentication & Authorization

### Story 1.1: Configure enterprise SSO with NextAuth 5 and Microsoft Entra ID
- Task 1.1.1: Implement NextAuth provider config and callback flow
  - Subtask: Map Entra ID claims to `User` fields
  - Subtask: Inject custom JWT claims for `role` and `profileId`
  - Subtask: Persist OAuth account records in `Account` model
- Task 1.1.2: Configure secure JWT signing via AWS KMS
  - Subtask: Build KMS signing/verifying helpers
  - Subtask: Add key rotation readiness and fallback validation
- Task 1.1.3: Add environment and secrets handling
  - Subtask: Wire `DATABASE_URL`, `NEXTAUTH_SECRET`, `AZURE_AD_CLIENT_SECRET`, `REDIS_URL`
  - Subtask: Document local `.env` and Secrets Manager equivalents

### Story 1.2: Protect routes with edge middleware and role-based access
- Task 1.2.1: Implement middleware route guard
  - Subtask: Build allowlist for public routes and protected route groups
  - Subtask: Verify JWT cookie and redirect unauthenticated users to `/login`
  - Subtask: Enforce role restrictions for admin/manager-only routes
- Task 1.2.2: Add middleware logging and request metadata
  - Subtask: Capture request path, userId, role, and auth result
  - Subtask: Integrate with CloudWatch-compatible structured logs

### Story 1.3: Implement session refresh and logout handling
- Task 1.3.1: Build JWT refresh flow for expired tokens
  - Subtask: Detect expired JWT and exchange refresh token with Entra ID
  - Subtask: Rotate cookie on refresh and update Redis session metadata
- Task 1.3.2: Implement sign-out and session invalidation
  - Subtask: Delete Redis session metadata and JWT blocklist entries
  - Subtask: Clear browser cookies and redirect to `/login`

### Story 1.4: Audit authentication events
- Task 1.4.1: Log sign-in/sign-out and token refresh events
  - Subtask: Persist to `AuditLog` with `action`, `entityType`, `ipAddress`, and `userAgent`
  - Subtask: Add user-facing failure messages for auth errors

## 2. Epic 2 — Profile Management

### Story 2.1: Implement Prisma data model and migrations
- Task 2.1.1: Create Prisma schema for `User`, `Profile`, `SocialAccount`, `Account`, `Session`, `AuditLog`, `ProfileActivityLog`
- Task 2.1.2: Run `prisma migrate dev` and verify schema in local Postgres
- Task 2.1.3: Generate Prisma client and validate type-safe model relations

### Story 2.2: Build first-login profile creation and onboarding
- Task 2.2.1: Create server action to initialize `Profile` after signup
  - Subtask: Detect missing `profileId` in `signIn` callback
  - Subtask: Create default profile record and link to `User`
  - Subtask: Invalidate Redis profile cache
- Task 2.2.2: Add `/dashboard/profile/setup` onboarding flow
  - Subtask: Implement guided profile creation UX
  - Subtask: Validate with Zod and provide inline error feedback

### Story 2.3: Build profile view with server-rendered data and caching
- Task 2.3.1: Implement RSC-based `/dashboard/profile` page
  - Subtask: Fetch profile via Prisma and server cache helpers
  - Subtask: Return profile JSON to client components with hydration
- Task 2.3.2: Add Redis cache helper for `profile:{userId}`
  - Subtask: Read from cache on view page
  - Subtask: Write cache on miss with 5-minute TTL
  - Subtask: Capture cache hit/miss metrics if available

### Story 2.4: Implement profile editing with optimistic UI
- Task 2.4.1: Build edit UI and form components
  - Subtask: Create `ProfileEditDialog`, `ProfileEditForm`, and `AvatarUpload`
  - Subtask: Use Radix Dialog, React Hook Form, and Zod validation
- Task 2.4.2: Implement `useUpdateProfile` mutation
  - Subtask: Apply optimistic updates via `useOptimistic` and TanStack Query
  - Subtask: Call `updateProfile` server action with form payload
  - Subtask: Rollback on failure and show Radix toast messages
- Task 2.4.3: Add S3 avatar upload workflow
  - Subtask: Generate presigned PUT URL server-side
  - Subtask: Upload image client-side and save `avatarUrl`
  - Subtask: Invalidate Redis cache after update

### Story 2.5: Implement profile/account deletion flow
- Task 2.5.1: Add delete confirmation UI and alert dialog
  - Subtask: Require explicit confirm text `DELETE`
  - Subtask: Disable delete button until confirmation matches
- Task 2.5.2: Implement delete action and cleanup
  - Subtask: Delete S3 avatar assets for the user
  - Subtask: Remove profile cache and session metadata from Redis
  - Subtask: Cascade delete user-related DB data and sign out

### Story 2.6: Capture profile activity and audit logs
- Task 2.6.1: Log profile views and edits to `ProfileActivityLog`
- Task 2.6.2: Record profile edits in `AuditLog` with old/new JSON values

## 3. Epic 3 — Caching, Rate Limiting & Infrastructure

### Story 3.1: Implement Redis caching and helpers
- Task 3.1.1: Build Redis client singleton and config
- Task 3.1.2: Add profile cache get/set/invalidate helpers
- Task 3.1.3: Add distributed lock helper for concurrent profile edits

### Story 3.2: Implement cache invalidation across ECS instances
- Task 3.2.1: Publish `profile.updated` events after successful profile update
- Task 3.2.2: Subscribe on startup and invalidate local cache entries
- Task 3.2.3: Add retry/backoff for Redis Pub/Sub disconnects

### Story 3.3: Add rate limiting for proxy and auth endpoints
- Task 3.3.1: Implement Redis-based rate limiter helper
- Task 3.3.2: Apply limiter to `/api/proxy/*` and auth-critical routes
- Task 3.3.3: Return `429 Too Many Requests` with explanatory payload

### Story 3.4: Configure AWS infrastructure for production
- Task 3.4.1: Define ECS service and task spec with secrets injection
- Task 3.4.2: Configure KMS CMK, Secrets Manager secrets, and ElastiCache Redis
- Task 3.4.3: Setup S3 bucket and CloudFront distribution for avatars
- Task 3.4.4: Add ALB health checks and WAF protections

### Story 3.5: Add observability and health checks
- Task 3.5.1: Implement `/api/health` endpoint
- Task 3.5.2: Emit structured logs for auth, cache, and proxy events
- Task 3.5.3: Add CloudWatch metrics/alarms for error rates and latency

## 4. Epic 4 — API Layer & Copilot Integration

### Story 4.1: Build catch-all proxy route for external APIs
- Task 4.1.1: Implement `/api/proxy/[...path]/route.ts`
  - Subtask: Validate JWT and allowlisted paths
  - Subtask: Strip client headers and inject service auth headers
  - Subtask: Forward requests and return sanitized responses
- Task 4.1.2: Add path allowlisting and explicit deny rules

### Story 4.2: Build custom SDK client and auth helpers
- Task 4.2.1: Implement SDK request wrapper with retries and timeouts
- Task 4.2.2: Add service token / API key injection from Secrets Manager
- Task 4.2.3: Add shared response/JSON sanitation utilities

### Story 4.3: Integrate CopilotKit v2 runtime and AI actions
- Task 4.3.1: Build `/api/copilotkit/route.ts` runtime endpoint
- Task 4.3.2: Configure CopilotKit tool actions for profile updates
- Task 4.3.3: Create Copilot readable context with current profile state
- Task 4.3.4: Add telemetry for AI action usage and failures

### Story 4.4: Secure proxy requests for external services
- Task 4.4.1: Add request ID header injection and tracing support
- Task 4.4.2: Lock down proxy to authenticated users only
- Task 4.4.3: Log proxy request outcomes and rate-limit events

## 5. Epic 5 — Frontend UI / UX

### Story 5.1: Build core app shell and provider layer
- Task 5.1.1: Implement root layout with `SessionProvider`, `QueryClientProvider`, and Copilot provider
- Task 5.1.2: Build protected dashboard layout with sidebar, top nav, and copilot sidebar
- Task 5.1.3: Add global error boundary and loading fallback UI

### Story 5.2: Build authentication UI
- Task 5.2.1: Create login page with Microsoft sign-in button
- Task 5.2.2: Add sign-out button and user menu
- Task 5.2.3: Add session guard for client-side fallback and loading states

### Story 5.3: Build profile display and editor components
- Task 5.3.1: Create `ProfileCard`, `ProfileDetails`, and `ProfileSkeleton`
- Task 5.3.2: Create `ProfileEditDialog`, `ProfileEditForm`, and `SocialLinksEditor`
- Task 5.3.3: Build `ActivityChart` with D3 for profile analytics
- Task 5.3.4: Add accessible toasts, alerts, and skeleton loading UIs

### Story 5.4: Add AI-assisted UX with CopilotKit
- Task 5.4.1: Build Copilot sidebar and prompt UI
- Task 5.4.2: Connect AI actions to profile update flows
- Task 5.4.3: Show live AI feedback and update confirmations

### Story 5.5: Polish accessibility and responsive behavior
- Task 5.5.1: Validate keyboard navigation on dialogs and menus
- Task 5.5.2: Ensure responsive layout for mobile and tablet
- Task 5.5.3: Add screen-reader labels and status announcements

## 6. Epic 6 — Testing, Validation & Delivery

### Story 6.1: Build unit test coverage for core logic
- Task 6.1.1: Add Vitest tests for Zod schemas, auth helpers, and cache helpers
- Task 6.1.2: Add tests for Prisma data helpers and server-side validations
- Task 6.1.3: Add mocks for AWS clients and Redis

### Story 6.2: Build integration tests for server actions and API routes
- Task 6.2.1: Add MSW handlers for auth endpoints and profile APIs
- Task 6.2.2: Test server actions for create/update/delete profile flows
- Task 6.2.3: Test proxy route behavior and rate limiting responses

### Story 6.3: Build E2E coverage for core user journeys
- Task 6.3.1: Add Playwright auth sign-in and redirect flow tests
- Task 6.3.2: Add profile view and edit flow tests with optimistic updates
- Task 6.3.3: Add account deletion test and post-delete redirect

### Story 6.4: Define release readiness and quality gates
- Task 6.4.1: Set coverage targets: 90% unit, 80% integration
- Task 6.4.2: Add CI pipeline checks for linting, tests, and type safety
- Task 6.4.3: Document deployment checklist for AWS ECS and secret rotation