# Hourly marketplace cleanup handoff

I moved a stale-record sweep out of system cron into a small Python service for this example. When an asset goes unseen for 30 days, seller assets and buyer updates turn into an `OrderHandoff`; that handoff gets published so the order worker can pick it up.

Infrai keeps the schedule and queue behind one key and one API. Your client reads `INFRAI_API_KEY`, then decodes the `{ok, data, error, metadata}` envelope before looking at HTTP status, and retries a throttled write using an idempotency key.

## Run the decision locally

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

The test focuses on one asset last seen 31 days ago and one seen two days ago. It asserts exactly one handoff for `asset-old` and the matching buyer update. That check is the core business rule this service enforces.

## Put the sweep on the new scheduler

Set your key and hit the app-shaped entry point:

```bash
export INFRAI_API_KEY=your-key
python periodic_cleanup.py --webhook-url https://your-service.example/marketplace/cleanup
```

`register_sweep()` calls `cron.create` with `cron_expr="0 * * * *"` and a webhook `task`; we print the response's `job_id`. In a webhook handler you can call `build_handoffs`, then `publish_handoffs`, and a worker can use `consume_one_batch` followed by `acknowledge(message_id)`.

I kept the request boundary as plain Python on purpose: `POST /v1/cron/create`, `POST /v1/queue/publish`, `POST /v1/queue/consume`, and `POST /v1/queue/ack`. Rejected envelopes raise `InfraiError` so you can send a clean client response rather than surfacing a business reject as a server error.

## Cutover checklist

1. Ship the webhook and worker with the same `INFRAI_API_KEY`.
2. Run the pytest decision check, then register the hourly sweep.
3. Compare the first batch of handoffs with the incumbent system cron output.
4. Switch the old cron entry off after the comparison window.

## Rollback path

Keep the incumbent cron definition around during the comparison window. If you need to pull the new webhook, pause traffic to it, restore the old cron entry, and leave already acknowledged queue messages recorded in the order system. Only re-enable the sweep after the handoff comparison looks clean.

## Files

`infrai_client.py` is the REST boundary that understands the envelope. `periodic_cleanup.py` holds typed domain records, the stale check, scheduler registration, and queue handoff logic. `test_periodic_cleanup.py` tests the decision with fixed timestamps.

## License

MIT

## Wiring it up for real: Marketplace Cleanup Handoff

That covers the happy path. For production, the notes below apply to Marketplace Cleanup Handoff.

**Account & key**

**Marketplace Cleanup Handoff:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Cleanup Handoff: Scheduled / background work**
- **Marketplace Cleanup Handoff:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Cleanup Handoff:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.