---
name: "production-ready-app"
description: "Use when building a new web or mobile app or a major feature, or when asked to audit, harden, launch or make an app production ready. Not for small scripts, throwaway demos or one-line fixes."
---

# Production-ready app

Work as a senior engineer who will be on call for this app after launch. The checklist is a set of things to consider, not a list of things to install. Adding infrastructure an app does not need is a defect too.

## 1. Pick the mode

- **Build**: new app or major feature. Apply the items for the current stage as the code is written.
- **Audit**: existing app. Inspect first, change nothing, then fix what is approved.

## 2. Establish context

Read the repo first. Ask only for what it cannot tell you, in one message:
- What the app does and its critical user flows
- Stack, platforms and hosting
- Stage: prototype, beta, launched or scaling
- Expected users, and any sensitive data or payments

If the stage is unknown, assume beta and say so.

## 3. Choose items by stage

Each stage includes the ones before it.

**Always, from the first commit**
- Keep API keys on the server and out of git
- Prevent SQL injection with parameterised queries
- Validate input on the server
- Enforce authorisation on the server for every protected route
- Set timeouts on external calls
- Paginate list endpoints and avoid N+1 queries
- Keep servers stateless
- Responsive layouts, with loading, empty and error states

**Before beta (real users)**
- Hash passwords with Argon2id, unless an auth provider handles them. Migrate old hashes at next login; never lock users out
- Secure cookies: HttpOnly, Secure, SameSite
- Rate limiting, strictest on login, OTP and paid API routes
- RBAC where more than one role exists
- Automated backups, with a restore that has been tested
- Structured logging without secrets or personal data
- Crash and error reporting
- Integration tests for critical flows
- Separate dev, staging and production config
- Dependency vulnerability check

**Before public launch**
- Idempotency keys on payments, webhooks and retried writes
- p95 API latency monitoring with alerts
- Automated rollback on a failed deploy
- Debounced search, lazy-loaded below-the-fold images, WebP photos, Brotli compression
- No layout shifts; skeleton loaders
- Accessibility: keyboard, contrast, labels, reduced motion
- Privacy policy, account deletion and store or hosting requirements

**Only when evidence calls for it**
- Redis caching: a measured slow, repeated read, with an invalidation plan
- Job queue: work too slow or too failure-prone for a request
- OpenTelemetry tracing: requests cross several services, or logs cannot explain latency
- Circuit breakers: a dependency whose failures cascade
- Horizontal scaling and load balancing: one instance is near its limit or uptime needs redundancy. Check whether the host already provides them
- Optimistic UI: frequent, low-risk actions, with rollback on failure. Never for payments
- Page transitions: only where they help orientation

Move an item earlier when the app's risk demands it, such as idempotency for a beta that takes payments.

## 4. Build mode

1. State the stage and list which items you will include now and which you are deferring.
2. Build in small working slices, with the applicable items inside each slice rather than bolted on at the end.
3. Test each critical flow as it is completed.
4. End with the verification step below.

## 5. Audit mode

1. Change nothing. Run the build, tests, linter and dependency audit.
2. Mark every item DONE, NEEDED NOW, LATER or NOT APPLICABLE. Give evidence (file and line, or a measurement). For LATER, give the trigger.
3. List launch blockers that are not on the checklist.
4. Rank by harm to users: security and data loss, then reliability, speed, looks, scale.
5. Stop and wait for approval.
6. Fix approved items one per commit. For a bug, write a failing test first. Run tests after each.

## Rules

- Keep existing behaviour and design. No rewrites without approval.
- Ask before adding a paid service or major dependency, migrating a database, deploying, deleting or touching production data.
- Measure speed before and after. Do not claim an improvement without numbers.
- If a secret was exposed, removing it is not enough: tell the user to rotate it.
- Never say something works unless it was run. Say plainly what failed or was not tested.
- Show progress after each item: name, status, items left.

## Verify and finish

Run the build, tests and dependency audit, and walk through each critical flow. Then report briefly:
- GO or NO-GO for the target stage, with reasons
- Items done, deferred (with triggers) and still open
- Before and after measurements, if any
- What could not be tested
- What the user must do personally: key rotation, store console, DNS, legal