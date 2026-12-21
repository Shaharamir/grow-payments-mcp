---
title: "Overview"
slug: refund-overview
type: basic
section: reference
source_url: https://developers.grow.business/reference/refund-overview
---

# Overview

## Refund Process

Businesses can manage refunds for completed payments directly within the Grow system  
It enables issuing full or partial refunds after a transaction, helping handle order cancellations or customer reimbursements quickly and efficiently.

By using this process, businesses gain better control over cash flow, customer experience, and refund operations, with real-time status updates and secure execution.  
This makes refund management more streamlined, consistent, and aligned with payment compliance requirements.

### Refund overview:

In the event of order cancellation or any need to reimburse a customer after a successful transaction, you can initiate a refund. Please note the following guidelines for an effective refund process:

> 📘
>
> ### When to Use Refund:
>
> ● Refund transactions can only be processed for transactions that have been previously charged.  
> ● Refunds are applicable when you need to return the entire amount charged.

If you want to refund money on the **same day** transaction has been made, that action won't be a *refund* but it will be a *cancellation* (i.e. in this situation you will not be able to refund a **partial** amount of the transaction, you can only cancel the **whole transaction**).

> 🚧
>
> ### Important Note:
>
> ● Refunding direct debit transactions is handled separately for each payment. You must provide the transactionId and paymentSum for a single payment, and multiple payments cannot be refunded simultaneously.  
> ● No invoice is generated for a refund.  
> ● Refunds can also be managed through the back-office system.

**Please note:** There is no Invoice for a refund.

Refund Limitations:  
● Refunds are not possible if there is no balance in the account.  
● Balances are managed between 1-30 days.  
● Refunds can be processed up to the transaction amount.  
● A maximum of 2 refunds can be made through the API.  
● For the third refund, please contact customer service.

Ensure a smooth and compliant refund process by adhering to these guidelines. If you have further inquiries or need assistance, feel free to explore our Backoffice system or reach out to our customer service team.

## Steps in order

1. [Refund Transaction](https://developers.grow.business/reference/refund-transaction)
2. [Cancel Bit Transaction](https://developers.grow.business/reference/cancel-bit-transaction)
3. [Response](https://developers.grow.business/reference/response)
