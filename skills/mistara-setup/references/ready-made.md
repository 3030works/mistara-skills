# Ready-made templates

Eight designs are ready to use. Send the name of a design, a language and your data.

```json
{ "template": "invoice", "language": "ar", "data": {} }
```

| `template`       | Page          |
| ---------------- | ------------- |
| `certificate`    | A4, landscape |
| `contract`       | A4            |
| `invoice`        | A4            |
| `payslip`        | A4            |
| `quotation`      | A4            |
| `receipt`        | A5            |
| `sales-report`   | A4            |
| `shipping-label` | 100 × 150 mm  |

| `language`  | Layout                            |
| ----------- | --------------------------------- |
| `ar`        | Arabic, right to left             |
| `en`        | English, left to right            |
| `bilingual` | Arabic and English, right to left |

The design sets the labels. Your data prints as you send it, so send English values for `en`.

## Rules for data

- A required field that is absent, `null`, blank or an empty list rejects the request. The error names the field.
- An optional field can be left out. The line or table that shows it then disappears.
- Extra fields are ignored.
- **text** fields take a string or a number. A number prints as you write it, so `1.10` stays `1.10`.
- **date** fields take a string such as `"2026-12-23"`. It prints as `23/12/2026`.
- **money** fields take a string such as `"1710.00"`, with no commas. It prints as `EGP 1,710.00`.
- Mistara never calculates. Send every line amount, total and tax yourself.

## Currency

`currency` is a three-letter code in capitals, such as `EGP`. It is needed by every design that shows money.

The invoice, quotation and receipt write an amount in Arabic words in `ar` and `bilingual`, and so does the payslip when `net_salary_in_words` is sent. These words work only with `EGP`, `SAR`, `AED`, `KWD`, `BHD`, `OMR`, `QAR`, `JOD`, `USD` and `EUR`. With any other currency the request is rejected with `422` `invalid_data`.

## Logo

To print a logo, set `has_logo` to `true` and send the image as `assets.logo`. It must be a PNG or JPEG file written as base64. `has_logo` goes in `seller` for the invoice, in `centre` for the certificate, and in `company` for the quotation, receipt, payslip and sales report. The contract and the shipping label print no logo.

```json
{
  "template": "receipt",
  "language": "ar",
  "data": { "company": { "name": "شركة المثال", "has_logo": true } },
  "assets": { "logo": "iVBORw0KGgo…" }
}
```

The example is shortened. A full request needs all the required fields.

## Certificate

| Field                               | Type                       | Required             |
| ----------------------------------- | -------------------------- | -------------------- |
| `centre.name`                       | text                       | yes                  |
| `centre.name_en`                    | text                       | `bilingual` only     |
| `centre.license_number`             | text                       | no                   |
| `centre.has_logo`                   | `true` or `false`          | no                   |
| `trainee.name`                      | text                       | yes                  |
| `trainee.name_en`                   | text                       | `bilingual` only     |
| `trainee.national_id`               | text                       | no                   |
| `programme`                         | text                       | yes                  |
| `programme_en`                      | text                       | `bilingual` only     |
| `level`                             | text                       | no                   |
| `level_en`                          | text                       | no, `bilingual` only |
| `hours`                             | text                       | yes                  |
| `starts_on`, `ends_on`, `issued_on` | date                       | yes                  |
| `number`                            | text                       | yes                  |
| `director`                          | text                       | yes                  |
| `director_en`                       | text                       | `bilingual` only     |
| `verification_url`                  | text, printed as a QR code | no                   |

```json
{
  "template": "certificate",
  "language": "bilingual",
  "data": {
    "number": "CERT-0001",
    "issued_on": "2026-12-20",
    "starts_on": "2026-10-04",
    "ends_on": "2026-12-15",
    "hours": 60,
    "centre": {
      "name": "أكاديمية المثال",
      "name_en": "Sample Academy",
      "license_number": "000"
    },
    "trainee": {
      "name": "متدربة تجريبية",
      "name_en": "Sample Trainee",
      "national_id": "00000000000000"
    },
    "programme": "تطوير واجهات الويب",
    "programme_en": "Web interface development",
    "level": "المتوسط",
    "level_en": "Intermediate",
    "director": "مدير تجريبي",
    "director_en": "Sample Director",
    "verification_url": "https://example.com/verify/CERT-0001"
  }
}
```

## Contract

| Field                                                                          | Type          | Required         |
| ------------------------------------------------------------------------------ | ------------- | ---------------- |
| `number`                                                                       | text          | yes              |
| `day`                                                                          | text          | yes              |
| `signed_on`, `starts_on`, `ends_on`                                            | date          | yes              |
| `first.name`, `first.address`, `first.representative`, `first.register_number` | text          | yes              |
| `second.name`, `second.address`, `second.national_id`                          | text          | yes              |
| `services`, `term`, `payment_terms`, `court`                                   | text          | yes              |
| `fee`                                                                          | money         | yes              |
| `currency`                                                                     | currency code | yes              |
| `first.name_en`, `first.address_en`, `first.representative_en`                 | text          | `bilingual` only |
| `second.name_en`, `second.address_en`                                          | text          | `bilingual` only |
| `day_en`, `services_en`, `term_en`, `payment_terms_en`, `court_en`             | text          | `bilingual` only |

```json
{
  "template": "contract",
  "language": "bilingual",
  "data": {
    "number": "C-0001",
    "day": "الثلاثاء",
    "day_en": "Tuesday",
    "signed_on": "2026-12-22",
    "starts_on": "2027-01-01",
    "ends_on": "2027-12-31",
    "currency": "EGP",
    "fee": "6000.00",
    "first": {
      "name": "شركة المثال للتوريدات",
      "name_en": "Sample Supplies",
      "address": "1 شارع المثال، القاهرة",
      "address_en": "1 Example Street, Cairo",
      "representative": "مدير تجريبي",
      "representative_en": "Sample Manager",
      "register_number": "00001"
    },
    "second": {
      "name": "عميل تجريبي",
      "name_en": "Sample Client",
      "address": "2 شارع المثال، الجيزة",
      "address_en": "2 Example Street, Giza",
      "national_id": "00000000000000"
    },
    "services": "استضافة موقع الشركة وصيانته.",
    "services_en": "hosting and maintenance of the company website.",
    "term": "سنة ميلادية واحدة",
    "term_en": "one calendar year",
    "payment_terms": "خلال 10 أيام من استلام الفاتورة.",
    "payment_terms_en": "within 10 days of receiving the invoice.",
    "court": "محكمة القاهرة الاقتصادية",
    "court_en": "Cairo Economic Court"
  }
}
```

## Invoice

| Field                                                                | Type                                  | Required                  |
| -------------------------------------------------------------------- | ------------------------------------- | ------------------------- |
| `number`                                                             | text                                  | yes                       |
| `issued_on`                                                          | date                                  | yes                       |
| `currency`                                                           | currency code                         | yes                       |
| `seller.name`, `seller.tax_id`                                       | text                                  | yes                       |
| `seller.register_number`, `seller.register_office`, `seller.address` | text                                  | no                        |
| `seller.has_logo`                                                    | `true` or `false`                     | no                        |
| `customer.name`                                                      | text                                  | yes                       |
| `customer.tax_id`, `customer.address`                                | text                                  | no                        |
| `items`                                                              | list, at least one row                | yes                       |
| `items[].name`, `items[].quantity`                                   | text                                  | yes                       |
| `items[].unit_price`, `items[].amount`                               | money                                 | yes                       |
| `subtotal`, `vat`, `total`                                           | money                                 | yes                       |
| `vat_rate`                                                           | text, such as `"14%"`                 | yes                       |
| `discount`                                                           | money                                 | no                        |
| `status`                                                             | text. `"paid"` shows the payment date | no                        |
| `paid_on`                                                            | date                                  | when `status` is `"paid"` |
| `verification_url`                                                   | text, printed as a QR code            | no                        |

In `ar` and `bilingual`, `total` is also written in Arabic words.

```json
{
  "template": "invoice",
  "language": "ar",
  "data": {
    "number": "INV-0001",
    "issued_on": "2026-12-23",
    "currency": "EGP",
    "seller": { "name": "شركة المثال للتوريدات", "tax_id": "000-000-001" },
    "customer": {
      "name": "مكتبة المثال",
      "tax_id": "000-000-002",
      "address": "2 شارع المثال، الجيزة"
    },
    "items": [
      {
        "name": "حبر طابعة",
        "quantity": 1,
        "unit_price": "125.50",
        "amount": "125.50"
      },
      {
        "name": "خدمة صيانة",
        "quantity": 2,
        "unit_price": "136.25",
        "amount": "272.50"
      }
    ],
    "subtotal": "398.00",
    "discount": "39.80",
    "vat_rate": "14%",
    "vat": "50.15",
    "total": "408.35",
    "verification_url": "https://example.com/verify/INV-0001"
  }
}
```

## Payslip

| Field                                                                  | Type                                                                                                           | Required                  |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `period`                                                               | text                                                                                                           | yes                       |
| `paid_on`                                                              | date                                                                                                           | yes                       |
| `currency`                                                             | currency code                                                                                                  | yes                       |
| `company.name`                                                         | text                                                                                                           | yes                       |
| `company.tax_id`, `company.register_number`, `company.register_office` | text                                                                                                           | no                        |
| `company.has_logo`                                                     | `true` or `false`                                                                                              | no                        |
| `employee.name`, `employee.job_title`, `employee.id`                   | text                                                                                                           | yes                       |
| `employee.insurance_number`                                            | text                                                                                                           | no                        |
| `earnings`                                                             | list, at least one row                                                                                         | yes                       |
| `earnings[].name`                                                      | text                                                                                                           | yes                       |
| `earnings[].amount`                                                    | money                                                                                                          | yes                       |
| `total_earnings`, `net_salary`                                         | money                                                                                                          | yes                       |
| `deductions`                                                           | list of `name` and `amount`                                                                                    | no                        |
| `total_deductions`                                                     | money                                                                                                          | when `deductions` is sent |
| `net_salary_in_words`                                                  | money, the same value as `net_salary`. Mistara writes it in words in `ar` and `bilingual`, and `en` ignores it | no                        |

```json
{
  "template": "payslip",
  "language": "ar",
  "data": {
    "period": "ديسمبر 2026",
    "paid_on": "2026-12-28",
    "currency": "EGP",
    "company": { "name": "شركة المثال للتوريدات" },
    "employee": {
      "name": "موظفة تجريبية",
      "job_title": "محاسبة",
      "id": "1024"
    },
    "earnings": [
      { "name": "الراتب الأساسي", "amount": "18000.00" },
      { "name": "بدل انتقال", "amount": "1500.00" }
    ],
    "total_earnings": "19500.00",
    "deductions": [{ "name": "التأمينات الاجتماعية", "amount": "1980.00" }],
    "total_deductions": "1980.00",
    "net_salary": "17520.00",
    "net_salary_in_words": "17520.00"
  }
}
```

## Quotation

| Field                                                                  | Type                   | Required |
| ---------------------------------------------------------------------- | ---------------------- | -------- |
| `number`                                                               | text                   | yes      |
| `issued_on`, `valid_until`                                             | date                   | yes      |
| `currency`                                                             | currency code          | yes      |
| `company.name`                                                         | text                   | yes      |
| `company.tax_id`, `company.register_number`, `company.register_office` | text                   | no       |
| `company.has_logo`                                                     | `true` or `false`      | no       |
| `customer.name`                                                        | text                   | yes      |
| `customer.contact`                                                     | text                   | no       |
| `scope`, `terms`                                                       | text                   | no       |
| `items`                                                                | list, at least one row | yes      |
| `items[].name`, `items[].quantity`                                     | text                   | yes      |
| `items[].unit_price`, `items[].amount`                                 | money                  | yes      |
| `subtotal`, `vat`, `total`                                             | money                  | yes      |
| `vat_rate`                                                             | text                   | yes      |
| `discount`                                                             | money                  | no       |

In `ar` and `bilingual`, `total` is also written in Arabic words.

```json
{
  "template": "quotation",
  "language": "ar",
  "data": {
    "number": "Q-0001",
    "issued_on": "2026-12-23",
    "valid_until": "2027-01-15",
    "currency": "EGP",
    "company": { "name": "شركة المثال للتوريدات" },
    "customer": { "name": "شركة المثال للمقاولات", "contact": "مسؤول تجريبي" },
    "scope": "توريد وتركيب شبكة داخلية.",
    "items": [
      {
        "name": "كابينة شبكة",
        "quantity": 1,
        "unit_price": "6500.00",
        "amount": "6500.00"
      },
      {
        "name": "نقطة شبكة",
        "quantity": 24,
        "unit_price": "450.00",
        "amount": "10800.00"
      }
    ],
    "subtotal": "17300.00",
    "vat_rate": "14%",
    "vat": "2422.00",
    "total": "19722.00",
    "terms": "50% مقدم والباقي عند التسليم."
  }
}
```

## Receipt

| Field                                                                  | Type              | Required |
| ---------------------------------------------------------------------- | ----------------- | -------- |
| `number`                                                               | text              | yes      |
| `issued_on`                                                            | date              | yes      |
| `currency`                                                             | currency code     | yes      |
| `company.name`                                                         | text              | yes      |
| `company.tax_id`, `company.register_number`, `company.register_office` | text              | no       |
| `company.has_logo`                                                     | `true` or `false` | no       |
| `payer`, `purpose`, `payment_method`                                   | text              | yes      |
| `amount`                                                               | money             | yes      |
| `cheque_number`, `bank`                                                | text              | no       |

In `ar` and `bilingual`, `amount` is also written in Arabic words.

```json
{
  "template": "receipt",
  "language": "ar",
  "data": {
    "number": "R-0001",
    "issued_on": "2026-12-23",
    "currency": "EGP",
    "company": { "name": "شركة المثال للتوريدات" },
    "payer": "عميل تجريبي",
    "amount": "2500.00",
    "purpose": "دفعة مقدمة من عقد صيانة",
    "payment_method": "شيك",
    "cheque_number": "000123",
    "bank": "بنك المثال"
  }
}
```

## Sales report

| Field                                                                  | Type                   | Required |
| ---------------------------------------------------------------------- | ---------------------- | -------- |
| `period`, `prepared_by`                                                | text                   | yes      |
| `issued_on`                                                            | date                   | yes      |
| `currency`                                                             | currency code          | yes      |
| `company.name`                                                         | text                   | yes      |
| `company.tax_id`, `company.register_number`, `company.register_office` | text                   | no       |
| `company.has_logo`                                                     | `true` or `false`      | no       |
| `orders`                                                               | text                   | yes      |
| `net_sales`                                                            | money                  | yes      |
| `months`                                                               | list, at least one row | yes      |
| `months[].name`, `months[].orders`                                     | text                   | yes      |
| `months[].net_sales`                                                   | money                  | yes      |
| `branches`                                                             | list, at least one row | yes      |
| `branches[].name`, `branches[].orders`, `branches[].growth`            | text                   | yes      |
| `branches[].net_sales`                                                 | money                  | yes      |

```json
{
  "template": "sales-report",
  "language": "ar",
  "data": {
    "period": "الربع الرابع من 2026",
    "prepared_by": "محلل تجريبي",
    "issued_on": "2026-12-31",
    "currency": "EGP",
    "company": { "name": "شركة المثال للتوريدات" },
    "orders": "4,810",
    "net_sales": "2314000.00",
    "months": [
      { "name": "أكتوبر", "orders": "1,480", "net_sales": "712000.00" },
      { "name": "نوفمبر", "orders": "1,620", "net_sales": "779000.00" },
      { "name": "ديسمبر", "orders": "1,710", "net_sales": "823000.00" }
    ],
    "branches": [
      {
        "name": "القاهرة",
        "orders": "2,930",
        "net_sales": "1409000.00",
        "growth": "12%"
      },
      {
        "name": "طنطا",
        "orders": "1,880",
        "net_sales": "905000.00",
        "growth": "-3%"
      }
    ]
  }
}
```

## Shipping label

| Field                                                                                               | Type                                                                                      | Required                  |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------- |
| `courier`, `route`                                                                                  | text                                                                                      | yes                       |
| `tracking_number`                                                                                   | text, also printed as a barcode. English letters, digits and symbols, up to 80 characters | yes                       |
| `recipient.name`, `recipient.address`, `recipient.area`, `recipient.governorate`, `recipient.phone` | text                                                                                      | yes                       |
| `sender.name`, `sender.phone`                                                                       | text                                                                                      | yes                       |
| `contents`, `pieces`, `weight`                                                                      | text                                                                                      | yes                       |
| `cod_amount`                                                                                        | money                                                                                     | no                        |
| `currency`                                                                                          | currency code                                                                             | when `cod_amount` is sent |
| `notes`                                                                                             | text                                                                                      | no                        |

```json
{
  "template": "shipping-label",
  "language": "ar",
  "data": {
    "courier": "شركة المثال للشحن",
    "route": "CAI - ALX",
    "tracking_number": "TRK000000001",
    "currency": "EGP",
    "cod_amount": "450.00",
    "recipient": {
      "name": "مستلم تجريبي",
      "address": "12 شارع المثال، الدور 3",
      "area": "محطة الرمل",
      "governorate": "الإسكندرية",
      "phone": "+20 100 000 0000"
    },
    "sender": { "name": "متجر المثال", "phone": "+20 100 000 0001" },
    "contents": "ملابس",
    "pieces": 1,
    "weight": "1.5",
    "notes": "الاتصال قبل التسليم"
  }
}
```
