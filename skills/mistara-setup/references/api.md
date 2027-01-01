# API reference

There are three endpoints: make a document, download it from its link, and delete the link early.

| Method and path                          | Key | Does                                                      |
| ---------------------------------------- | --- | --------------------------------------------------------- |
| `POST /api/v1/documents`                 | yes | Makes a PDF                                               |
| `GET /api/v1/documents/{id}/file?code=…` | no  | Shows a PDF behind a download link                        |
| `DELETE /api/v1/documents/{id}`          | yes | Deletes a download link or waiting document, and its copy |

The API address is in `MISTARA_URL`. Call it from your server, not from a browser, so that your key stays secret.

Live keys make no documents until the team has a paid plan or prepaid documents. How many documents a team can make depends on its plan.

## Headers

| Header            | Required | Value                                           |
| ----------------- | -------- | ----------------------------------------------- |
| `Authorization`   | yes      | `Bearer` and your API key                       |
| `Content-Type`    | yes      | `application/json`                              |
| `Idempotency-Key` | no       | Your own ID for this document, for safe retries |

## The request body

The body is one JSON object, at most 10 MB. Send one of these four.

| Body                                                                    | Use                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------- |
| `{"html": "…", "files": {…}}`                                           | An HTML page                                    |
| `{"template": "invoice", "language": "ar", "data": {…}, "assets": {…}}` | A ready-made template                           |
| `{"template": "<template ID>", "data": {…}, "assets": {…}}`             | A template saved and published in the dashboard |
| `{"template": {…}, "data": {…}, "assets": {…}}`                         | Your own template                               |

| Field      | Type                            | Meaning                                                        |
| ---------- | ------------------------------- | -------------------------------------------------------------- |
| `html`     | string, not blank               | The page. Cannot be sent together with `template`              |
| `files`    | object                          | Optional, with `html`. File name to base64                     |
| `template` | string or object                | A ready-made name, a saved template's ID, or your own template |
| `language` | `"ar"`, `"en"` or `"bilingual"` | Required with a ready-made name. Not allowed otherwise         |
| `data`     | object                          | Required with `template`                                       |
| `assets`   | object                          | Optional, with `template`. Image name to base64 PNG or JPEG    |
| `deliver`  | `"link"` or `"webhook"`         | Optional. Without it, the response is the PDF                  |

Unknown fields are rejected. Your data is passed on byte for byte, so `1.10` stays `1.10`.

## Use a saved template

Templates made in the dashboard editor are saved there. Publish one, copy its ID, and send the ID as `template`:

```json
{
  "template": "01a2b3c4-5d6e-7f80-9a1b-2c3d4e5f6071",
  "data": { "customer": { "name": "شركة النيل" } }
}
```

- `"template": "<template ID>"` uses the latest published version.
- `"template": "<template ID>@7"` always uses version 7, so you can test a new version before you switch to it.
- Saving a draft never changes your documents. Only publishing does.
- The latest 50 versions of each template are kept. A request that names an older one gets `template_version_not_found`.
- Test and live keys use the same published versions.
- Images come from `assets` in each request, except the ones uploaded in the dashboard and chosen in the template, which Mistara adds itself. An image sent in `assets` under the same name wins.

## Responses

| `deliver`   | Status | Body                                           |
| ----------- | ------ | ---------------------------------------------- |
| not sent    | `200`  | The PDF, with `Content-Type: application/pdf`  |
| `"link"`    | `201`  | `{"id": "…", "url": "…", "expires_at": "…"}`   |
| `"webhook"` | `202`  | `{"id": "…"}`. The result arrives as a webhook |

Any other status is an error with a JSON body. Check the status before you save the response as a PDF. A request can take up to 90 seconds, so set your client's timeout a little above that.

With `"deliver": "webhook"`, only the fields of the request are checked before the `202`. Errors in your template or data arrive later as `document.failed`. A saved template is looked up before the `202`, and the document uses the version that was the latest at that moment.

`expires_at` is a UTC time such as `2026-03-10T12:00:00Z`.

## Delete a document

`DELETE /api/v1/documents/{id}` answers `204`. Use a key of the same team and the same mode as the one that made the document. It also deletes the copy kept by your team's storage, even after the link has expired. That copy stops opening at once, and its file is removed from storage within a few minutes. Anything else is a `404`, and so is an expired link with no kept copy.

Anyone who can create API keys, developers included, can delete copies this way with a key of the same mode. Only owners and admins can open copies, or delete them in the dashboard. A PDF returned in the response has no ID in the answer, so an owner or admin deletes its copy in the dashboard.

## Retry safely with Idempotency-Key

Add an `Idempotency-Key` header to repeat a request without counting a second document. Use an ID that is unique for one document, such as your invoice ID.

- It has 1 to 255 visible ASCII characters and is sent once.
- It belongs to your team and key mode. It is remembered for 24 hours from the first document it made. Retries do not extend this.
- Retry with exactly the same body, byte for byte. The same JSON with other spacing or field order is a different body.
- The same key with the same body makes the PDF again. The earlier PDF is not replayed.
- The same key with a different body is a `409` with the code `idempotency_key_reused`.
- A request that fails leaves the key free, so you can correct it and use the same key.
- If two different requests use a new key at the same time, one gets the PDF and the other the `409`.

With `"deliver": "link"`, a retry makes a new link. Earlier links keep working until they expire. With `"deliver": "webhook"`, a repeated request makes a second document with its own ID and message, and it counts once.

## What is kept

A PDF returned in the response is not stored unless your team has turned storage on. An owner or admin can keep a copy of each new PDF for 24 hours, 7, 30 or 90 days, as far as the team's plan allows, up to 5 GB or 50,000 PDFs per team, whichever comes first. A deleted copy stops opening at once, and its file is removed from storage within a few minutes. Every document also gets a history line for 90 days, with the time, the key mode, the result and what happened to the copy, and nothing about its contents. Failed requests add at most 1,000 history lines per team each day (UTC), test and live together. Past that they still get their normal error answer. Documents that succeed, and webhook documents that were accepted and then failed, are always recorded. A download link keeps the PDF for 24 hours. A waiting webhook request is kept encrypted until the document is made or given up.

## Example

```bash
http_status=$(curl --silent --show-error --max-time 100 \
  --output response.tmp --write-out '%{http_code}' \
  "$MISTARA_URL/api/v1/documents" \
  --header "Authorization: Bearer $MISTARA_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: receipt-R-0002" \
  --data-binary '{"template":"receipt","language":"en","deliver":"link","data":{"number":"R-0002","issued_on":"2026-12-23","currency":"EGP","company":{"name":"Sample Supplies"},"payer":"Sample Customer","amount":"100.00","purpose":"Deposit","payment_method":"Cash"}}')

if [ "$http_status" = "201" ]; then
  cat response.tmp
else
  echo "Request failed with status $http_status: $(cat response.tmp)"
fi
rm -f response.tmp
```

## Download links

Add `"deliver": "link"` to a request to get a link instead of the PDF. Use it when another person or system downloads the file.

```json
{
  "id": "0b6f6a52-0000-4000-8000-000000000001",
  "url": "$MISTARA_URL/api/v1/documents/0b6f6a52-0000-4000-8000-000000000001/file?code=…",
  "expires_at": "2026-12-24T12:00:00Z"
}
```

The status is `201`. The `url` shows the PDF to anyone who has it, without an account or a key, until `expires_at`, 24 hours after it was made. Treat it like a password.

The files behind your team's links that have not expired can add up to 5 GB. Past that the answer is `429` `link_storage_full`. Delete links you no longer need, wait for some to expire, or ask for the PDF in the response.

### Download

Send a `GET` request to `url` without an `Authorization` header. Use the whole address as you got it, including `code`.

- A link that does not work answers `404`. It can be wrong, expired or deleted; the answer is the same.
- Range requests work. A range outside the file answers `416`.
- One network address can open 60 links a minute. `HEAD` and range requests count.

### Delete early

Delete the document when the file has been collected, or when the link was sent to the wrong person.

```http
DELETE /api/v1/documents/{id}
Authorization: Bearer mst_test_…
```

The answer is `204` and the link stops at once. A copy kept by your team's storage is deleted too: it stops opening at once, and its file is removed from storage within a few minutes. Use a key of the same team and mode as the one that made the document. Anything else, including an expired link with no kept copy, answers `404`.

### Retries

A retry with the same `Idempotency-Key` makes the PDF again with a new link. Earlier links keep working until they expire. A link lasts 24 hours even if your request lost its connection before you received the link.

## Errors

Every error has a status, and a JSON body with the same shape.

```json
{
  "code": "invalid_data",
  "message": "the data does not match the template",
  "fields": [{ "field": "data.total", "problem": "is missing" }]
}
```

`code` is stable, so write your code against it. `message` is for people and can change. `fields` is left out when there are none, and lists at most 100 fields. The one exception to this shape is a `416` for a bad range on a download, which has an empty body.

### Codes

| Status | `code`                       | Meaning                                                                            | What to do                                                     |
| ------ | ---------------------------- | ---------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 400    | `bad_request`                | The request cannot be read, for example the body is not valid JSON                 | Fix the request                                                |
| 401    | `unauthorized`               | No valid API key                                                                   | Check the key                                                  |
| 402    | `plan_limit_reached`         | No live documents left, or the month's Sandbox test documents are used up          | Do not retry. Tell the user                                    |
| 404    | `not_found`                  | No such address, or the link or document is not available                          | Check the address. Make the document again if the link expired |
| 405    | `method_not_allowed`         | The address does not take that method                                              | Use the right method                                           |
| 408    | `request_timeout`            | The body took too long to arrive                                                   | Retry                                                          |
| 409    | `idempotency_key_reused`     | The `Idempotency-Key` was used with a different body                               | Use a new key, or send the first body again                    |
| 413    | `request_too_large`          | The body is over 10 MB, or its JSON or form is too complex                         | Send less                                                      |
| 415    | `unsupported_media_type`     | The body is not sent as JSON                                                       | Set `Content-Type: application/json`                           |
| 422    | `invalid_request`            | A field is missing, unknown or has the wrong kind of value                         | Fix the named fields                                           |
| 422    | `invalid_template`           | The template is not valid                                                          | Fix the template                                               |
| 422    | `template_not_published`     | The saved template has never been published                                        | Publish it in the dashboard                                    |
| 422    | `template_version_not_found` | The saved template has no such version. Only the latest 50 are kept                | Use a newer version, or leave out the number                   |
| 422    | `invalid_data`               | The data does not fit the template                                                 | Fix the named fields                                           |
| 422    | `invalid_block`              | A block cannot be drawn, for example its image was not sent or is not PNG or JPEG  | Fix the block named in the message                             |
| 422    | `layout_failed`              | The document cannot be laid out                                                    | Make content narrower or shorter, or columns wider             |
| 422    | `invalid_file`               | An asset or file is not valid base64, or a file has a bad name or type             | Fix the file                                                   |
| 422    | `unavailable_links`          | HTML: the page uses a link that was not sent                                       | Send the file in `files`                                       |
| 422    | `print_failed`               | HTML: the browser could not print the page                                         | Simplify the page, stop endless changes by scripts             |
| 422    | `page_limit`                 | Too many pages                                                                     | Split the document                                             |
| 422    | `time_limit`                 | Drawing took too long                                                              | Make the document smaller                                      |
| 422    | `memory_limit`               | The document needs too much memory                                                 | Make the document or its images smaller                        |
| 422    | `output_limit`               | The PDF, or what the page produces, is too large                                   | Use smaller images                                             |
| 429    | `rate_limited`               | Too many requests, opened links or wrong keys                                      | Wait for `Retry-After`                                         |
| 429    | `concurrency_limited`        | Both document places your team uses are busy                                       | Wait for `Retry-After`                                         |
| 429    | `link_storage_full`          | Your team's download links would hold more than 5 GB of files                      | Delete a link, wait, or ask for the PDF in the response        |
| 429    | `too_many_waiting`           | 100 documents, or 100 MB of requests, are already waiting to be made for your team | Wait for `Retry-After`                                         |
| 500    | `server_error`               | Something went wrong on our side                                                   | Retry                                                          |
| 502    | `renderer_failed`            | The document could not be made on our side                                         | Retry                                                          |
| 503    | `unavailable`                | The service is busy, or a link's file cannot be stored or read                     | Wait for `Retry-After`, then retry                             |
| 503    | `timed_out`                  | The whole request took too long                                                    | Wait for `Retry-After`, then retry                             |
| 504    | `renderer_timed_out`         | Making the document took too long                                                  | Retry                                                          |

### Which errors to retry

Retry `408`, `429`, `500`, `502`, `503` and `504`. Do not retry any other `4xx`: the same request will fail again.

- Wait for the number of seconds in `Retry-After` when it is present. Otherwise wait longer after each try.
- For `link_storage_full` that wait can be a day. Delete a link, or ask for the PDF in the response, instead of waiting.
- Retrying a `402` `plan_limit_reached` does not help.
- Stop after a few tries.
- Send the same `Idempotency-Key` and the same body, so that a document that was made is not counted twice. See Retry safely with Idempotency-Key above.

### Codes in webhooks

A `document.failed` webhook carries only a `code`. It can be one of the `422` codes above, `request_too_large`, `idempotency_key_reused`, or one of these.

| `code`               | Meaning                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| `render_failed`      | Making the document failed five times on our side                       |
| `link_storage_full`  | The file did not fit under the 5 GB your team's download links can hold |
| `plan_limit_reached` | No document was left for your team when this one was to be made         |
| `expired`            | The document was not made within 1 hour                                 |
| `server_error`       | The waiting request could not be read on our side                       |

To see which field was wrong, send the same request without `"deliver"` and read the response.

Other pages: [HTML rules](html.md), [webhooks](webhooks.md).
