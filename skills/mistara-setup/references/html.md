# HTML and CSS

Send an HTML page in `html` and get a PDF. Send the page's images, fonts and style sheets in `files`. The page has no internet access.

```json
{
  "html": "<!doctype html><html lang=\"ar\" dir=\"rtl\">…</html>",
  "files": { "logo.png": "iVBORw0KGgo…", "style.css": "Ym9keSB7fQ==" }
}
```

The `deliver` field and the `Idempotency-Key` header work as described in [api.md](api.md). Mistara does not change your text: format numbers, dates and money yourself.

## Files

`files` maps a file name to the file written as base64. The page uses a file by its relative name, such as `<img src="logo.png">` or `url("fonts/brand.ttf")`.

| Rule        | Limit                                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| Name length | At most 200 characters                                                                                        |
| Folders     | Allowed, written with `/`. No empty parts, `.`, `..`, backslashes or control characters                       |
| Extensions  | `css`, `gif`, `htm`, `html`, `jpeg`, `jpg`, `js`, `json`, `otf`, `png`, `svg`, `ttf`, `webp`, `woff`, `woff2` |
| Size        | The whole request, with base64, is at most 10 MB                                                              |

A bad name, another extension or broken base64 gives `invalid_file`.

## Links that are not sent

The browser can only read the files you sent, plus `data:` and `blob:` URLs. A page that loads anything else, such as a font or image from the internet, or a file name that is not in `files`, is rejected with `unavailable_links`. The error lists each link. Ordinary `<a href>` links are fine, because nothing loads until someone clicks them.

## Fonts

Noto Naskh Arabic and Noto Sans are available by name, and so are Noto Sans Hebrew, Noto Sans CJK, Noto Color Emoji, Noto Sans Math and Noto Sans Symbols. For any other font, send the file in `files` and declare it with `@font-face`.

```css
@font-face {
  font-family: Brand;
  src: url('fonts/brand.ttf');
}
body {
  font-family: Brand, 'Noto Naskh Arabic', sans-serif;
}
```

## Page size and margins

The page is A4 unless your CSS says otherwise. Set the size and margins with `@page`.

```css
@page {
  size: A4;
  margin: 18mm;
}
```

The page is printed with the `print` media type, and background colours and images are printed.

## JavaScript

JavaScript runs. The page is printed after it has loaded and its fonts are ready, with about 5 seconds of page time for scripts. Content that appears later is not printed. Scripts cannot reach the network. `window.print()` and dialogs do nothing.

## Right-to-left advice

- Set `<html lang="ar" dir="rtl">`.
- Use `text-align: start` and `end`, and `margin-inline-start` rather than `margin-left`, so the layout follows the direction.
- Wrap codes, IDs, email addresses, phone numbers, negative amounts and percentages in `<bdi dir="ltr">`.
- Use `dir="auto"` on text that users typed, so each value takes its own direction.
- Copying text out of a PDF has limits: words with vowel marks often break, and in Chrome brackets, emails, phone numbers and codes inside an Arabic sentence can copy in the wrong order.
- Do not use a blurred `text-shadow`: the text can copy with letters doubled.

## Limits and errors

| Limit                                | Value      |
| ------------------------------------ | ---------- |
| Time to print                        | 20 seconds |
| Time to prepare the text for copying | 10 seconds |
| Memory                               | 1 GB       |
| Pages                                | 200        |
| PDF size                             | 50 MB      |

| Code                | Meaning                                                                    |
| ------------------- | -------------------------------------------------------------------------- |
| `invalid_file`      | A file has a bad name, a wrong extension or broken base64                  |
| `unavailable_links` | The page loads a link that was not sent                                    |
| `print_failed`      | The browser could not print the page, for example because it kept changing |
| `page_limit`        | More than 200 pages                                                        |
| `time_limit`        | Printing took too long                                                     |
| `memory_limit`      | The page needs too much memory                                             |
| `output_limit`      | The PDF, or what the page produces, is too large                           |

Very detailed pages, such as large charts, can be too big to prepare for copying. Their Arabic then copies reversed. A page is too big above 4 MB of drawing instructions, and so are the pages after 32 MB in one document.
