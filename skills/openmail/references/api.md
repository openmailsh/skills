# OpenMail CLI & API Reference

Base URL: `https://api.openmail.sh`  
Authentication: `Authorization: Bearer <OPENMAIL_API_KEY>`  
All responses are JSON.

---

## CLI commands

### Send email

```bash
openmail send \
  --to "recipient@example.com" \
  --subject "Subject" \
  --body "Plain text body."

# Reply in thread (subject ignored)
openmail send \
  --to "recipient@example.com" \
  --thread-id "thr_..." \
  --body "Reply body."

# With HTML and attachments
openmail send \
  --to "recipient@example.com" \
  --subject "Report" \
  --body "See attached." \
  --body-html "<p>See attached.</p>" \
  --attach ./report.pdf \
  --attach ./data.csv
```

Flags:
- `--to` (required) — repeat once per direct recipient, e.g. `--to alex@example.com --to sam@example.com`.
- `--subject` (required unless `--thread-id` is set) — email subject
- `--body` (required) — plain text body
- `--body-html` — optional HTML body
- `--thread-id` — reply in an existing thread
- `--attach` — file path to attach (repeatable)
- `--inbox-id` — override default inbox

Response:

```json
{
  "id": "msg_...",
  "threadId": "thr_...",
  "inboxId": "inb_...",
  "direction": "outbound",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

### Email drafts

```bash
openmail drafts create --inbox-id "<inbox-id>" --to alex@example.com --to sam@example.com --subject "Proposal" --body-html "<p>Please review.</p>" --attach "./proposal.pdf" --json
openmail drafts create --inbox-id "<inbox-id>" --thread-id "<thread-id>" --to "person@example.com" --body-html "<p>Thanks for the update.</p>" --json
openmail drafts list --pod-id "<pod-id>" --inbox-id "<inbox-id>" --query Proposal --limit 20 --offset 0 --json
openmail drafts get --draft-id "<id>" --json
openmail drafts edit --draft-id "<id>" --updated-at "<current updatedAt>" --to alex@example.com --to robin@example.com --json
openmail drafts delete --draft-id "<id>" --updated-at "<reviewed updatedAt>" --json
openmail drafts send --draft-id "<id>" --updated-at "<reviewed updatedAt>" --json
```

The inbox is required at creation. All content fields are optional. Use repeatable `--cc`, `--bcc`, and `--attach` flags. Draft bodies are HTML only (`--body-html`); the API generates the plain-text version. For a local inline image, put `cid:inline-<lowercase-UUID>@openmail` in the HTML and pass `--inline-image 'inline-<lowercase-UUID>@openmail=./photo.png'` with the same ID. Use `--thread-id` for a reply in the sending inbox, or `--source-thread-id` alone for a draft that will start a new conversation. The latter takes its recipients, subject, and content from the draft you supply. Both appear in their source thread.

On edit, the addresses supplied with `--to` replace the entire To list. Use `--clear-to` to clear it.

Listing defaults to all accessible inboxes. Combine `--inbox-id`, `--pod-id`, `--source-thread-id`, and `--query`. Get the draft by ID and review its owning inbox, recipients, full content, attachments and any thread association before sending. An optional `--inbox-id` on send must match the owner.

### Threads

```bash
# List unread threads (preferred for checking new mail)
openmail threads list --is-read false

# List all threads
openmail threads list

# List with pagination
openmail threads list --limit 20 --offset 0

# Newest 50 messages by default, oldest first within the page
openmail threads get --thread-id "thr_..." --json

# With CLI 0.17.0 or later, pass data[0].id as --before when hasMore is true
openmail threads get --thread-id "thr_..." --limit 20 --before "msg_..." --json

# Mark thread as read
openmail threads read --thread-id "thr_..."

# Mark thread as unread
openmail threads unread --thread-id "thr_..."
```

Thread object:

```json
{
  "id": "thr_...",
  "inboxId": "inb_...",
  "subject": "Re: Hello",
  "lastMessageAt": "2024-01-01T00:00:00.000Z",
  "isRead": false,
  "messageCount": 3
}
```

### Messages

```bash
# List inbound messages
openmail messages list --direction inbound --limit 20

# List outbound messages
openmail messages list --direction outbound

# With pagination
openmail messages list --direction inbound --limit 50 --offset 100

# Search one inbox for every query word (CLI 0.15.0+)
openmail messages search --query "invoice acme" --direction inbound --json
```

Message object:

```json
{
  "id": "msg_...",
  "threadId": "thr_...",
  "inboxId": "inb_...",
  "fromAddr": "Alice <alice@example.com>",
  "toAddr": "agent@openmail.sh",
  "toRecipients": ["agent@openmail.sh", "sam@example.com"],
  "subject": "Hello",
  "bodyText": "Plain text content",
  "bodyHtml": "<p>HTML content</p>",
  "direction": "inbound",
  "attachments": [
    {
      "id": "32dc7810-8e9a-4b24-b7cc-066956434994",
      "filename": "report.pdf",
      "url": "https://api.openmail.sh/v1/attachments/msg_.../32dc7810-8e9a-4b24-b7cc-066956434994",
      "sizeBytes": 12345
    }
  ],
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

Use `toRecipients` for the visible To addresses in header order. It can be empty when no To address was visible. `toAddr` holds the inbox address on inbound mail and the primary recipient on outbound mail.

### Attachments

With OpenMail CLI 0.9.2 or later, read the message's `id` and the selected attachment's `id` from `threads get --json` or `messages list --json`. Pass both IDs to the attachment command. Choose a separate output path for each file you save.

```bash
openmail attachments text --message-id "$message_id" --attachment-id "$attachment_id"
openmail attachments get --message-id "$message_id" --attachment-id "$attachment_id" --out ./report-copy.pdf
```

### Inboxes

```bash
# List all inboxes
openmail inbox list

# Create an inbox
openmail inbox create --mailbox-name "support" --display-name "Support"

# Get inbox details
openmail inbox get --inbox-id "inb_..."

# Delete an inbox
openmail inbox delete --inbox-id "inb_..."
```

Inbox object:

```json
{
  "id": "inb_...",
  "address": "support@example.openmail.sh",
  "displayName": "Support",
  "createdAt": "2024-01-01T00:00:00.000Z"
}
```

### Inbox keys and mail apps

```bash
openmail inbox keys list --inbox-id "inb_..."
openmail inbox keys create --inbox-id "inb_..." --name "research-3" --json
openmail inbox keys revoke --inbox-id "inb_..." --key-id "<key_id>"

# Mail app (IMAP / SMTP) access, CLI 0.16.0+
openmail inbox mail-client --inbox-id "inb_..." --json
openmail inbox keys create --inbox-id "inb_..." --name "Apple Mail" --mail-access --json
openmail inbox keys update --inbox-id "inb_..." --key-id "<key_id>" --mail-access true
openmail inbox keys update --inbox-id "inb_..." --key-id "<key_id>" --mail-access false
```

`create` returns the token once. With `--mail-access`, a mail app signs in with the inbox's full address as the username and that token as the password. `--mail-access false` signs mail apps out and the key keeps working for the API. Revoke returns `409 api_key_in_use` while access is on, so turn it off first.

Settings (`mail-client`):

```json
{
  "inboxId": "inb_...",
  "username": "support@example.openmail.sh",
  "imap": { "host": "imap.openmail.sh", "port": 993 },
  "smtp": { "host": "smtp.openmail.sh", "port": 465 }
}
```

Both servers use SSL/TLS. Every key object includes `mailAccess`; it is always `false` for pod and account-wide keys.

---

## REST API

All endpoints require `Authorization: Bearer <OPENMAIL_API_KEY>`.

### POST /v1/inboxes/{id}/send

Send an email. `Idempotency-Key` header (UUID) is optional; pass one to make retries safe.

```http
POST /v1/inboxes/{id}/send
Authorization: Bearer om_...
Content-Type: application/json
Idempotency-Key: <uuid>

{
  "to": ["alex@example.com", "sam@example.com"],
  "cc": ["colleague@example.com"],
  "bcc": ["crm@hubspot.example"],
  "subject": "Hello",
  "body": "Plain text body.",
  "bodyHtml": "<p>HTML body.</p>",
  "threadId": "thr_...",
  "attachments": [
    {
      "filename": "file.pdf",
      "contentType": "application/pdf",
      "data": "<base64>"
    }
  ]
}
```

For multiple direct recipients, pass an ordered array in JSON `to`. For multipart sends, repeat the `to` field once per recipient. Every To recipient sees the full To list. Explicit `unsubscribe: true` requires exactly one recipient across To, Cc and Bcc.

`cc` and `bcc` are optional arrays. `bcc` recipients get the message but are hidden from the To and Cc recipients; use it for CRM logging addresses. Every `to`, `cc`, `bcc`, and `replyTo` address is checked against the inbox's outbound sender rules — one denied address rejects the whole send with `403 recipient_not_permitted`.

### Saved drafts

| Method and path | Request and behavior |
| --- | --- |
| `POST /v1/drafts` | Requires `inboxId`. Accepts `to`, `cc`, `bcc`, `subject`, `bodyHtml`, `threadId`, and `sourceThreadId`. Plain `body` is rejected; the API generates the text version. Returns the saved draft. |
| `GET /v1/drafts` | Returns `{data, total}` for accessible inboxes. Combine `inboxId`, `podId`, `sourceThreadId` and text search `q` (subject, recipient or body). Pagination accepts `limit` (1–100, default 50) and `offset` (default 0). |
| `GET /v1/drafts/{draftId}` | Returns the owning inbox, saved content, thread associations, `updatedAt`, and attachment metadata including filename, MIME type, byte size, and a download URL when available. Inline images also carry `contentId`. |
| `PATCH /v1/drafts/{draftId}` | Requires the exact current `updatedAt`. Only supplied fields change: `to` (replaces the whole list, `null` or `[]` clears), `cc`/`bcc` (replace; `[]` clears), `subject`, `bodyHtml` (`""` clears). Optional `inboxId` must match the owner. Cannot move a draft or change its thread. Returns the new version. |
| `DELETE /v1/drafts/{draftId}` | JSON body with the exact reviewed `updatedAt` and optional `inboxId`. Permanently removes the draft and its attachments without sending. Missing or already deleted drafts return `404`. |
| `POST /v1/drafts/{draftId}/send` | Requires the exact reviewed `updatedAt`. Optional `inboxId` must match the owner. Sends the saved content and returns the sent message and thread IDs. |

For a draft with multiple To recipients, pass an ordered array of up to 100 addresses in `to`. Read the complete saved list from `toRecipients`.

Create accepts JSON for text or HTML and multipart form data for uploads. Repeat the `attachments` field for files or `inlineImages` for PNG, JPEG, GIF or WebP images. Give each inline image the multipart filename `inline-<lowercase-UUID>@openmail` and reference that ID with `cid:` in the HTML. Attachments and images share a 25 MiB limit. Supported embedded or public remote images in HTML are imported when saving the draft.

A reply uses `threadId` and inherits its subject from that thread. A forward can use `sourceThreadId` alone to appear in the source thread and send into a new one. A referenced thread must belong to the sending inbox. When both IDs are present, they must match.

Editing, deleting and sending return `409 draft_changed` for a stale `updatedAt`, and are blocked while a send is pending or accepted. Never reuse a newer version automatically.

To schedule the reviewed draft, add `--send-at <iso-8601>` to `drafts send`. Include the timezone and choose a time 30 seconds to 30 days ahead. On acceptance the draft leaves Drafts. Report the scheduled time and keep the returned `id` to reschedule or cancel it. The REST field is `sendAt`.

Sending requires a recipient, subject and body. A successful send removes the draft. On `409 draft_changed`, get the current version and review it again. On `409 draft_sending`, check the inbox and draft before considering another send. On `502 send_failed`, the draft is retained and its version may advance. Review it again before retrying. A different sending inbox returns `400 draft_inbox_locked`.

### GET /v1/inboxes/{id}/threads

```
GET /v1/inboxes/{id}/threads?isRead=false&limit=20&offset=0
```

### PATCH /v1/threads/{id}

```http
PATCH /v1/threads/{id}
Content-Type: application/json

{ "isRead": true }
```

### GET /v1/threads/{id}/messages

You get the newest 50 messages by default. Set `limit` to 1–100. The API streams a single JSON object with full bodies, oldest first within `data`. `total` counts all visible messages in the thread. When `hasMore` is true, pass `data[0].id` as `before` on the same thread to read the previous page. Stop when `hasMore` is false. Use a smaller `limit` if your client buffers large replies.

### GET /v1/inboxes/{id}/messages

```
GET /v1/inboxes/{id}/messages?direction=inbound&limit=20&offset=0
```

### Inbox folders

`GET /v1/inboxes/{id}/folders` returns `data` with each folder’s numeric `id`, full `name`, and `role`. Custom folders have a null role and appear even when empty.

`GET /v1/inboxes/{id}/folders/{folderId}/messages` returns `data` and `total`. Pass the ID from the same inbox. Results are newest first. Each item has an `id` and a `kind` of `message` or `draft`. Use `limit` (default 50, maximum 100) and `offset` (default 0) to page through them.

### GET /v1/attachments/{messageId}/{attachmentId}

Download the bytes from the attachment's `url` using a bearer key that can read the message. Append `/text` to extract text from the same file. A legacy filename in the route selects the first file with that name.

### Inbox keys and mail client settings

| Method and path | Request and behavior |
| --- | --- |
| `GET /v1/inboxes/{id}/mail-client` | Returns `{inboxId, username, imap: {host, port}, smtp: {host, port}}`. Any key that can reach the inbox, including its own inbox key. |
| `GET /v1/inboxes/{id}/api-keys` | Lists the inbox's keys. Each includes `mailAccess`. |
| `POST /v1/inboxes/{id}/api-keys` | Accepts `name` and `mailAccess: true` for a key that mail apps can sign in with. Returns the token once. |
| `PATCH /v1/inboxes/{id}/api-keys/{keyId}` | `{ "mailAccess": true }` or `false`. Off signs mail apps out and the key keeps working for the API. |
| `DELETE /v1/inboxes/{id}/api-keys/{keyId}` | Revokes the key. Returns `409 api_key_in_use` while `mailAccess` is on. |

Listing, creating, updating and revoking need an account-wide key or a pod key for the inbox's pod.

---

For folder writes, use `POST /v1/inboxes/{id}/folders` with `name`, or `PATCH` or `DELETE /v1/inboxes/{id}/folders/{folderId}` to rename or delete the custom folder and its descendants. Move one message with `PUT /v1/inboxes/{id}/messages/{messageId}/folder` and a numeric `folderId`. Restore it from Trash with `POST /v1/inboxes/{id}/messages/{messageId}/restore` using a pod or account key.

Pass `sendAt` when sending a message or reply to schedule delivery. Use `GET /v1/inboxes/{id}/scheduled-sends` to list queued sends. The optional `status` filter accepts comma-separated values. Use the scheduled-send ID with `PATCH /v1/inboxes/{id}/scheduled-sends/{sendId}` and a new `sendAt`, or `DELETE` on that path to cancel.

## Rate limits

| Resource | Limit |
|---|---|
| Inbox creation | 100 per day |
| Sends per inbox per minute | Starts at 10. Pro and Enterprise inboxes can reach 30 as age and sending volume increase. |
| Recipients per inbox per day | Starts at 200. Pro and Enterprise inboxes can reach 2,000. Each To, Cc and Bcc recipient counts, including on replies. |
| API requests | 1,000 per minute |

Enterprise overrides and sender reputation can change these limits. See [rate limits](https://docs.openmail.sh/concepts/rate-limits).

---

## Idempotency

The send endpoint accepts an optional `Idempotency-Key` header. Without it the API generates one and sends once. If your code retries on timeouts, pass a unique UUID per send attempt: retrying with the same key within 24 hours returns the original response without resending.

The CLI generates idempotency keys automatically. For direct API calls, generate a UUID:

```bash
python3 -c "import uuid; print(uuid.uuid4())"
```
