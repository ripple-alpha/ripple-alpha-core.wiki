# Direct XLA Payments

The basis of any financial system is _transferring value_: or, in one word, payments. The simplest type of payment in the XLA Ledger is a direct XLA-to-XLA payment, which transfers XLA directly from one account in the XLA Ledger to another.

## About Direct XLA-to-XLA Payments

Generally, any address in the XLA Ledger can send XLA directly to any other address. The address on the receiving side is often called the _destination address_, and the address on the sending side is called the _source address_. To send XLA directly, the sender uses a Payment transaction, which can be as concise as the following:

```json
{
  "TransactionType": "Payment",
  "Account": "rf1BiGeXwwQoi8Z2ueFYTEXSwuJYfV2Jpn",
  "Destination": "ra5nK24KXen9AHvsdFTKHSANinZseWnPcX",
  "Amount": "13000000"
}
```

These transaction instructions mean: Send a payment from rf1Bi... to ra5nK... delivering exactly 13 XLA. If the transaction is successfully processed, it does exactly that. Since it usually takes about 4 seconds for each new ledger version to become validated, a successful transaction can be created, submitted, executed, and have a final outcome in 8 seconds or less, even if gets queued for the ledger version after the current in-progress one.


## Funding Accounts

Any mathematically-valid address can receive a payment, even if the XLA Ledger has no record of that address existing beforehand, as long as the payment delivers enough XLA to meet the minimum [account reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves). If the payment would not deliver enough XLA, it fails.

For more information, see [Accounts](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#creating-accounts).


## Address Reuse

In the XLA Ledger, addresses where you can receive payments are permanent, and have a non-trivial [reserve requirement](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) of XLA that they cannot spend. This means that, contrary to some other blockchain systems, it is not a good idea to use a different, disposable address for every transaction. The best practice for the XLA Ledger is to reuse the same address for multiple transactions. If you use the address regularly (especially if it's managed by an internet-connected service), you should set a [regular key](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Cryptographic-Keys) and proactively change keys on a regular basis to reduce the risk of a key compromise.

As a sender, it is best not to assume that your intended recipient is using the same address from the last time you sent them a payment. Inevitably, sometimes security compromises happen and a person or business has to change addresses. Before sending money, you should ask the recipient for their current receiving address, so you don't accidentally send money to a malicious user who has taken control of a compromised old address.


## How Direct XLA Payments Are Processed

From a relatively high level, the XLA Ledger's transaction processing engine applies a direct XLA payment as follows:

1. It validates the parameters of the Payment transaction. If the transaction is structured to send and deliver XLA, the transaction processing engine recognizes it as a direct XLA-to-XLA payment. Validation checks include:

    - Checking that all fields are formatted correctly. For example, for direct XLA payments, the `Amount` field must be drops of XLA.
    - Checking that the sending address is a funded [account](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts#creating-accounts) in the XLA Ledger.
    - Checking that all provided signatures are valid for the sending address.
    - Confirming that the destination address is different than the sender address. (It is not sufficient to send to the same address with a different _destination tag_.)
    - Confirming that the sender has a high enough XLA balance to send the payment.

    If any check fails, the payment fails.

2. It checks whether the receiving address is a funded account.

    - If the receiving address is funded, it checks whether the receiving address has any limitations on receiving payments, such as DepositAuth or RequireDest. If the payment does not meet any such limitations, the payment fails.
    - If the receiving address is not funded, it checks whether the payment would deliver enough XLA to meet the minimum [account reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves). If not, the payment fails.

3. It debits the sending account by an amount of XLA specified by the `Amount` field plus the XLA to be destroyed for the [transaction cost](transaction-cost.html) and credits the receiving account for the same amount.

    If necessary, it creates a new account (AccountRoot object) for the receiving address. The new account's starting balance is equal to the `Amount` of the payment.

    The engine adds a `delivered_amount` field to the transaction's metadata to indicate how much was delivered. You should always use `delivered_amount`, **not** the `Amount` field, to avoid being tricked about how much XLA you received. (Cross-currency "Partial Payments" can deliver less XLA than stated in the `Amount` field.) For more information, see [Partial Payments](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Partial-Payments).

