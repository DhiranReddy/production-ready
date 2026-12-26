---
name: "production-ready"
description: "Audit and harden an app before launch: speed, security, reliability, scale, testing, AI safety. Use for \"make it production ready\", \"ready to launch?\", \"site is slow\", or \"I vibe-coded an app\"."
---

# Production ready

Turn a working prototype into something safe to put in front of users. The aim is to close the gaps that matter for this app at its current size, not to tick every box. Adding Redis, queues and load balancers to an app with 50 users creates new ways to fail and fixes nothing.

## Workflow

1. **Read the app.** Identify the stack, hosting, database, auth, payments, any AI model calls, and what is already done. Ask about expected users only if the code and the conversation do not settle it.
2. **Pick the scope.** A request about one area ("my site is slow", "is auth safe?") gets that section only. "Production ready" gets everything, in the tier order below.
3. **Audit before editing.** For each item, record: done, missing, not applicable, or unverified, with a file or a measurement as evidence. Do not mark something done because a package is installed.
   - **Prefer running over reading.** Where possible, start a throwaway copy with a local database and stubbed email, AI and payments, then attack it. Configured protection is often not switched on, and only a request proves it. Never run these tests against the live app or real data.
   - **Check you have the right version.** Compare the running copy, the repo and the live site before trusting any of them.
4. **Fix by tier.** Finish tier 1 before starting tier 2. Keep changes small and separate so each can be reverted.
5. **Prove it.** Run the build and tests. Re-measure anything claimed as faster.
6. **Report** in the format at the end.

If the user asked only for a review, change nothing. Ask before anything that costs money, changes live infrastructure or data, rotates a key in use, or rewrites git history.

## Tier 1: blocks launch

### Security

- **Auth on every endpoint.** List all routes and check each on the server. Also check ownership: can user A read user B's record by changing an ID? This is the most common serious hole in generated apps, and hiding a button in the UI does not close it.
- **Roles.** If there are admins, enforce roles on the server, with least access by default.
- **Secrets.** None in the repo, the git history or the client bundle. Search for them. A leaked key must be rotated; deleting the line is not enough. Report the location, never the value.
- **Passwords.** Prefer the framework's or a managed auth provider. If the app hashes them itself, use Argon2id through a maintained library with current OWASP parameters.
- **Injection.** Parameterised queries everywhere, server-side input validation, and escaped output.
- **Cookies.** Session cookies use `HttpOnly`, `Secure` and `SameSite`. Add CSRF protection where cookies authenticate state-changing requests.
- **Rate limits.** Start with login, signup, password reset, change password, anything that sends an email, and anything that costs money per call. Return 429. Send more requests than the limit and confirm the 429: a default limit often does nothing until its middleware is added. Limit email and AI routes per user as well as per IP.
- **Uploads.** Limit size and count on the server and at the proxy, and reject oversized files before reading them into memory. Check the real file type, not only the name. Resize and compress images, strip location data, store files outside the app server, and never serve them as runnable pages.
- **Dependencies.** Run the ecosystem's audit command. Fix reachable high-severity issues; do not force major upgrades blindly.

### Data and money

- **Backups**, automatic, and **a restore that has been tried**. An untested backup is a guess.
- **Idempotency keys** on payments and on webhook handlers, so a retry never charges twice. Ordinary forms need care too: disable the button while sending, and back it with a unique rule in the database, because a disabled button does not stop a retry or a second tab.
- **Spend caps and billing alerts** on hosting, database and model APIs.

### Basics that users hit first

- Signup, email verification and password reset work end to end, tested with a real inbox.
- Real 404, 500, loading and empty states.
- Failed requests say what went wrong, keep what the user typed, and offer Try again. Retry automatically only when repeating is safe. Test it by going offline halfway through a form.
- Domain and SSL work. SPF, DKIM and DMARC are set if the app sends email.
- Error tracking is on, and there is a known way to roll back a bad deploy.

### If the app calls an AI model

- **Prompt injection.** Treat retrieved pages, files and user text as data. Limit what tools the model can call, and require confirmation for actions that cannot be undone.
- **Model API down or slow.** Timeout, limited retries with backoff, then a fallback model or an honest error.
- **Token limits.** Handle long inputs deliberately, by trimming, summarising or refusing. Cap output and per-user usage. Count usage in its own record: a cap that counts saved results can be reset by deleting them.
- **Evals.** A small set of real cases with expected results, run whenever a prompt or model changes.

## Tier 2: first weeks

### Testing and delivery

- CI runs lint, type check, tests and build on each push. Look at the latest runs, not only the config file: jobs may be failing or not starting at all. Check whether deploys wait for CI.
- A few integration tests on the paths that matter (signup, the core action, payment), a smoke test after deploy, and a regression test for each bug fixed. These beat chasing a coverage number.
- **Simultaneous users.** Two different tests. First, two people changing the same thing at the same moment: last seat, shared balance, same record. Check the stored result, not only the responses. Second, a short load test on staging at a few times the expected peak, watching errors, p95 and database connections. Never load test the live site or someone else's API.
- A staging environment, and rollback that has been tried once. Automatic rollback needs a health signal that can be trusted. Database migrations need their own plan, since rolling back code does not roll back data.
- Test on a real phone and with slow-network throttling.
- A README covering setup, environment variables, deploy and rollback.

### Visibility

- Structured logs with a request ID, and no passwords, tokens or personal data in them. Validation errors are the usual leak: submit a bad password and search the logs for it.
- Uptime check and alerts that reach a person. Alert on what users feel, not on every metric.
- Watch p95 latency as well as the average, because averages hide the slow users.
- Timeouts on every outbound call.
- Product analytics limited to the questions someone will act on.

## Speed

Measure first with PageSpeed Insights or Lighthouse on the production build, mobile profile. A dev server is always slow and tells you nothing. Targets: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less. Fix the largest item the report names, then measure again.

**Images, usually the biggest win**
- Compress, serve WebP or AVIF, and send the size actually displayed (`srcset` and `sizes`, or the framework's image component).
- Set width and height so the layout does not jump.
- Lazy-load images below the fold only. The hero image needs the opposite: load it eagerly with `fetchpriority="high"`, and preload it if the browser discovers it late. Lazy-loading the hero makes the page slower.

**Code**
- Production build, minified. Remove unused packages. Split code by route, and load heavy widgets on demand.
- Defer third-party scripts, and question whether each is needed.

**Fonts**
- One or two families, few weights, self-hosted, subset, `font-display: swap`.

**Delivery**
- Brotli, or Gzip as fallback. Check first: most hosts already do it.
- Long cache lifetimes for hashed files, short for HTML. Never put private responses in a shared cache.
- CDN for static files.

**Motion and video**
- No autoplaying video unless it is essential; use a poster image. Remove animation that causes layout work.

**Backend**
- Fix N+1 queries and add missing indexes before adding a cache. A cache over a bad query hides the problem.
- Paginate lists, and cap the page size on the server.
- Debounce search, and cancel stale requests.

**How fast it feels**
- Skeletons that match the final layout.
- Optimistic updates for low-risk actions such as likes, with a visible undo on failure. Never for payments.

## Tier 3: only with evidence

Recommend these when a measurement or a firm requirement calls for them, and name the trigger. Otherwise list them as "not yet".

| Item | Add it when |
|---|---|
| Redis cache | A query is already optimised, still slow, and read far more than written. Decide how entries expire first |
| Job queue | A request does work over a few seconds, such as video, PDF, bulk email or long model calls |
| Stateless servers | A second instance is planned. Move sessions and uploads out of local memory and disk |
| Load balancer and horizontal scaling | One properly sized instance is near its limit, or downtime is not acceptable. Many hosts include this |
| Circuit breaker | A flaky dependency drags the app down even with timeouts |
| Distributed tracing (OpenTelemetry) | Requests cross several services and logs no longer explain the delay |

## Related work

Visual finish belongs to a design polish pass. Privacy policy, consent and claims belong to a legal check. Mention them if they are clearly missing, and use those skills if available.

## Report

- **Verdict:** ready, ready with risks, or not ready, plus the main reason in one sentence
- **Must fix before launch:** item, evidence, fix
- **Fixed now:** what changed, with before and after numbers where measured
- **Needs you:** accounts, DNS, billing caps, key rotation, anything outside the code
- **Not yet:** tier 3 items skipped, and the trigger for each
- **Not verified:** what could not be tested, and why

Never call an app secure or bug-free. Say what was checked.