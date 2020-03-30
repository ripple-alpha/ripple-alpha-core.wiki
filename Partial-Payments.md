# Partial Payments

In the default case, the `Amount` field of a Payment transaction in the XLA Ledger specifies the exact amount to deliver, after charging for exchange rates and `transfer fees`. The "Partial Payment" flag ([**tfPartialPayment**](#partial-flag)) allows a payment to succeed by reducing the amount received instead of increasing the amount sent. Partial payments are useful for returning payments without incurring additional costs to oneself.


The amount of XLA used for the _transaction cost_ is always deducted from the sender’s account, regardless of the type of transaction.

Partial payments can be used to exploit naive integrations with the XLA Ledger to steal money from exchanges and gateways. The [Partial Payments Exploit](#partial-payments-exploit) section of this document describes how this exploit works and how you can avoid it.

**We don't support it.**

## Semantics

### The `delivered_amount` Field

You can find the `delivered_amount` field in the following places:

| API | Method | Field |
|-----|--------|-------|
| JSON-RPC / WebSocket | account_tx method | `result.transactions` array members' `meta.delivered_amount` |
| JSON-RPC / WebSocket | tx method | `result.meta.delivered_amount` |
| JSON-RPC / WebSocket | transaction_entry method | `result.metadata.delivered_amount` |
| JSON-RPC / WebSocket | ledger method (with transactions expanded) | `result.ledger.transactions` array members' `metaData.delivered_amount` |
| WebSocket | Transaction subscriptions | Subscription messages' `meta.delivered_amount`  |
| [RippleAlphaAPI] | `getTransaction` method | `outcome.deliveredAmount` |
| [RippleAlphaAPI] | `getTransactions` method | array members' `outcome.deliveredAmount` |

## Partial Payments Exploit

If a financial institution's integration with the XLA Ledger assumes that the `Amount` field of a Payment is always the full amount delivered, malicious actors may be able to exploit that assumption to steal money from the institution. This exploit can be used against gateways, exchanges, or merchants as long as those institutions' software does not process partial payments correctly.

**The correct way to process incoming Payment transactions is to use [the `delivered_amount` metadata field](#the-delivered_amount-field),** not the `Amount` field. This way, an institution is never mistaken about how much it _actually_ received.


### Exploit Scenario Steps

To exploit a vulnerable financial institution, a malicious actor does something like this:

1. The malicious actor sends a Payment transaction to the institution. This transaction has a large `Amount` field and has the **tfPartialPayment** flag enabled.
2. The partial payment succeeds (result code `tesSUCCESS`) but actually delivers a very small amount of the currency specified.
3. The vulnerable institution reads the transaction's `Amount` field without looking at the `Flags` field or `delivered_amount` metadata field.
4. The vulnerable institution credits the malicious actor in an external system, such as the institution's own ledger, for the full `Amount`, despite only receiving a much smaller `delivered_amount` in the XLA Ledger.
5. The malicious actor withdraws as much of the balance as possible to another system before the vulnerable institution notices the discrepancy.
    - Malicious actors usually prefer to convert the balance to another crypto-currency such as Bitcoin, because blockchain transactions are usually irreversible. With a withdrawal to a fiat currency system, the financial institution may be able to reverse or cancel the transaction several days after it initially executes.
    - In the case of an exchange, the malicious actor can also withdraw an XLA balance directly back into the XLA Ledger.

In the case of a merchant, the order of operations is slightly different, but the concept is the same:

1. The malicious actor requests to buy a large amount of goods or services.
2. The vulnerable merchant invoices the malicious actor for the price of those goods and services.
3. The malicious actor sends a Payment transaction to the merchant. This transaction has a large `Amount` field and has the **tfPartialPayment** flag enabled.
4. The partial payment succeeds (result code `tesSUCCESS`) but delivers only a very small amount of the currency specified.
5. The vulnerable merchant reads the transaction's `Amount` field without looking at the `Flags` field or `delivered_amount` metadata field.
6. The vulnerable merchant treats the invoice as paid and provides the goods or services to the malicious actor, despite only receiving a much smaller `delivered_amount` in the XLA Ledger.
7. The malicious actor uses, resells, or absconds with the goods and services before the merchant notices the discrepancy.

### Further Mitigations

Using [the `delivered_amount` field](#the-delivered_amount-field) when processing incoming transactions is enough to avoid this exploit. Still, additional proactive business practices can also avoid or mitigate the likelihood of this and similar exploits. For example:

- Add additional sanity checks to your business logic for processing withdrawals. Never process a withdrawal if the total balance you hold in the XLA Ledger does not match your expected assets and obligations.
- Follow "Know Your Customer" guidelines and strictly verify your customers' identities. You may be able to recognize and block malicious users in advance, or pursue legal action against a malicious actor who exploits your system.

## Partial Flag

Transactions of the Payment type support additional values in the `Flags` field, as follows:

| Flag Name        | Hex Value  | Decimal Value | Description                  |
|:-----------------|:-----------|:--------------|:-----------------------------|
| tfPartialPayment | 0x00020000 | 131072        | If the specified `Amount` cannot be sent without spending more than `SendMax`, reduce the received amount instead of failing outright. |
