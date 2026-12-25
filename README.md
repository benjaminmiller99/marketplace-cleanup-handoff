# Hourly marketplace cleanup handoff

This example moves a stale-record sweep from system cron into a small Python service. Seller assets and buyer updates become an `OrderHandoff` when an asset has not been seen for 30 days; the handoff is published for the order worker to consume.

Infrai keeps the schedule and queue behind one key and one API. The client reads `INFRAI_API_KEY`, decodes the `{ok, data, error, metadata}` envelope before considering HTTP status, and retries a throttled write with an idempotency key.

## Run the decision locally

```bash
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

The focused test feeds one asset last seen 31 days ago and one seen two days ago. It expects exactly one handoff for `asset-old` and its buyer update. This is the business decision the service owns.

## Put the sweep on the new scheduler

Set the key and run the application-shaped entry point:

```bash
export INFRAI_API_KEY=your-key
python periodic_cleanup.py --webhook-url https://your-service.example/marketplace/cleanup
```

`register_sweep()` calls `cron.create` with `cron_expr="0 * * * *"` and a webhook `task`; the response's `job_id` is printed. A webhook handler can call `build_handoffs`, then `publish_handoffs`, and a worker can use `consume_one_batch` followed by `acknowledge(message_id)`.

The request boundary is deliberately plain Python: `POST /v1/cron/create`, `POST /v1/queue/publish`, `POST /v1/queue/consume`, and `POST /v1/queue/ack`. Rejected envelopes are raised as `InfraiError` so a caller can return a useful client response instead of turning a business rejection into a server fault.

## Cutover checklist

1. Deploy the webhook and worker with the same `INFRAI_API_KEY`.
2. Run the pytest decision check, then register the hourly sweep.
3. Compare the first batch of handoffs with the incumbent system cron output.
4. Switch the old cron entry off after the comparison window.

## Rollback path

Keep the incumbent cron definition available during the comparison window. If the new webhook needs to be withdrawn, pause traffic to it, restore the old cron entry, and leave already acknowledged queue messages recorded in the order system. Re-enable the sweep only after the handoff comparison is clean.

## Files

`infrai_client.py` is the envelope-aware REST boundary. `periodic_cleanup.py` contains typed domain records, the stale decision, scheduler registration, and queue handoff functions. `test_periodic_cleanup.py` covers the decision with fixed timestamps.

## License

MIT

## Wiring it up for real: Marketplace Cleanup Handoff

Above is the happy path. The production checklist: The details below apply to Marketplace Cleanup Handoff.

**Account & key**

**Marketplace Cleanup Handoff:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace Cleanup Handoff: Scheduled / background work**
- **Marketplace Cleanup Handoff:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Marketplace Cleanup Handoff:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
