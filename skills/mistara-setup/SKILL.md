---
name: mistara-setup
description: Use when adding PDF generation with the Mistara API to a project, such as invoices, receipts, payslips or contracts, especially in Arabic or right-to-left. Covers the whole job from checking the key to a finished, tested function.
---

# Add Mistara to a project

Mistara is an HTTP API that turns a template or an HTML page into a PDF with correct Arabic and right-to-left layout. There is no SDK: use the project's own HTTP client.

## 1. Check the variables

`MISTARA_URL` is the API address without a trailing slash and `MISTARA_KEY` the API key. They may be set in the shell or in the project's env file (`.env`, or whichever file the project loads). Check both places without printing the key, and never display that file. Set `env_file` to the file the project loads, then run:

```bash
env_file=.env
read_env() { [ ! -f "$env_file" ] || sed -n "s/^\(export \)\{0,1\}$1=[\"']\{0,1\}\([^\"'[:space:]]*\).*/\2/p" "$env_file" | tail -n 1; }
export MISTARA_URL="${MISTARA_URL:-$(read_env MISTARA_URL)}"
export MISTARA_KEY="${MISTARA_KEY:-$(read_env MISTARA_KEY)}"
case "$MISTARA_KEY" in
  mst_test_*) if [ -n "$MISTARA_URL" ]; then echo ready; else echo "MISTARA_URL is missing"; fi ;;
  mst_live_*) echo "MISTARA_KEY is a live key" ;;
  *) echo "MISTARA_KEY is missing or is not a test key" ;;
esac
```

A later command may not keep these values. Start each command that uses them with the first four lines, then `case "$MISTARA_KEY" in mst_test_*) ;; *) false ;; esac &&`, so that they are loaded in the same command and nothing is sent with a live key.

If one is missing, stop and ask the user to add it to the project's environment. Never ask for the key in the chat. A key starting `mst_live_` is a live key: ask for a test key (`mst_test_`) instead.

## 2. Choose how to describe the document

| Need                                                                                                                    | Send                                                                            |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| An invoice, quotation, receipt, payslip, certificate, contract, sales report or shipping label with the standard layout | A ready-made template. See [references/ready-made.md](references/ready-made.md) |
| A custom layout                                                                                                         | Your own template. Use the mistara-templates skill                              |
| A template the team made and published in the dashboard                                                                 | Its ID as `template`, or `<ID>@7` to stay on version 7. No `language`           |
| An existing HTML page                                                                                                   | `html` and `files`. See [references/html.md](references/html.md)                |

## 3. Write the code

Follow the project's conventions.

- One server-side function maps the project's records to the fields. Nothing in browser or mobile code calls Mistara.
- Calculate every total in the project. Mistara never calculates.
- Money is a string such as `"1710.00"`, dates are `"YYYY-MM-DD"`.
- Read the address and key the way the project reads its other configuration. Add the two names, without values, to the project's example environment file.
- Set a timeout of about 100 seconds and check the status before using the body as a PDF.
- On an error, raise or log the `code` and `fields` with the record's ID. Never log the key or the request body.
- Send an `Idempotency-Key` built from the record's ID and version. Retry only 408, 429 and 5xx, a few times, after `Retry-After`, with the same key and the same body bytes. For `link_storage_full`, delete a link or ask for the PDF in the response instead of waiting. Never retry `402` `plan_limit_reached`: the team has no documents left.

[references/api.md](references/api.md) has the request, responses, download links and errors. To have documents made in the background, see [references/webhooks.md](references/webhooks.md).

## 4. Verify

1. Add a test in the project's style for the mapping function, without calling the real API.
2. Make one real document with the test key.
3. Open the PDF, or render a page to an image and look at it: Arabic letters are joined, columns run from right to left, totals match the records.
4. Check that no key is written in the code. List file names only, so that no key is printed: `grep -rIl --exclude='.env*' --exclude-dir=node_modules --exclude-dir=.git mst_ .`. A file that only names the prefix, such as `AGENTS.md`, is fine.

Tell the user this before they go to production: live keys make no documents until the team has a paid plan or prepaid documents.

Keep the change small. Do not add queues, storage or settings the user did not ask for.
