---
title: Callback URLs
deprecated: false
hidden: false
metadata:
  robots: index
---
Callback URLs are there to inform you about important events happening on our system.

An optional additional `callback_url` property is accepted for the following endpoints:

- [Add business item](ref:post_items) (**POST**)
- <Anchor target="_blank" href="ref:post_sales">Add sale</Anchor> (**POST**)
- <Anchor target="_blank" href="ref:post_sales-with-items">Add sale with item information</Anchor> (**POST**)
- <Anchor target="_blank" href="https://ke.docs.digitax.tech/reference/post_credit-notes-express">Add express credit note</Anchor> (**POST**)
- <Anchor target="_blank" href="https://ke.docs.digitax.tech/reference/post_credit-notes-with-barcode">Add credit note with item bar codes</Anchor> (**POST**)
- <Anchor target="_blank" href="https://ke.docs.digitax.tech/reference/post_credit-notes">Add credit note</Anchor> (**POST**)

<Callout icon="far fa-circle-info" theme="info">
  ### Attempts

  - Signed callbacks get up to 3 attempts, including when the receiver (your system) answers "401 Unauthorized" (HTTP client error response status code). Learn how DigiTax signs callbacks below.
  - Unsigned callbacks get one attempt.
</Callout>

## Scenarios

We send the following callbacks:

1. When an item has been synced to eTIMS, we send a POST request to the provided `callback_url`. The request body contains a `data` object with details about the synced item, and an `event` property with the value `item.sync`.
2. When a sale/ credit note has been synced to eTIMS, we also send a POST request to the `callback_url`. The request body contains a `data` object with details about the synced sale/ credit note, and an `event` property with the value `sale.sync`.

## Structure and examples

1. When an item has been synced to eTIMS
   ```json
   {
     "data": {
       "item_class_code": "70101500",
       "item_type_code": "1",
       "item_name": "Water bottle",
       "origin_nation_code": "UG",
       "package_unit_code": "BA",
       "quantity_unit_code": "BG",
       "tax_type_code": "B",
       "default_unit_price": 900,
       "id": "<ITEM_ID>",
       "etims_item_code": "<eTIMS_ID>",
       "is_stock_item": true,
       "running_balance": 0
     },
     "event": "item.sync"
   }
   ```
2. When a sale/ credit note has been synced to eTIMS
   ```json
   {
     "data": {
       "date": "01/02/2024",
       "time": "07:45:34 pm",
       "trader_invoice_number": "ACC-SINV-2022-00015",
       "original_invoice_number": "720001",
       "digitax_id": "<SALE_ID>",
       "serial_number": "<SERIAL_NUMBER>",
       "receipt_number": "17",
       "internal_data": "<INTERNAL_DATA>",
       "receipt_signature": "FGUWWXNHSOSKVDCI",
       "etims_url": "https://etims-sbx.kra.go.ke/common/link/etims/receipt/indexEtimsReceiptData?Data=P000000001G02FGUWWXNHSOSKVDCI",
       "sale_detail_url": "http://localhost:8080/sales/cls3g6np300028cegs6o8qw98",
       "customer_pin": "A123456789Z",
       "customer_name": "Test Customer",
       "queue_status": "completed",
       "invoice_number": "720005",
       "sales_tax_summary": {
         "taxable_amount_a": 0,
         "taxable_amount_b": -4655.17,
         "taxable_amount_c": 0,
         "taxable_amount_d": 0,
         "taxable_amount_e": 0,
         "tax_rate_a": 0,
         "tax_rate_b": -16,
         "tax_rate_c": 0,
         "tax_rate_d": 0,
         "tax_rate_e": -8,
         "tax_amount_a": 0,
         "tax_amount_b": -744.83,
         "tax_amount_c": 0,
         "tax_amount_d": 0,
         "tax_amount_e": 0
       }
     },
     "event": "sale.sync"
   }
   ```

## Signed callbacks

Signatures follow the <Anchor target="_blank" href="https://www.standardwebhooks.com/">Standard Webhooks spec</Anchor>. A callback is signed only if the business has generated a webhook secret, under "Integrations -> Webhook secret" in the dashboard. Without one, callbacks go out unsigned.

In your business, on the DigiTax dashboard, go to Integrations and click on "Webhook secret" then "Generate".


<Image src="https://files.readme.io/d2aea7fdb2a506d7df3716ef84e5e614ee5435511ce46f5a645a4ffe7e11f4dd-Screenshot_20261113-1223132x.png" align="center" caption="Generating a webhook secret" />



<Image src="https://files.readme.io/c8976fd45a8537183b59871770f551a44042a66e0ae2978aea2efdfc5d37e5dd-Screenshot_20261113-1223182x.png" align="center" caption="You can hide, copy, or &quot;Deactivate&quot; the key" />


### How DigiTax signs callbacks

- Header: three headers are sent together:
  - `webhook-id`: a unique message ID
  - `webhook-timestamp`: Unix time in seconds
  - `webhook-signature`: the signature, in the form `v1,<base64>`
- Method: `HMAC-SHA256`, following the Standard Webhooks (Svix) format.
- What is signed: the body plus the ID and timestamp, not the raw body alone. The exact string is `{webhook-id}.{webhook-timestamp}.{raw body}`.
Key: the secret looks like `whsec_<base64>`. Remove the `whsec_` prefix and base64-decode the rest; those bytes are the HMAC key. Compare the result against the part of the header after `v1,`.

Example (made-up secret, values checked):

```text
secret:            whsec_ZX•••••••••••••••••••••••••••••••••••••••••=
webhook-id:        48213
webhook-timestamp: 1763200000
body:              {"data":{"digitax_id":"sale_123","queue_status":"completed"},"event":"sale.sync"}

signed string:     48213.1763200000.{"data":{"digitax_id":"sale_123","queue_status":"completed"},"event":"sale.sync"}
webhook-signature: v1,8LY3HzD+6WRaikpIFLe2kp/CdP+ZzrfPTlIPOdFWtcI=
```

The receiver must use the raw body bytes, not re-serialised JSON. Any Standard Webhooks or Svix library will verify it: `new Webhook(secret).verify(rawBody, headers)`.

You should reject timestamps more than about 5 minutes old!

Remember, signing callbacks is opt-in.