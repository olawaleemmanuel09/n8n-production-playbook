# Webhook verification and duplicate-safe processing

A reference design for n8n integrations that receive payment, order or CRM events. It is deliberately provider-neutral: adapt the verification method, delivery contract and retry rules to the provider's current documentation. No client data or credentials are included.

## Failure mode

A provider delivers an event, the receiver writes an order, and the HTTP response is lost. The provider delivers the same event again. Without durable deduplication, a second order or notification may be created. A successful webhook response alone does not prove that the business action happened.

## 1. Verify before accepting

- Verify the signature on the exact bytes and headers required by the provider, before trusting the parsed body. Compare signatures using an appropriate constant-time verification function. Never assume a universal HMAC algorithm.
- Use the provider's documented timestamp or replay checks where available; allow for the documented retry window.
- Validate the event type, account or tenant, identifiers and expected fields. For payment events, confirm the authoritative transaction status, currency and minor-unit amount against the expected payment before fulfilment.
- Keep secrets outside workflow exports and execution logs. Do not log complete headers or payloads containing customer data.

If the n8n webhook configuration cannot reliably provide the required raw bytes, put verification in an ingress service and authenticate the internal request to n8n. Do not simply trust a public forwarding header.

## 2. Persist a stable event key

Use a database with a uniqueness constraint. A process-local cache or a check-then-insert sequence is insufficient under concurrent retries.

Example PostgreSQL table (illustrative; review retention and access controls):

```sql
CREATE TABLE webhook_inbox (
  source text NOT NULL,
  account_id text NOT NULL,
  event_id text NOT NULL,
  status text NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'processing', 'processed', 'review')),
  received_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (source, account_id, event_id)
);
```

Insert the verified event key using bound parameters and `ON CONFLICT DO NOTHING`. Store the minimum payload or durable reference needed to resume processing in the same transaction. Acknowledge a valid delivery only after durable acceptance, as permitted by the provider. An existing key should not trigger a second fulfilment.

## 3. Separate acceptance from fulfilment

1. Webhook workflow verifies the event and commits it to the inbox.
2. A scheduled or queued worker claims pending records atomically. Use a bounded lease so a crashed worker can be recovered, with safeguards against overlapping claims.
3. Apply the business action. For local database writes, put the unique business key, state transition and audit record in one transaction. For API calls, use the external service's documented idempotency key where supported.
4. Mark the inbox record processed after verifying the authoritative result. Record failure reasons without storing sensitive contents.

A duplicate event ID is not necessarily the same thing as a duplicate business action: different event IDs can describe a single transaction. Protect both layers. For example, a fulfilment record may also require one unique payment reference per merchant account.

## 4. Recover ambiguous outcomes

Consider an external API call that succeeds but times out before returning its response. Do not blindly retry an irreversible action. Check the external record using its request or transaction reference first. If no safe lookup or idempotency contract exists, route the event to manual review.

Retry temporary errors with bounded backoff and jitter; quarantine permanent validation failures and exhausted retries. Alert on aged pending records, expired processing leases and ambiguous outcomes. Reconcile the source system against business records periodically.

## Verification checklist

Run these in a non-production environment using synthetic events:

| Scenario | Expected result |
| --- | --- |
| Invalid signature | No inbox or business write |
| Same event delivered repeatedly or concurrently | One accepted key; no duplicate fulfilment |
| Different events for the same payment | At most one fulfilment for that payment |
| Worker crashes after acceptance | Pending work remains recoverable |
| API succeeds but response is lost | Reconcile before any retry |
| Amount or currency mismatch | No fulfilment; review |
| Database unavailable during receipt | Do not acknowledge durable acceptance |
| Retry ceiling reached | Record and alert a review case |

This is a design and test checklist, not a certification of an existing deployment. Run the tests against your chosen provider and database implementation before release.

## Related reading

- [Business automation: where to start](https://laoni.ng/insights/what-to-automate-first)
- [Reliable AI-assisted workflows](https://laoni.ng/insights/reliable-ai-agents-for-business)

Maintained by Olawale Emmanuel Olaonipekun (Laoni).
