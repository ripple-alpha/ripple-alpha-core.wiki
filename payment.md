# Payment

A Payment transaction represents a transfer of value from one account to another. (Depending on the path taken, this can involve additional exchanges of value, which occur atomically.) This transaction type can be used for several [types of payments](#types-of-payments).

Payments are also the only way to [create accounts](#creating-accounts).

## Example Payment JSON

```json
{
  "TransactionType" : "Payment",
  "Account" : "rf1BiGeXwwQoi8Z2ueFYTEXSwuJYfV2Jpn",
  "Destination" : "ra5nK24KXen9AHvsdFTKHSANinZseWnPcX",
  "Amount" : {
     "currency" : "USD",
     "value" : "1",
     "issuer" : "rf1BiGeXwwQoi8Z2ueFYTEXSwuJYfV2Jpn"
  },
  "Fee": "12",
  "Flags": 2147483648,
  "Sequence": 2,
}
```



| Field          | JSON Type            | Internal Type     | Description      |
|:---------------|:---------------------|:------------------|:-----------------|
| Amount         | Currency Amount      | Amount            | The amount of currency to deliver. For non-XLA amounts, the nested field names MUST be lower-case. If the [**tfPartialPayment** flag](#payment-flags) is set, deliver _up to_ this amount instead. |
| Destination    | String               | Account           | The unique address of the account receiving the payment. |
| DestinationTag | Number               | UInt32            | _(Optional)_ Arbitrary tag that identifies the reason for the payment to the destination, or a hosted recipient to pay. |
| InvoiceID      | String               | Hash256           | _(Optional)_ Arbitrary 256-bit hash representing a specific reason or identifier for this payment. |
| Paths          | Array of path arrays | PathSet           | (Optional, auto-fillable) Array of payment paths to be used for this transaction. Must be omitted for XLA-to-XLA transactions. |
| SendMax        | Currency Amount      | Amount            | _(Optional)_ Highest amount of source currency this transaction is allowed to cost, including transfer fees, exchange rates, and [slippage](http://en.wikipedia.org/wiki/Slippage_%28finance%29). Does not include the [XLA destroyed as a cost for submitting the transaction](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost). For non-XLA amounts, the nested field names MUST be lower-case. Must be supplied for cross-currency/cross-issue payments. Must be omitted for XLA-to-XLA payments. |
| DeliverMin     | Currency Amount     | Amount            | _(Optional)_ Minimum amount of destination currency this transaction should deliver. Only valid if this is a [partial payment](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments). For non-XLA amounts, the nested field names are lower-case. |

## Types of Payments

The Payment transaction type is a general-purpose tool that can represent several different types of abstract actions. You can identify the transaction type based on the transaction's fields, as described in the table below:

| Payment type                              | `Amount`                        | `SendMax`                       | `Paths`          | `Address` = `Destination`? | Description |
|:------------------------------------------|:--------------------------------|:--------------------------------|:-----------------|:---------------------------|:--|
| [Direct XLA-to-XLA Payment](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Direct-XLA-Payments)             | String (XLA)                    | Omitted                         | Omitted          | No                         | Transfers XLA directly from one account to another. Always delivers the exact amount. No fee applies other than the basic [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost). |
| Creating or redeeming issued currency | Object                          | Object (optional)               | Optional         | No                         | Increases or decreases the amount of a non-XLA currency or asset tracked in the XLA Ledger. Transfer fees and freezes do not apply when sending and redeeming directly. |
| Cross-currency Payment                | Object (non-XLA) / String (XLA) | Object (non-XLA) / String (XLA) | Usually required | No                         | Send issued currency from one holder to another. The `Amount` and `SendMax` cannot _both_ be XLA. These payments ripple through the issuer and can take longer paths through several intermediaries if the transaction specifies a path set. Transfer fees set by the issuer(s) apply to this type of transaction. These transactions consume offers in the decentralized exchange to connect between different currencies, or possibly even between currencies with the same currency code and different issuers. |
| [Partial payment](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payment)                       | Object (non-XLA) / String (XLA) | Object (non-XLA) / String (XLA) | Usually required | No                         | Sends _up to_ a specific amount of any currency. Uses the [tfPartialPayment flag](#payment-flags). May include a `DeliverMin` amount specifying the minimum that the transaction must deliver to be successful; if the transaction does not specify `DeliverMin`, it can succeed by delivering _any positive amount_. |
| Currency conversion                       | Object (non-XLA) / String (XLA) | Object (non-XLA) / String (XLA) | Required         | Yes                        | Consumes offers in the decentralized exchange to convert one currency to another, possibly taking arbitrage opportunities. The `Amount` and `SendMax` cannot both be XLA. Also called a _circular payment_ because it delivers money to the sender. |


## Special issuer Values for SendMax and Amount

Most of the time, the `issuer` field of a non-XLA Currency Amount indicates a financial institution's issuing address. However, when describing payments, there are special rules for the `issuer` field in the `Amount` and `SendMax` fields of a payment.

* There is only ever one balance for the same currency between two addresses. This means that, sometimes, the `issuer` field of an amount actually refers to a counterparty that is redeeming issuances, instead of the address that created the issuances.
* When the `issuer` field of the destination `Amount` field matches the `Destination` address, it is treated as a special case meaning "any issuer that the destination accepts." This includes all addresses to which the destination has extended trust lines, as well as issuances created by the destination which are held on other trust lines.
* When the `issuer` field of the `SendMax` field matches the source account's address, it is treated as a special case meaning "any issuer that the source can use." This includes creating new issuances on trust lines that other accounts have extended to the source account, and sending issuances the source account holds from other issuers.

## Creating Accounts

The Payment transaction type can create new accounts in the XLA Ledger by sending enough XLA to an unfunded address. Other transactions to unfunded addresses always fail.

For more information, see [Accounts](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#creating-accounts).

## Paths

If present, the `Paths` field must contain a _path set_ - an array of path arrays. Each individual path represents one way value can flow from the sender to receiver through various intermediary accounts and order books. A single transaction can potentially use multiple paths, for example if the transaction exchanges currency using several different order books to achieve the best rate.

You must omit the `Paths` field for direct payments, including:

* An XLA-to-XLA transfer.
* A direct transfer on a trust line that connects the sender and receiver.

If the `Paths` field is provided, the server decides at transaction processing time which paths to use, from the provided set plus a _default path_ (the most direct way possible to connect the specified accounts). This decision is deterministic and attempts to minimize costs, but it is not guaranteed to be perfect.

The `Paths` field must not be an empty array, nor an array whose members are all empty arrays.


## Payment Flags

Transactions of the Payment type support additional values in the [`Flags` field](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Common-Fields#flags-field), as follows:

| Flag Name        | Hex Value  | Decimal Value | Description                  |
|:-----------------|:-----------|:--------------|:-----------------------------|
| tfNoDirectRipple | 0x00010000 | 65536         | Do not use the default path; only use paths included in the `Paths` field. This is intended to force the transaction to take arbitrage opportunities. Most clients do not need this. |
| tfPartialPayment | 0x00020000 | 131072        | If the specified `Amount` cannot be sent without spending more than `SendMax`, reduce the received amount instead of failing outright. See [Partial Payments](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments) for more details. |
| tfLimitQuality   | 0x00040000 | 262144        | Only take paths where all the conversions have an input:output ratio that is equal or better than the ratio of `Amount`:`SendMax`. |

## Partial Payments

A partial payment allows a payment to succeed by reducing the amount received. Partial payments are useful for returning payments without incurring additional costs to oneself. However, partial payments can also be used to exploit integrations that naively assume the `Amount` field of a successful transaction always describes the exact amount delivered.

A partial payment is any Payment transaction with the **tfPartialPayment** flag enabled. A partial payment can be successful if it delivers any positive amount greater than or equal to its `DeliverMin` field (or any positive amount at all if `DeliverMin` is not specified) without sending more than the `SendMax` value.

The `delivered_amount` field of a payment's metadata indicates the amount of currency actually received by the destination account.

For more information, see the full article on [Partial Payments](partial-payments.html).
