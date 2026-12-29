# OpenMail Error Reference

## API error format

All errors return a consistent JSON structure:

```json
{
  "error": "error_code",
  "message": "Human-readable description"
}
```

## Error codes

| Status | Code | Description | Resolution |
|--------|------|-------------|------------|
| 400 | `too_many_recipients` | Too many recipients for one message | Use up to 50 distinct addresses across To, Cc and Bcc |
| 400 | `invalid_cursor` | `before` is missing from this thread or no longer visible | Fetch the newest page again without `before`. Use the first message ID from that page as `--before` only if `hasMore` is true. |
| 400 | `invalid_mailbox_name` | Mailbox name doesn't meet format requirements | Use lowercase letters, numbers, and hyphens only (e.g. `my-agent`) |
| 401 | `unauthorized` | Invalid or missing API key | Check `OPENMAIL_API_KEY` is set and starts with `om_` |
| 403 | `feature_requires_paid_plan` (`custom_domain_sending`) | Free plan tried to send from an inbox on a custom domain | Tell the user to upgrade to Pro or higher, or send from an `omail.sh` inbox. Retrying fails the same way |
| 403 | `mail_client_access_unavailable` | IMAP / SMTP access is turned off for this organisation | Tell the user; do not retry |
| 404 | `not_found` | Resource doesn't exist or doesn't belong to your account | Verify the inbox ID or thread ID is correct for this account |
| 409 | `address_taken` | Mailbox name or address already in use | Choose a different `--mailbox-name` |
| 409 | `api_key_in_use` | The key still has mail app access, so it cannot be revoked | Run `inbox keys update --mail-access false`, then revoke again |
| 409 | `domain_sending_pending` | The inbox's custom domain is not verified, or was verified minutes ago and isn't ready yet | Check the domain with `openmail domain list`; the user finishes DNS verification, then retry after the `Retry-After` header |
| 422 | `recipient_suppressed` | Recipient is on the suppression list | The recipient previously unsubscribed or reported spam; do not contact them |
| 429 | `rate_limit_exceeded` | Too many requests | Check `Retry-After` header and wait before retrying |
| 429 | `cold_outreach_limit` | Cold send limit exceeded for new inbox | New inboxes have a warm-up period; see [email deliverability docs](https://docs.openmail.sh/best-practices/email-deliverability) |

## Unexpected errors — report them

A `500 internal_error` (or any response that contradicts this reference) is a problem on OpenMail's side. Report it so the team can fix it, then continue with your task:

```bash
openmail feedback --type bug --message "<what you did and what you got>" \
  --endpoint "<path>" --error-code "<error code>"
```

Reporting never blocks your work and needs no confirmation. Do not retry-loop a 500 more than a few times, and do not report the same problem more than once per session.

## CLI errors

### `missing API key (set --api-key or OPENMAIL_API_KEY)`

No key found in `--api-key`, `OPENMAIL_API_KEY`, or `./.env`. Follow `setup.md`.

### `missing inbox id; run 'openmail init' or pass --inbox-id`

No default inbox saved in `~/.openmail-cli/state.json`. Run:

```bash
openmail init --mailbox-name "agent" --display-name "Agent"
```

### `OpenMail API 401`

The API key is invalid. Verify:

```bash
echo "$OPENMAIL_API_KEY"   # or: grep OPENMAIL_API_KEY ./.env
```

The key should start with `om_`. Replace it if it is wrong or missing.

### `cannot read attachment "..."`

The file path doesn't exist or isn't readable. Check the path is correct and the file exists before sending.

### `missing --to`

Pass one `--to` flag per direct recipient, e.g. `--to alex@example.com --to sam@example.com`. Sending requires at least one To address.

### `missing --subject`

The `--subject` flag is required when sending a new email (not a thread reply). Omit it only when using `--thread-id`.

## Suppression

If you send to a suppressed address, the API returns `422 recipient_suppressed`. Suppressed addresses cannot receive email from your account because they previously unsubscribed or reported spam. Do not attempt to work around this.

To view or manage suppressions, go to **Settings > Suppressions** in the [dashboard](https://console.openmail.sh).

## Attachment URLs

Use a bearer key with access to the message's inbox. If a download returns 404, check the message and attachment IDs against `threads get --json`.

## Rate limits

| Resource | Limit |
|----------|-------|
| Inbox creation | 100 per day per account |
| Sends per inbox per minute | Starts at 10. Pro and Enterprise inboxes can reach 30 as age and sending volume increase. |
| Recipients per inbox per day | Starts at 200. Pro and Enterprise inboxes can reach 2,000. Each To, Cc and Bcc recipient counts, including on replies. |
| API requests | 1,000 per minute per account |

Enterprise overrides and sender reputation can change these limits. See [rate limits](https://docs.openmail.sh/concepts/rate-limits).

When rate limited, wait for the duration specified in the `Retry-After` header before retrying.
