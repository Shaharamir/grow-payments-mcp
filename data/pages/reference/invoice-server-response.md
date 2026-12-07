---
title: "Invoice Server Response"
slug: invoice-server-response
type: basic
section: reference
source_url: https://developers.grow.business/reference/invoice-server-response
---

# Invoice Server Response

## **Invoice Callback**

When using the [createPaymentProcess](https://developers.grow.business/reference/create-payment-process) API, you can provide the optional parameter invoiceNotifyUrl.

This parameter defines a server callback URL that will be triggered once an invoice is successfully generated for the corresponding transaction.

To enable invoice notifications, include the invoiceNotifyUrl parameter in your [createPaymentProcess](https://developers.grow.business/reference/create-payment-process) request.  
Once the invoice is generated, Grow will send a server-to-server POST request to the URL you provided.

**Example – Invoice Callback**:

JSON

```
[
  {
    "transactionId": "6111677",
    "processId": "211111",
    "invoiceNumber": "4111",
    "invoiceUrl": "https://meshulam.co.il/s/9aaa8395-1111-bd6b-2df2-2d41354814b1"
  }
]
```

For a detailed example of the API request, please see the API Request Example [Server-to-Server Callback](https://developers.grow.business/reference/server-response)
