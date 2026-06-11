# The Error Triage Standard (ETS)

> A logged error is a symptom, not a verdict. Triage is deciding which symptoms are real - before someone burns a day proving they aren't.

**How to use this:** The framework is universal - the buckets, the traps, the status-code reference, the rules. The dictionary at the end is a set of _questions_, not answers. Your answers are specific to your stack; fill them in once and stop re-deriving them.

## The Problem: The Noise Tax

Most error reports answer "what errors exist?" - never "which ones matter?" A raw list looks alarming, gets escalated, and someone senior spends hours proving most of it is nothing. The cost isn't the errors; it's the unverified list. Every line nobody graded becomes a tax paid by the next person with enough context to grade it. Pay it once, write it down.

## Rule Zero: Real Before Bucket

Before classifying anything, prove it's real. Two checks, in order.

**Count it.** How many, against what baseline? A scary name at 600 events against 100M logs is noise in a costume. A number is the cheapest protection you have - pull it first.

**Watch it.** Open the session. Check duration, idle time, page state. Half of "errors" are idle sessions, navigations-away, or environment. A 404 inside a 36-minute session with 20 minutes idle isn't a broken route - it's nobody home. You can't see that from the log line.

**Why:** A label is a hypothesis, not a finding. Most day-eaters die here, before you've spent real thought on them.

## The Three Buckets

Once it's real, every error sorts into exactly one.

### 1. Noise - not ours, or expected

**Rule:** If the cause is the user's environment or an expected outcome, it's noise. Document it, filter it, move on.
**Why:** These aren't bugs to fix - they're conditions to recognize. Re-investigating them _is_ the Noise Tax.

### 2. First-Party - our code broke for a real user

**Rule:** If our own code threw and a user felt it, it's first-party. It owns a ticket, gets a volume watch, and gets source maps so you can find the line.
**Why:** This is the only bucket that's actually yours to fix. Keep it small and honest - don't let infra or noise leak in and inflate it.

### 3. Infra / Dependency - a shared layer failed

**Rule:** If it failed at the gateway, the host, the platform, or a third-party service, chase the symptom to the root cause and hand it to the owner. Never stop at the symptom.
**Why:** These errors lie about where they live. The fix is almost never in the error you're looking at.

## The Four Traps

The things that make a smart person reach a wrong, confident conclusion.

1. **Prevalence ≠ cause.** "Browser X is 43% of errors" usually means X is 43% of your _traffic_, not that X is broken. Most-represented is a denominator fact.
2. **Wording ≠ distinct bug.** `null is not an object` (Safari), `Cannot read properties of null` (Chrome), and `x is null` (Firefox) are the _same_ bug. Group by what broke, not how it was phrased.
3. **Symptom ≠ root cause.** A 502 means the gateway got no good answer - it never says _why_. Ask what's behind it before you write the ticket.
4. **Generated report ≠ analysis.** An AI/auto-generated doc lists symptoms and stops where the work starts - it can't pull session context or know your incident history. Treat any unverified report as hypotheses, not findings. The verification is the job.

## Reading HTTP Status Codes

The fastest first read on any request error: the class tells you _whose problem it is_.

| Code          | Means                      | Whose problem      | Triage question                                                                                                        |
| ------------- | -------------------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **2xx**       | Success                    | Nobody (transport) | An "error" logged with a 2xx is app-level - the request was fine, your code wasn't happy. Look at the payload/handler. |
| **3xx**       | Redirect (301/302/307/308) | Usually nobody     | Is it expected? A 302 in error logs is often auth/session expiry or a normal redirect - rarely a bug.                  |
| **400**       | Bad Request                | Client             | Malformed request. Often a client bug or bad input - but can be _your_ client shipping a broken request.               |
| **401**       | Unauthorized               | Client (auth)      | Not authenticated - missing/invalid credentials. Spikes can mean an expired-token bug.                                 |
| **403**       | Forbidden                  | Client (authz)     | Authenticated but not allowed. Real spikes can mean a permissions/config regression.                                   |
| **404**       | Not Found                  | Client/route       | Don't trust the label - watch the session. Could be a dead link, a broken route, or just idle noise.                   |
| **408 / 429** | Timeout / Rate-limited     | Mixed              | 429 = you're throttled (yours or a dependency's limit). 408 = request took too long.                                   |
| **5xx**       | Server error               | Server / infra     | The server failed. Now split by exact code ↓                                                                           |
| **500**       | Internal Server Error      | Your app           | Your code threw on the server. First-party - find the stack.                                                           |
| **502**       | Bad Gateway                | Infra              | Proxy reached the origin and got a bad/no response. Symptom - chase the upstream.                                      |
| **503**       | Service Unavailable        | Infra              | Server down, overloaded, or in maintenance. Often capacity or a dependency outage.                                     |
| **504**       | Gateway Timeout            | Infra              | Upstream too slow to answer. Look at timeouts, slow dependencies, exhausted pools.                                     |

**The 5xx-cascade pattern worth knowing:** a flood of 502/503/504 across _multiple_ surfaces at once almost always means a shared dependency failed, not a product bug. A classic root cause: a **liveness probe coupled to a downstream dependency** - when the dependency blips, every pod's health check fails at once, the platform restarts them all, and you get a crashloop with no healthy upstream. The lever is decoupling the liveness probe from the dependency, not chasing the 5xx.

## The Client-Error Families

For runtime/browser errors, the _answer_ is stack-specific - so this lists the **question that decides the bucket**. Answer it once for your app and record it.

| Family                                         | What it is                                                              | The question that sets the bucket                                                                                                                                                      |
| ---------------------------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Null/undefined property access** (TypeError) | Code read a property off something that wasn't there                    | Did the value fail to load (race/network), or was the node removed (conditional render, extension, DOM mutation)? First-party unless it's an extension. Needs source maps to localize. |
| **Failed fetch / resource load**               | A network request didn't complete (e.g. Safari's generic "Load failed") | Transient (user navigated away, mobile blip) → noise. Systemic (endpoint down, CORS, blocked) → real. Check volume and whether it self-heals.                                          |
| **CSP violation**                              | A resource blocked by Content-Security-Policy                           | **Do we enforce a CSP?** If no → it's the user's environment (ad blocker, extension, proxy), external, not us. If yes → our policy is blocking something we shipped - ours to fix.     |
| **Error-boundary catch**                       | The framework caught a throw and rendered a fallback                    | Did it break the whole page (root boundary) or degrade locally? Root = real user impact, watch it.                                                                                     |
| **Payment / transaction failure**              | A submit/charge failed                                                  | Expected decline (bad card, insufficient funds) → noise. Systemic (processor down, integration broke) → real. Confirm with the backend before calling it "systemic."                   |

**The CSP rule, stated plainly** (since it trips everyone): a violation only points at _you_ if _you_ defined the policy. If your CSP isn't enforced, every violation is external by definition - you're seeing the user's blockers, not your bugs. **But** those same blockers also kill analytics/attribution, so filtering CSP from errors is right - just track the measurement gap separately, don't pretend it doesn't exist.

## The Filters - getting from raw to signal

Tool-agnostic (Datadog, Grafana, Sentry, etc.). The point is to _remove what you've already graded as noise_ so only ungraded signal is left.

- **Scope to first-party.** Filter to your own service(s); drop third-party and unrelated sources.
- **Drop graded noise.** Exclude error types you've already classified (e.g. CSP when your policy is off, expected payment declines).
- **Cluster, don't scroll.** Group by message pattern so 600 of one thing is one row, not 600 scares.
- **Gate by volume.** Threshold the view so single-session blips don't surface as incidents.
- **Separate incident windows.** Tag/exclude known outage windows so infra storms don't masquerade as product regressions.
- **Keep data-quality separate.** Attribution/measurement gaps (e.g. blocked analytics) belong on their own panel - they're not errors to suppress.

## The Golden Rule: Count → Confirm → Classify

1. **Count** - volume against baseline. Statistically real?
2. **Confirm** - open the session. Behaviorally real, or idle/navigation/environment?
3. **Classify** - Noise, First-Party, or Infra. For Infra, chase the symptom to the owner.

If it can't pass steps 1 and 2, it never earns a ticket.

## Why This Beats a Raw Dump

A raw dump optimizes for looking thorough. This optimizes for being _done_ - once. Every line you grade is a line nobody re-investigates next quarter. Triage stops being "read 200 sessions" and becomes "filter the dashboard, check what's left against the dictionary, escalate the two that are real." The list shrinks every time you use it. That's the foundation: you never solve the same noise twice.
