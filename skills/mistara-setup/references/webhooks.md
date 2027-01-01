# Webhooks

Add `"deliver": "webhook"` to a request to have the document made in the background. Mistara then sends the result to your server.

## Set up the address

Open **Webhooks** in the dashboard, enter your address and press **Save address**. There is one address for test keys and one for live keys. Owners, admins and developers can change them.

Copy the signing secret, which starts with `whsec_`. It is shown once. **Replace secret** makes a new one and stops the old one at once.

The address must:

- use `https://` on port 443 and be at most 2,048 characters;
- have no user name, password or `#` part, and no spaces;
- lead to a public address, not `localhost` or a private network.

Redirects are not followed.

## Send a request

The request answers `202` with the document's ID. The key's mode needs an address that is switched on, or the answer is a `422` that names `deliver`.

```json
{ "id": "0b6f6a52-0000-4000-8000-000000000001" }
```

The request is accepted even when the team has no documents left. If none is left when the document is made, the message is `document.failed` with `plan_limit_reached`.

## Messages

Each message is a `POST` with a JSON body. `timestamp` is when the message was recorded.

A finished document:

```json
{
  "type": "document.ready",
  "timestamp": "2026-12-23T12:00:00Z",
  "data": {
    "id": "0b6f6a52-0000-4000-8000-000000000001",
    "url": "$MISTARA_URL/api/v1/documents/0b6f6a52-0000-4000-8000-000000000001/file?code=…",
    "expires_at": "2026-12-24T12:00:00Z"
  }
}
```

Download `data.url` before `expires_at`, without a key.

A failed document:

```json
{
  "type": "document.failed",
  "timestamp": "2026-12-23T12:00:00Z",
  "data": {
    "id": "0b6f6a52-0000-4000-8000-000000000001",
    "code": "invalid_data"
  }
}
```

The codes are listed in [api.md](api.md). A busy or unreachable service is tried again for you, so `document.failed` is final.

## Headers

| Header              | Value                                                                   |
| ------------------- | ----------------------------------------------------------------------- |
| `webhook-id`        | The message's ID. It stays the same on every try                        |
| `webhook-timestamp` | The time of this try, in seconds since 1970                             |
| `webhook-signature` | `v1,` and a signature. The header can hold several, separated by spaces |
| `content-type`      | `application/json`                                                      |
| `user-agent`        | `Mistara-Webhooks/1.0`                                                  |

## Check the signature

Always check a message before you act on it.

1. Take the secret without `whsec_` and decode it from base64.
2. Compute HMAC-SHA256 with it over `webhook-id`, a full stop, `webhook-timestamp`, a full stop and the raw body, exactly as received.
3. Encode the result in base64 and put `v1,` before it.
4. Compare it with each entry in `webhook-signature` using a constant-time comparison.
5. Reject a `webhook-timestamp` more than 5 minutes from your clock.

Use the body bytes as they arrive. Parsing the JSON and writing it out again changes the signature. The examples below do these steps. Set `MISTARA_WEBHOOK_SECRET` to your secret first.

## Retries

Answer with a `2xx` status within 15 seconds. Anything else is tried again after 5 seconds, 5 minutes, 30 minutes, 2 hours, 5 hours and 10 hours: seven tries in all. No try is made after the download link has expired.

Answer `410 Gone` to switch the address off. Other waiting messages for it fail. An address that is switched off gets nothing until you save it again.

## Handle repeats

A message can arrive more than once. Save each `webhook-id` with a unique constraint and do nothing when you have seen it before. Answer quickly and do slow work, such as downloading the file, in your own queue. Messages can arrive in any order.

## Send again

The **Delivery log** on the **Webhooks** page shows each message and its tries, and is kept for 30 days. **Send again** repeats a `document.ready` message that was delivered or failed, with the same `webhook-id` and seven new tries. It works while the file is still available and the address is on. A `document.failed` message cannot be sent again.

## Cancel

`DELETE /api/v1/documents/{id}` removes a document that is still waiting and cancels its message. Removing the webhook address cancels that mode's waiting documents and messages.

## What is kept

A waiting request is stored encrypted until the document is made or given up, at most 1 hour. The finished PDF is kept for 24 hours, like any download link. If your team has turned storage on, a copy is also kept for the time you chose: 24 hours, 7, 30 or 90 days, as far as the team's plan allows.

## Receiver examples

```js
import { createHmac, timingSafeEqual } from 'node:crypto'
import { createServer } from 'node:http'

const secret = process.env.MISTARA_WEBHOOK_SECRET

function isGenuine(headers, body) {
  const id = headers['webhook-id']
  const timestamp = headers['webhook-timestamp']
  const signatures = headers['webhook-signature']
  if (!id || !timestamp || !signatures) return false
  if (!(Math.abs(Date.now() / 1000 - Number(timestamp)) <= 300)) return false

  const key = Buffer.from(secret.replace(/^whsec_/, ''), 'base64')
  const digest = createHmac('sha256', key)
    .update(`${id}.${timestamp}.`)
    .update(body)
    .digest('base64')
  const expected = Buffer.from(`v1,${digest}`)

  return signatures.split(' ').some((signature) => {
    const sent = Buffer.from(signature)
    return sent.length === expected.length && timingSafeEqual(sent, expected)
  })
}

createServer(async (request, response) => {
  const chunks = []
  for await (const chunk of request) chunks.push(chunk)
  const body = Buffer.concat(chunks)

  if (!isGenuine(request.headers, body)) {
    response.writeHead(401).end()
    return
  }

  console.log(JSON.parse(body.toString()).type)
  response.writeHead(204).end()
}).listen(4000)
```

```python
import base64
import hashlib
import hmac
import json
import os
import time
from http.server import BaseHTTPRequestHandler, HTTPServer

SECRET = os.environ["MISTARA_WEBHOOK_SECRET"]


def is_genuine(headers, body):
    message_id = headers.get("webhook-id")
    timestamp = headers.get("webhook-timestamp")
    signatures = headers.get("webhook-signature")
    if not message_id or not timestamp or not signatures or not timestamp.isdigit():
        return False
    if abs(time.time() - int(timestamp)) > 300:
        return False

    key = base64.b64decode(SECRET.removeprefix("whsec_"))
    signed = f"{message_id}.{timestamp}.".encode() + body
    digest = hmac.new(key, signed, hashlib.sha256).digest()
    expected = b"v1," + base64.b64encode(digest)

    return any(
        hmac.compare_digest(signature.encode(), expected)
        for signature in signatures.split(" ")
    )


class Receiver(BaseHTTPRequestHandler):
    def do_POST(self):
        body = self.rfile.read(int(self.headers.get("content-length", 0)))

        if not is_genuine(self.headers, body):
            self.send_response(401)
        else:
            print(json.loads(body)["type"])
            self.send_response(204)
        self.end_headers()


HTTPServer(("", 4000), Receiver).serve_forever()
```

```php
<?php

function isGenuine(string $secret, array $server, string $body): bool
{
    $id = $server['HTTP_WEBHOOK_ID'] ?? '';
    $timestamp = $server['HTTP_WEBHOOK_TIMESTAMP'] ?? '';
    $signatures = $server['HTTP_WEBHOOK_SIGNATURE'] ?? '';
    if ($id === '' || $signatures === '' || !ctype_digit($timestamp)) {
        return false;
    }
    if (abs(time() - (int) $timestamp) > 300) {
        return false;
    }

    $key = base64_decode(substr($secret, strlen('whsec_')), true);
    $expected = 'v1,' . base64_encode(hash_hmac('sha256', "$id.$timestamp.$body", $key, true));

    foreach (explode(' ', $signatures) as $signature) {
        if (hash_equals($expected, $signature)) {
            return true;
        }
    }

    return false;
}

$body = file_get_contents('php://input');

if (!isGenuine(getenv('MISTARA_WEBHOOK_SECRET'), $_SERVER, $body)) {
    http_response_code(401);
    exit;
}

error_log(json_decode($body, true, 512, JSON_THROW_ON_ERROR)['type']);
http_response_code(204);
```
