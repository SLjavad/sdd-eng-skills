# Resilience patterns

Read when code calls something outside its process — a database, another service, a provider's API, a
message broker — or accepts load it must survive; when the system must outlive the loss of an
instance, a job runner or its database; and when a review finds one of these patterns. You know the
patterns; this file holds the decisions and the traps. A slow or failing dependency is one of the
failure properties a design must decide (`references/principles/design.md` "Concurrency and
idempotency"). The resilience library, if any, is a stack decision. Caching is its own topic
(`references/patterns/caching.md`).

## Contents
- Decide per dependency
- Timeout
- Retry
- Circuit breaker
- Bulkhead
- Fallback and degradation
- Rate limiting and load shedding
- Composing them
- Messaging
- Surviving the loss of your own parts
- Testing and observing
- Patterns left out

## Decide per dependency

Resilience is decided per outside dependency, not sprinkled on every call. The technical spec holds one
row per dependency; each column is a decision, and "none" is a valid, stated answer:

| Dependency | Timeout | Retry | Idempotent? | Breaker | Bulkhead | When it fails, the user sees |
|---|---|---|---|---|---|---|
| payment provider | `<from its measured latency>` | only with its idempotency key | only with the key | yes | own pool | "payment pending", reconciled later |
| product search | `<from its measured latency>` | `<attempts>`, with jitter | yes | yes | own pool | cached results, marked as possibly stale |

- **The last column is the decision that matters.** A failure the design never answered becomes a
  stack trace, a hung request or a silent wrong answer.
- **A resilience pattern is a decorator around the port's adapter** (`references/patterns/code.md`),
  configured in the composition root. Use cases do not loop, sleep or count failures.

## Timeout

- **Every call that leaves the process has a timeout** — connect and request both; a client's default
  is usually infinite or minutes long.
- **Choose it from the dependency's measured latency** — the percentile matching the false-timeout
  rate you accept, plus padding. A guessed round number is a bug waiting for load.
- **Propagate the deadline**: a call made while serving a request gets the time that request has left,
  minus a margin. Work whose deadline has passed is skipped.
- **Cancel what the caller abandoned** — its outstanding downstream calls too.

## Retry

Retries spend the dependency's capacity to raise one call's chance: they help with brief, transient
faults and make overload worse.

- **Retry only what can succeed next time** — timeouts, connection failures, explicit "try again"
  responses (429, 503, a deadlock victim). Never a validation error, an authorization failure, a not
  found or a business rule.
- **Retry only what is safe to repeat** — a read, a naturally idempotent write, or a write carrying an
  idempotency key the receiver honours (`design.md` "Concurrency and idempotency"). A timed-out
  payment may have succeeded; retrying it blindly charges twice.
- **Retry at one layer**, the one closest to the failing dependency; attempts multiply across layers.
- **A deadlock victim or a refused concurrency check is retried as the whole use case** — read,
  decide and save again — by the pipeline around the handler, a small bounded number of times. A use
  case that has already caused an outside side effect returns the conflict to its caller instead.
- **Back off exponentially, with jitter, up to a cap**, and stop after a small number of attempts,
  recorded per dependency. Honour `Retry-After` as a minimum wait.
- **Bound retries across all calls**, not only per call — a retry budget or a circuit breaker, so a
  dependency that is down is not hit by a multiple of normal load.
- **All attempts together fit inside the caller's deadline.**
- **Misuse**: retrying everything on every exception; retrying non-idempotent writes; a retry loop
  inside a use case; retries in the client and the gateway and the service, all at once.

## Circuit breaker

- **Earns its place** on a remote dependency whose outage would otherwise exhaust the caller's
  resources, called often enough for failure rates to mean something. Thresholds come from the
  dependency's normal error rate, not a guess.
- **One breaker per independent failure domain** — per dependency, and per shard, region or tenant
  when those fail independently. One breaker for a sharded store blocks the healthy shards too.
- **The retry stops when the breaker is open**; an open breaker is not a transient fault.
- **An open breaker is an answer the caller must handle** — the fallback, or a clear "temporarily
  unavailable". Each state change is logged and is a metric someone is alerted on.
- **Not for**: in-process calls; queue consumers, where redelivery and a dead-letter queue already
  isolate the failure; a dependency the platform or service mesh already guards.

## Bulkhead

- **Earns its place** where several dependencies or tenants share one pool and one of them can be slow
  while the others are not: a bounded pool per dependency or class of consumer, with a bounded queue
  and a stated answer when both are full — reject at once, never wait unbounded.
- **Use the platform's limits first** — connection-pool sizes, container limits, a gateway's
  per-client quota — before writing one.
- **Misuse**: pools sized by guess, so the bulkhead throttles healthy traffic; an unbounded queue,
  which only moves the pile-up.

## Fallback and degradation

- **A fallback fits where a lesser answer is still correct enough for the business**, and the user is
  told it is degraded.
- **Never a silent fallback for money, security or correctness.** Skipping a fraud check, treating an
  unknown balance as zero, or approving because the authorization service timed out turns an outage
  into a loss.
- **Where the step is essential, prefer accept-and-reconcile to a fake answer**: record the operation
  as pending in durable storage, tell the user so, and let a background process verify and complete or
  compensate it once the dependency is back — with a switch to refuse instead when risk rises.
- **A fallback hides the failure** from the breaker, the metrics and the caller. Count and log each
  one, so a dependency that has been down for a day is visible.
- **Degradation is designed in advance** — what triggers it, what is switched off, which layer does it
  — and tested on purpose, because it runs rarely.

## Rate limiting and load shedding

- **Protect yourself**: an inbound limit per client, key or tenant, rejected cheaply and early — 429
  with `Retry-After` on HTTP — and documented in the contract.
- **Shed load before you fall over**, on a saturation signal — queue length, concurrency, latency —
  and shed background and low-priority work before interactive requests.
- **Respect the limits of what you call**: a provider's quota is a design constraint — throttle
  outbound calls, queue the excess, and treat its 429 as back off.
- **Use the gateway's or platform's limiter** where one exists; a hand-written distributed limit needs
  shared state and its own failure answer.

## Composing them

Most calls need two or three of these, not all. When several wrap one call, the order, from the
caller inward, is:

```
fallback → total timeout → retry → circuit breaker → bulkhead → per-attempt timeout → call
```

The per-attempt timeout is innermost, so the retry sees a hung attempt; the breaker sits inside the
retry, so its open state stops it; the total timeout bounds all attempts within the caller's deadline.
The stack is composed once, in the composition root, and its order is stated where it is configured.

## Messaging

A message consumer's resilience is the broker's redelivery, not a retry loop around the handler:
bounded redelivery with backoff, a dead-letter queue for what still fails, and an idempotent consumer
because delivery is at least once (`references/architecture/event-driven.md`). A poison message is
moved aside and alerted on, never retried forever while the queue behind it waits.

## Surviving the loss of your own parts

The sections above are about what you call; this one is about what you run — an instance, a worker, the
scheduler, the database. Any of them can stop at any moment, in the middle of anything, and the code
must be written for it. How many copies run, and where, is decided with the deployment.

- **Start from two numbers the business decides**: how long the system may be down (RTO), and how much
  recent data it may lose (RPO) — per capability, where they differ. "One instance, restored from last
  night's backup" is a valid, stated answer; a copy those numbers do not ask for is over-engineering.
- **Find the single points of failure.** Follow each critical journey and ask of every part it passes,
  shared ones included — the cache, the broker, the identity provider: if this stops now, what stops
  with it? Remove it, or accept it with its reason and its recovery time.

**An instance dies**
- **Nothing that matters lives only in one instance**: sessions, uploads, timers, queued work and
  progress are kept where another instance can reach them. Memory and local disk hold only what can
  be rebuilt.
- **Accepted work is stored before it is confirmed**, and a long job saves its progress, so another
  instance can take over from there.
- **Shut down in order**: stop taking work, finish or hand back what is running within the platform's
  time limit, then close. Correctness never rests on it — a crash gives no warning, so stopping at any
  line must leave a state the next start can recover.

**Only one instance may run it** — a scheduler, a nightly job, a poller
- **Claim each run in the database**: a unique key of the job and its scheduled time, so one instance
  gets it and the others skip. The claim expires, so a holder that died does not block the run.
- **A lease or a lock does not by itself stop two from running.** A paused holder can wake after its
  lease expired and carry on. Make the work idempotent, or have every write carry a number that grows
  with each new holder and is refused when it is older than the last one seen.
- **Decide per job which is worse, a missed run or a repeated one.** A missed run can be noticed and
  started; a repeated payment or email may be impossible to undo.
- **Record each run's start and end**, so the next holder finishes a half-done one and a missed one
  raises an alert.

**The database fails over**
- **Open connections break and running transactions roll back.** Repeat the whole use case ("Retry"),
  through an address that follows the new primary. A pool that keeps dead connections, or a cached
  address, goes on failing after the database is back; reconnecting all at once can take it down
  again, so add jitter.
- **A commit whose answer was lost is unknown, not failed.** Look it up, or resend with its idempotency
  key.
- **With asynchronous replication, the last confirmed writes can be lost.** Name the data that cannot
  bear it and commit it synchronously. For the rest, reconcile with what already left the system — the
  payment taken for an order that no longer exists.
- **Databases that fail separately can disagree afterwards.** The service that lost writes forgets an
  order the others already acted on, or the effect of a message it acknowledged and will not get
  again. After such a failover:
  - replay to it the messages sent since the lost point; what it still has, it ignores as repeats
    (`references/architecture/event-driven.md` "Consuming: the idempotent consumer");
  - compare its records with the other services', and restore what they acted on or compensate it;
  - both need the messages, so the broker or the outbox keeps them longer than the accepted loss.

## Testing and observing

- **Inject the failure for real.** Integration tests run the dependency in a container behind a
  fault-injecting proxy or a stub server that delays, drops and errors
  (`references/quality/testing.md`), and prove: the timeout fires, the retry stops at its limit and
  only for retryable errors, the breaker opens and recovers, the bulkhead rejects, the fallback's
  answer is the decided one.
- **Test the duplicate**: the retried write, the redelivered message, applied twice, leave one effect.
- **Stop your own parts on purpose**: kill an instance in the middle of a request and of a job, run two
  schedulers at once and pause the one that holds the lease, restart the database under load. Nothing
  confirmed is lost, and nothing happens twice.
- **A failover to a real replica and a restore from backup are drills** — the dedicated plan in
  `references/quality/testing.md` — measured against the two recovery numbers. A backup nobody has
  restored is an assumption.
- **Every retry, breaker state change, rejection and fallback is logged and counted**, tagged with the
  dependency — otherwise resilience turns a visible outage into an invisible degradation.

## Patterns left out

- **Hedging** — only for idempotent reads with a measured tail-latency problem; it adds load by
  design.
- **Cache-aside and stale-while-revalidate** — `references/patterns/caching.md`.
- **Health endpoints, liveness and readiness** — operations, recorded with the deployment; a liveness
  check that fails under load can restart a struggling service into a worse state.
- **Compensation and sagas** — `references/architecture/event-driven.md`.
