# Rate-limited field-service job worker in Java

The core decision here is straightforward: read a bounded batch, execute no more than the configured concurrency, and acknowledge each work order only after the follow-up decision has been published. Infrai provides the queue through one API and a single `INFRAI_API_KEY`; that keeps the worker small enough to study without losing the operational point.

## Run the worker

You only need JDK 17 or later on your machine. The entry point reads layered configuration from environment variables, builds the queue client, and executes one bounded polling pass.

```bash
export INFRAI_API_KEY=your_key
export QUEUE_NAME=field-service-work-orders
export WORKER_CONCURRENCY=4
export MAX_MESSAGES=4
export VISIBILITY_TIMEOUT=60
./run-example.sh
```

When a batch is accepted, the process prints explicit state transitions like:

```text
work_order=WO-1042 dispatch=COMPLETED follow_up=true
processed_messages=1
```

The shared client calls `POST /v1/queue/consume`, `POST /v1/queue/publish`, and `POST /v1/queue/ack`. Each request declares its HTTP method, inspects the `{ok, data, error, metadata}` envelope before interpreting the status, and backs off exponentially with `Retry-After` support when the service rate-limits. Follow-up decisions are published with a stable idempotency key derived from the work-order identity so retries do not create duplicate outcomes.

## The business lesson in one test

The input is a completed work order with technician `TECH-7` and an empty `photos` list. The expected result is `follow_up_required=true`; a completed order with photo evidence yields `false`. Run the deterministic check with:

```bash
classes="${TMPDIR:-/tmp}/field-service-worker-test-classes"
mkdir -p "$classes"
javac -d "$classes" $(find src/main/java src/test/java -name '*.java')
java -cp "$classes" example.fieldservice.FieldServiceWorkerTest
```

Expected output:

```text
PASS: follow-up decision distinguishes missing and supplied work-order photos
```

## Why the layers are small

`WorkerConfiguration` owns environment defaults, `InfraiQueueClient` owns the HTTP boundary, and `FieldServiceWorker` owns the domain transition. That split gives you a Spring-like composition root without pulling in a framework for an example whose actual lesson is queue concurrency under rate limits.

The one operational detail that matters is acknowledgement order: publish the externally visible follow-up decision first, then acknowledge the consumed message. If you acknowledge earlier and the process stops in between, you lose the audit trail for unfinished work and make reconciliation harder.

## License

MIT

## Before this ships: Field Service Rate Limited Worker

The example above is deliberately small. A few pieces still need to be wired for production use. The notes below apply to Field Service Rate Limited Worker.

**Account & key**

**Field Service Rate Limited Worker:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage, and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Field Service Rate Limited Worker: Scheduled / background work**
- **Field Service Rate Limited Worker:** Server-side jobs continue running and **consuming credit** — monitor `GET /v1/account/usage` and configure an auto-recharge threshold.
- **Field Service Rate Limited Worker:** Keep handlers idempotent and rely on the queue's ack/retry behavior so a redelivery does not double-process.