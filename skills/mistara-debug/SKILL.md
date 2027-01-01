---
name: mistara-debug
description: Use when a Mistara request fails, returns an error code, a document.failed webhook arrives, a webhook signature does not verify, or a PDF looks wrong. Finds the cause and fixes it.
---

# Debug a Mistara document

## 1. Read the whole error

The body is `{"code", "message", "fields": [{"field", "problem"}]}`. Record the status, the code and every field. Do not print the key or real customer data.

A `document.failed` webhook carries only a `code`. Send the same request without `deliver`, using a test key and made-up data, to get the message and fields. Not for `plan_limit_reached`: the team has no documents left, so do not send it again. Go to step 3.

## 2. Reproduce it small

Save the request body to a file and send it with the test key. `MISTARA_URL` and `MISTARA_KEY` may be set in the shell or in the project's env file (`.env`, or whichever file the project loads). This command reads both places. Set `env_file` to the file the project loads. Never print the key or display that file, and never ask for the key in the chat. If the key is a live key, ask for a test key (`mst_test_`).

```bash
env_file=.env
read_env() { [ ! -f "$env_file" ] || sed -n "s/^\(export \)\{0,1\}$1=[\"']\{0,1\}\([^\"'[:space:]]*\).*/\2/p" "$env_file" | tail -n 1; }
export MISTARA_URL="${MISTARA_URL:-$(read_env MISTARA_URL)}"
export MISTARA_KEY="${MISTARA_KEY:-$(read_env MISTARA_KEY)}"
case "$MISTARA_KEY" in mst_test_*) ;; *) echo "MISTARA_KEY is missing or is not a test key"; false ;; esac &&
curl --silent --show-error --max-time 100 --output response.tmp --write-out '%{http_code}\n' \
  "$MISTARA_URL/api/v1/documents" \
  --header "Authorization: Bearer $MISTARA_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @request.json
```

Remove parts of the body until the error goes away.

## 3. Find the cause

| Symptom                                                    | Likely cause                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| No response                                                | `MISTARA_URL` is unset or wrong, or the client's timeout is too short                                                                                                                                                                                                                                                               |
| 401                                                        | `MISTARA_KEY` is unset, cut off or revoked                                                                                                                                                                                                                                                                                          |
| 402 or `plan_limit_reached`                                | A live key without a paid plan or prepaid documents, no live documents left, or the Sandbox test documents for the month used up. Do not retry. Tell the user                                                                                                                                                                       |
| `invalid_request`                                          | A missing or unknown field, `language` sent with your own template, a saved template or `html`, both `html` and `template`, or a template ID that is not one of this team's                                                                                                                                                         |
| `invalid_data`, "is missing"                               | The data mapping leaves out a field. Add it, or guard the block with `show_if`                                                                                                                                                                                                                                                      |
| "must be an amount written as text"                        | Money was sent as a number or with separators. Send `"1710.00"`                                                                                                                                                                                                                                                                     |
| "must be a real date"                                      | Send `YYYY-MM-DD`                                                                                                                                                                                                                                                                                                                   |
| `invalid_template`                                         | An unknown setting, a repeated `id`, margins too large, or no `currency_field`                                                                                                                                                                                                                                                      |
| `template_not_published`                                   | The saved template has only a draft. Publish it in the dashboard                                                                                                                                                                                                                                                                    |
| `template_version_not_found`                               | The number after `@` does not exist or is older than the latest 50. Use a newer one, or leave it out                                                                                                                                                                                                                                |
| `invalid_block`                                            | An image is not in `assets` (an `uploaded:` image works only with a saved template) or is not PNG or JPEG, a character such as emoji has no font, or barcode or QR content cannot be encoded                                                                                                                                        |
| `layout_failed`                                            | A column is too narrow or an image or code does not fit                                                                                                                                                                                                                                                                             |
| `unavailable_links`                                        | HTML loads a URL. Send the file in `files` and use its name, or a `data:` URL                                                                                                                                                                                                                                                       |
| `time_limit`, `memory_limit`, `output_limit`, `page_limit` | The document is too large: fewer rows, smaller images                                                                                                                                                                                                                                                                               |
| 409                                                        | The `Idempotency-Key` was reused with a body that differs, even by spacing or field order                                                                                                                                                                                                                                           |
| 429                                                        | Too many requests or wrong keys, both document places the team uses busy, 100 documents or 100 MB already waiting for a webhook, or download links holding 5 GB. Correct a wrong key. For `link_storage_full`, delete a link or ask for the PDF in the response instead of waiting. Otherwise queue them and wait for `Retry-After` |
| 422 naming `deliver`                                       | No switched-on webhook address for this key's mode                                                                                                                                                                                                                                                                                  |
| Signature does not match                                   | The body was parsed and written again, the `whsec_` part was not removed and base64-decoded, or the wrong mode's secret is used                                                                                                                                                                                                     |
| Arabic copies wrong but looks right                        | A known limit: vowel marks, and in Chrome brackets, emails, phone numbers and codes inside Arabic                                                                                                                                                                                                                                   |

## 4. Fix the cause

Change the code that builds the request. Do not drop data, hide the error or retry a `422`. Retry only 408, 429 and 5xx, with the same `Idempotency-Key` and body. Add a test for the mapping that failed, then make the document again and look at it.

See [references/limits.md](references/limits.md) for every limit.
