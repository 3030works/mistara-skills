# Limits

Limits for a team apply to test and live keys together. The limit on documents made at once can count several teams together.

For a limit per minute, hour or day, the full amount is available at once and then refills evenly over that time, except wrong API keys, which are counted for each clock minute.

## Requests

| Limit                                                     | Value           | Past it                     |
| --------------------------------------------------------- | --------------- | --------------------------- |
| Requests a minute, per team, to make and delete documents | 60              | `429` `rate_limited`        |
| Documents being made at once, per creator or team         | 2               | `429` `concurrency_limited` |
| Request bodies waiting for a webhook, per team            | 100 MB together | `429` `too_many_waiting`    |
| Documents waiting for a webhook, per team                 | 100             | `429` `too_many_waiting`    |
| Request body, files and images included                   | 10 MB           | `413` `request_too_large`   |
| Time for a whole request                                  | 90 seconds      | `503` `timed_out`           |
| Fields listed in one error                                | 100             |                             |

A team uses the two places of the person who created it while that person is still an owner, and shares them with the other teams they created and still own. After that, the team has two places of its own. Nobody else's places are ever used.

Uploaded images count toward the 10 MB of each document at about 1.34 times their size, so a template with 5 MB of them leaves about 3 MB for the request's own data and images.

A request refused because two documents are running still counts toward the 60. A `"deliver": "webhook"` request is accepted while two documents are running, and its document takes one of the two places when it is made. If a connection drops or a request times out, its document can keep its place for up to 3 minutes.

## Documents

| Limit    | Templates  | HTML                                                |
| -------- | ---------- | --------------------------------------------------- |
| Time     | 10 seconds | 20 seconds to print, 10 seconds to prepare the text |
| Memory   | 512 MB     | 1 GB                                                |
| Pages    | 200        | 200                                                 |
| PDF size | 50 MB      | 50 MB                                               |

## Templates and files

| Limit                                      | Value                           |
| ------------------------------------------ | ------------------------------- |
| Saved templates, per team                  | 200                             |
| Size of a saved template                   | 1 MB                            |
| Uploaded images, per team                  | 50                              |
| Size of an uploaded image                  | 1 MB and 3,000 pixels on a side |
| Uploaded images in one template            | 5 MB together                   |
| Published versions kept, per template      | The latest 50                   |
| All published versions, per team           | 1 GB                            |
| Custom page width and height               | 10 to 5000 mm                   |
| Block sizes                                | Above 0, at most 5000           |
| Field path                                 | 200 bytes                       |
| Barcode content                            | 80 characters                   |
| Whole digits in an amount written in words | 15                              |
| HTML file name                             | 200 characters                  |
| Time for scripts in an HTML page           | About 5 seconds                 |

## Retries, links and keys

| Limit                                        | Value                                                      |
| -------------------------------------------- | ---------------------------------------------------------- |
| `Idempotency-Key`                            | 1 to 255 visible ASCII characters, remembered for 24 hours |
| Download link                                | 24 hours                                                   |
| Files behind a team's download links         | 5 GB together, past it `429` `link_storage_full`           |
| Links one network address can open           | 60 a minute                                                |
| Wrong API keys from one address before `429` | 30 a minute                                                |

## Webhooks

| Limit                           | Value                     |
| ------------------------------- | ------------------------- |
| Address length                  | 2,048 characters          |
| Time to answer a message        | 15 seconds                |
| Tries for a message             | 7                         |
| Messages sent at once, per team | 4, at most 2 of them test |
| Time to make a waiting document | 1 hour                    |
| Delivery log                    | 30 days                   |

## Account

| Limit                                        | Value       |
| -------------------------------------------- | ----------- |
| Teams one person can own                     | 3           |
| Teams one person can create                  | 10 a minute |
| New API keys                                 | 20 a minute |
| Confirmation and password reset links        | 60 minutes  |
| Team invitations                             | 7 days      |
| Team invitations sent                        | 20 a minute |
| Invitations to one address, per team         | 3 an hour   |
| Invitations one person can send              | 50 a day    |
| Sign-in tries, per email and network         | 5 a minute  |
| Wrong sign-in tries, per account             | 100 an hour |
| Wrong sign-in tries, per account and network | 20 an hour  |
| Team invitations accepted                    | 10 a minute |
| Webhook changes and "Send again"             | 20 a minute |
