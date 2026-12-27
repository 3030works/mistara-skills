---
name: mistara-templates
description: Use when writing or changing a Mistara JSON template, the block format that turns data into a PDF, so that Arabic and right-to-left documents print correctly. Also use when a custom layout is needed that the ready-made templates do not cover.
---

# Write a Mistara template

A template is JSON made of blocks. It is sent in the `template` field with `data`, without `language`. The full format, every limit and a complete example are in [references/template-format.md](references/template-format.md). Read it before writing a template. Unknown settings are rejected, so do not guess.

## Rules for correct Arabic

- Set `page.direction` to `rtl`. The first column of a table or columns block is then on the right.
- Choose `page.digits` once: `western` or `arabic_indic`.
- Put Arabic labels in the template and values in `data`. Join a label and a value as two parts of one `content` list.
- Use `money` for amounts, `date` for dates and `money_in_words_ar` for amounts in words. Set `currency_field`.
- Use `left_to_right` for codes, document numbers, IDs, emails and phone numbers.
- Do not reverse, reshape or pad Arabic text yourself. Send it as normal Unicode.
- Leave vowel marks and tanween out of text that users will copy: they break when copied from a PDF.
- No emoji: the template fonts cannot draw them.

## Rules for layout

- Totals are data. A template never calculates.
- Every field in a shown block is required. Guard optional ones with `show_if`, and optional tables with `show_if` on the same field as `rows`.
- Give amount columns enough width. A request is rejected when an amount, date or word is wider than its column.
- Every block `id` is unique in the whole template.
- Keep the template in the project as a file and send it with each request. If the team made and published it in the dashboard instead, send only its ID as `template`.

## Check it

`MISTARA_URL` and `MISTARA_KEY` may be set in the shell or in the project's env file (`.env`, or whichever file the project loads). Never print the key, display that file or ask for the key in the chat. Set `env_file` to the file the project loads, then check both places:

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

Use only a test key: if the key is a live key, ask for one starting `mst_test_`. A later command may not keep these values, so start the command that sends the request with the first four lines, then `case "$MISTARA_KEY" in mst_test_*) ;; *) false ;; esac &&`, which stops it unless the key is a test key.

Make a PDF with the test key (`MISTARA_KEY` to `$MISTARA_URL/api/v1/documents`) using realistic data: long names, many rows and large amounts, plus one request without the optional fields. Look at every page. Send made-up data, not real customer data.
