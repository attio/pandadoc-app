# PandaDoc

Members create and track documents on deals, people and custom objects. Workflows react to
status changes and the app logs document activity in Attio. The
[PandaDoc API](https://developers.pandadoc.com)
at `https://api.pandadoc.com/public/v1` uses two OAuth connections.

## Connections and record matching

- Use the member's connection for documents and contacts. Template listing and webhook
  subscriptions use the workspace connection so they survive individual members disconnecting.
- Keep the embedded builder's metadata keys in sync with widget lookups for deals and custom
  objects. People are matched by recipient email at read time. Their documents have no person
  record ID to expose in the trigger outcome.

## Two kinds of subscription

- Each workflow activation owns a subscription and signing key. All statuses arrive as
  `document_state_changed`. Extend the existing trigger's status options and filter templates
  locally because subscriptions cannot target one template.
- The workspace connection owns a separate subscription for document state changes and
  `recipient_completed`. Disconnecting removes it. A timeout during registration must fail
  setup because activities depend on that subscription.
- Verify the `signature` query parameter with the corresponding key. Deduplicate by
  `X-PandaDoc-Webhook-Event-Id` because PandaDoc retries and users can replay deliveries for
  15 days. Mark an event processed only after building the outcome or writing the activity.
- Repair missing activity definitions on the first delivery and retry once. Return 500 on
  failed setup or writes so PandaDoc can redeliver.

## Activity links and timestamps

- Link the metadata record and recipients as people by email, including workspace members.
  On sends, link the sender first and only once, even if also a recipient. The sender alone
  is enough to log a send. Skip the activity only when there are no links.
- If Attio rejects a write for creating too many people, retry with existing recipients only.
  Still allow creation of the sender. Use plain email for `sent_by` so it can resolve a member.
- For recipient completions, match `action_by` to recipients by email. Its ID isn't the recipient
  ID. Keep the role and type when available because completion can mean approval or signing.
- Use `action_date` for recipient completion. Status activities use `date_modified`, which can
  reflect other edits. Preserve the vendor timestamps in workflow outcomes.
