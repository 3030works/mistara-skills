# Own template format

Send the template in the `template` field of `POST $MISTARA_URL/api/v1/documents`, with `data` and, if it shows images, `assets`. Do not send `language`.

## Top level

```json
{
  "format": 1,
  "page": {
    "size": "A4",
    "margin_mm": 18,
    "direction": "rtl",
    "digits": "western"
  },
  "currency_field": "currency",
  "header": [],
  "footer": [],
  "body": [],
  "placed": []
}
```

| Setting          | Required                          | Meaning                                           |
| ---------------- | --------------------------------- | ------------------------------------------------- |
| `format`         | yes                               | Must be `1`                                       |
| `page`           | yes                               | Page settings                                     |
| `currency_field` | when any field has a money format | The data field that holds the currency code       |
| `header`         | no                                | Blocks printed at the top of every page           |
| `footer`         | no                                | Blocks printed at the bottom of every page        |
| `body`           | yes                               | Blocks that flow down the page and onto new pages |
| `placed`         | no                                | Images and codes at a fixed position              |

Unknown settings are rejected, here and in every block.

## Page

All four settings are required.

| Setting     | Values                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `size`      | `"A4"` (210 × 297 mm), `"A5"` (148 × 210 mm), `"Letter"` (215.9 × 279.4 mm) or `{ "custom": { "width_mm": 100, "height_mm": 150 } }` |
| `margin_mm` | 0 or more. Twice the margin must be less than the width and less than the height                                                     |
| `direction` | `"rtl"` or `"ltr"`                                                                                                                   |
| `digits`    | `"western"` (123) or `"arabic_indic"` (١٢٣)                                                                                          |

A custom width and height must each be from 10 to 5000 mm.

## Blocks

Every block has these settings.

| Setting   | Required | Meaning                                                                                                   |
| --------- | -------- | --------------------------------------------------------------------------------------------------------- |
| `id`      | yes      | A name that is not empty and is used only once in the whole template, including columns and placed blocks |
| `type`    | yes      | One of the types below                                                                                    |
| `show_if` | no       | Shows the block only when a condition is true                                                             |

All sizes are in millimetres. A size must be above 0 and at most 5000. `align` is `"start"` (the default), `"center"` or `"end"`. In a right-to-left document, start is on the right.

| `type`        | Settings                                 |
| ------------- | ---------------------------------------- |
| `text`        | `content`, `style`, `align`, `direction` |
| `table`       | `rows`, `columns`, `repeat_header`       |
| `image`       | `asset`, `width_mm`, `align`             |
| `columns`     | `columns`                                |
| `line`        | none                                     |
| `space`       | `height_mm`                              |
| `page_break`  | none                                     |
| `page_number` | `align`                                  |
| `qr_code`     | `content`, `width_mm`                    |
| `barcode`     | `content`, `width_mm`, `height_mm`       |

### Text

```json
{
  "id": "total",
  "type": "text",
  "style": "heading",
  "align": "end",
  "content": ["الإجمالي: ", { "field": "total", "format": "money" }]
}
```

`content` is a list with at least one part. A part is a string, or an object with a `field` and an optional `format`. The parts are joined in order. A `\n` in a string or a value starts a new line.

| `style`          | Size        |
| ---------------- | ----------- |
| `title`          | 20 pt, bold |
| `heading`        | 13 pt, bold |
| `body` (default) | 10.5 pt     |
| `small`          | 9 pt        |

`direction` is `"rtl"` or `"ltr"`. Without it the block uses the page's direction.

### Table

```json
{
  "id": "items",
  "type": "table",
  "rows": "items",
  "columns": [
    { "title": "الصنف", "field": "name", "width": 4 },
    {
      "title": "المبلغ",
      "field": "amount",
      "format": "money",
      "width": 2,
      "align": "end"
    }
  ]
}
```

| Setting         | Meaning                                                                   |
| --------------- | ------------------------------------------------------------------------- |
| `rows`          | The data field that holds the list of rows. It must have at least one row |
| `columns`       | At least one column                                                       |
| `repeat_header` | Prints the titles again on each new page. Default `true`                  |

A column has `title` (plain text), `field` (read from each row), `width`, and optionally `format` and `align`. `width` is a share: a column of width 4 is twice as wide as a column of width 2.

To make a list optional, put `show_if` on the table with the same field as `rows`.

### Image

```json
{
  "id": "logo",
  "type": "image",
  "asset": "logo",
  "width_mm": 30,
  "align": "end"
}
```

`asset` is a name in the request's `assets` object. The value there is a PNG or JPEG file written as base64. The height follows from the image's shape.

A template saved in the dashboard can use an uploaded image instead. Choose it in the image block's settings in the editor, and `asset` becomes `uploaded:` followed by the image's ID. Mistara adds the image when a document is made from the saved template, so the request does not send it. An image sent in `assets` under the same name wins. An uploaded image works only with saved templates, not with a template sent in the request. Upload images in the dashboard; there is no API key endpoint for it. Each image is a PNG or JPEG of at most 1 MB and 3,000 pixels on a side, a team keeps at most 50, and one template can use at most 5 MB of them.

### Columns

```json
{
  "id": "top",
  "type": "columns",
  "columns": [
    {
      "width": 2,
      "blocks": [
        {
          "id": "seller",
          "type": "text",
          "content": [{ "field": "seller.name" }]
        }
      ]
    },
    {
      "width": 1,
      "blocks": [
        {
          "id": "number",
          "type": "text",
          "content": [{ "field": "number", "format": "left_to_right" }]
        }
      ]
    }
  ]
}
```

There is at least one column, each with a `width` share and `blocks`. The first column is on the right in a right-to-left document. There is a 5 mm gap between columns. Columns cannot be inside other columns.

### Page break and page number

`page_break` is allowed only directly in `body`, not in the header, the footer or a column. `page_number` prints the page and the page count, such as `1 / 2`.

### QR code and barcode

```json
{
  "id": "tracking",
  "type": "barcode",
  "width_mm": 70,
  "height_mm": 15,
  "content": [{ "field": "tracking_number" }]
}
```

`content` works as in a text block, but its fields take no `format`: the code holds the value as you send it. A barcode is Code 128 and holds English letters, digits and symbols, up to 80 characters. A QR code can also hold Arabic text.

## Placed blocks

`placed` holds blocks at a fixed position, such as a stamp. Only `image`, `qr_code` and `barcode` can be placed. Each needs three more settings.

| Setting | Meaning                                 |
| ------- | --------------------------------------- |
| `page`  | `"first"`, `"last"` or `"every"`        |
| `x_mm`  | Distance from the left edge of the page |
| `y_mm`  | Distance from the top edge of the page  |

The position must be on the page, and the image or code must not go past a page edge. Body text and images never sit under a placed block. On the last page, the content that would be under it moves to a new page, or the block gets a page of its own. On the first page or on every page, the body stops short of it. A block that covers the whole body area counts as a background. The header and footer do not move.

## Fields

A field is a path into `data`: names joined by dots, such as `customer.name`. A path is at most 200 bytes. It cannot select an item of a list; use a table for lists.

| `format`            | The data must be                         | It prints as                                                              |
| ------------------- | ---------------------------------------- | ------------------------------------------------------------------------- |
| `text` (default)    | a string or a number                     | as sent                                                                   |
| `left_to_right`     | a string or a number                     | as sent, read from left to right. Use it for codes, IDs and phone numbers |
| `date`              | a string `"YYYY-MM-DD"` with a real date | `23/12/2026`                                                              |
| `money`             | a string such as `"1710.00"` or `"-5"`   | `EGP 1,710.00`                                                            |
| `money_in_words_ar` | the same, not negative                   | the amount in Arabic words                                                |

A number in scientific notation, such as `1e-9`, is rejected. With `arabic_indic` digits, dates, money and numbers in `text` fields print in Arabic digits. Strings, `left_to_right` values and digits typed in the template print as they are.

## Currency

`currency_field` names the data field that holds the currency code, such as `"currency"`. There is one currency per document. The code is three capital letters. It is checked when a money field is shown.

`money_in_words_ar` works with `EGP`, `SAR`, `AED`, `KWD`, `BHD`, `OMR`, `QAR`, `JOD`, `USD` and `EUR`. It rejects a negative amount, an amount with more than 15 whole digits and an amount with more decimals than the currency has. `KWD`, `BHD`, `OMR` and `JOD` have three decimals, the others two.

## Conditions

```json
{ "show_if": { "field": "discount" } }
```

```json
{ "show_if": { "field": "status", "equals": "paid" } }
```

Without `equals`, the block shows when the field has a value. `null`, blank text, an empty list and an absent field have no value. `false` and `0` do. With `equals`, the value must have the same type and be the same. `equals` takes a string, a number, `true` or `false`.

## Missing data

Every field in a shown block is required. A missing one rejects the request and names the field, such as `data.items[1].amount`. Fields in hidden blocks are not checked. Extra data is ignored.

## Layout rules

- A request is rejected when an amount, date, number, Arabic word, image or code is wider than its column, when a column is too narrow for one character, or when an image or code is taller than the page.
- Neighbouring blocks that show money, such as the totals, stay on one page unless together they are taller than half of it.
- The content of one set of columns stays on one page, unless it is taller than half the page or the columns hold a table.
- A table header taller than half the page is printed once.
- Templates use the fonts Noto Naskh Arabic and Noto Sans. Text that these fonts cannot draw, such as emoji, is rejected.

## Complete example

A delivery note with a header, a table, an optional note, a stamp and a QR code.

```json
{
  "template": {
    "format": 1,
    "page": {
      "size": "A4",
      "margin_mm": 18,
      "direction": "rtl",
      "digits": "western"
    },
    "currency_field": "currency",
    "header": [
      {
        "id": "top",
        "type": "columns",
        "columns": [
          {
            "width": 2,
            "blocks": [
              {
                "id": "company",
                "type": "text",
                "style": "heading",
                "content": [{ "field": "company.name" }]
              }
            ]
          },
          {
            "width": 1,
            "blocks": [
              {
                "id": "number",
                "type": "text",
                "align": "end",
                "content": [{ "field": "number", "format": "left_to_right" }]
              }
            ]
          }
        ]
      },
      { "id": "top-line", "type": "line" }
    ],
    "footer": [{ "id": "pages", "type": "page_number", "align": "center" }],
    "body": [
      {
        "id": "title",
        "type": "text",
        "style": "title",
        "content": ["إذن تسليم"]
      },
      {
        "id": "date",
        "type": "text",
        "content": ["التاريخ: ", { "field": "issued_on", "format": "date" }]
      },
      {
        "id": "customer",
        "type": "text",
        "content": ["العميل: ", { "field": "customer.name" }]
      },
      { "id": "gap", "type": "space", "height_mm": 6 },
      {
        "id": "items",
        "type": "table",
        "rows": "items",
        "columns": [
          { "title": "الصنف", "field": "name", "width": 4 },
          {
            "title": "الكمية",
            "field": "quantity",
            "width": 1,
            "align": "center"
          },
          {
            "title": "المبلغ",
            "field": "amount",
            "format": "money",
            "width": 2,
            "align": "end"
          }
        ]
      },
      {
        "id": "total",
        "type": "text",
        "style": "heading",
        "align": "end",
        "content": ["الإجمالي: ", { "field": "total", "format": "money" }]
      },
      {
        "id": "total-words",
        "type": "text",
        "content": [{ "field": "total", "format": "money_in_words_ar" }]
      },
      {
        "id": "note",
        "type": "text",
        "show_if": { "field": "note" },
        "content": ["ملاحظة: ", { "field": "note" }]
      }
    ],
    "placed": [
      {
        "id": "verify",
        "type": "qr_code",
        "page": "last",
        "x_mm": 18,
        "y_mm": 245,
        "width_mm": 25,
        "content": [{ "field": "verification_url" }]
      }
    ]
  },
  "data": {
    "number": "DN-0001",
    "issued_on": "2026-12-23",
    "currency": "EGP",
    "company": { "name": "شركة المثال للتوريدات" },
    "customer": { "name": "مكتبة المثال" },
    "items": [
      { "name": "ورق تصوير A4", "quantity": 3, "amount": "441.00" },
      { "name": "حبر طابعة", "quantity": 1, "amount": "125.50" }
    ],
    "total": "566.50",
    "note": "التسليم صباح يوم الأحد.",
    "verification_url": "https://example.com/verify/DN-0001"
  }
}
```

To run it, save it as `note.json` and send it.

```bash
http_status=$(curl --silent --show-error --max-time 100 \
  --output response.tmp --write-out '%{http_code}' \
  "$MISTARA_URL/api/v1/documents" \
  --header "Authorization: Bearer $MISTARA_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @note.json)

if [ "$http_status" = "200" ]; then
  mv response.tmp note.pdf
else
  echo "Request failed with status $http_status"
  cat response.tmp
  rm -f response.tmp
fi
```
