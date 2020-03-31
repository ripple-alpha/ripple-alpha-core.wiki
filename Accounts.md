# Accounts

An "Account" in the XLA Ledger represents a holder of XLA and a sender of transactions. The core elements of an account are:

- An identifying **address**, such as `rf1BiGeXwwQoi8Z2ueFYTEXSwuJYfV2Jpn`

- An **XLA balance**. Some of this XLA is set aside for the [Reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves).
- A **sequence number**, which helps make sure any transactions this account sends are applied in the correct order and only once each. To execute a transaction, the transaction's sequence number and its sender's sequence number must match. Then, as part of applying the transaction, the account's sequence number increases by 1.
- A **history of transactions** that affected this account and its balances.
- One or more ways to authorize transactions, possibly including:
    - A master key pair intrinsic to the account. (This can be disabled but not changed.)
    - A "regular" key pair that can be rotated.
    - A signer list for multi-signing. (Stored separately from the account's core data.)

In the ledger's data tree, an account's core data is stored in the AccountRoot ledger object type. An account can also be the owner (or partial owner) of several other types of data.

### Creating Accounts

There is not a dedicated "create account" transaction. The Payment transaction automatically creates a new account if the payment sends XLA equal to or greater than the [account reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) to a mathematically-valid address that does not already have an account. This is called _funding_ an account, and creates an AccountRoot object in the ledger. No other transaction can create an account.

**Caution:** Funding an account **does not** give you any special privileges over that account. Whoever has the secret key corresponding to the account's address has full control over the account and all XLA it contains. For some addresses, it's possible that no one has the secret key, in which case the account is a [black hole](#special-addresses) and the XLA is lost forever.

The typical way to get an account in the XLA Ledger is as follows:

1. Generate a key pair from a strong source of randomness and calculate the address of that key pair. (For example, you can use the wallet_propose method to do this.)

2. Have someone who already has an account in the XLA Ledger send XLA to the address you generated.

    - For example, you can purchase XLA in a private exchange, then withdraw XLA from the exchange to the address you specified.

        **Caution:** The first time you receive XLA at your own XLA Ledger address, you must pay the [account reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) (currently 20 XLA), which locks up that amount of XLA indefinitely. In contrast, private exchanges usually hold all their customers' XLA in a few shared XLA Ledger accounts, so customers don't have to pay the reserve for individual accounts at the exchange. Before withdrawing, consider whether having your own account directly on the XLA Ledger is worth the price.

## Addresses

Any valid address can [become an account in the XLA Ledger](#creating-accounts) by being funded. You can also use an address that has not been funded to represent a regular key or a member of a signer list. Only a funded account can be the sender of a transaction.

Creating a valid address is a strictly mathematical task starting with a key pair. You can generate a key pair and calculate its address entirely offline without communicating to the XLA Ledger or any other party. The conversion from a public key to an address involves a one-way hash function, so it is possible to confirm that a public key matches an address but it is impossible to derive the public key from the address alone. (This is part of the reason why signed transactions include the public key _and_ the address of the sender.)


### Special Addresses

Some addresses have special meaning, or historical uses, in the XLA Ledger. In many cases, these are "black hole" addresses, meaning the address is not derived from a known secret key. Since it is effectively impossible to guess a secret key from only an address, any XLA possessed by black hole addresses is lost forever.

| Address                     | Name | Meaning | Black Hole? |
|-----------------------------|------|---------|-------------|
| rrrrrrrrrrrrrrrrrrrrrhoLvTp | ACCOUNT\_ZERO | An address that is the XLA Ledger's base58 encoding of the value `0`. In peer-to-peer communications, `ripple-alpha-core` uses this address as the issuer for XLA. | Yes |
| rrrrrrrrrrrrrrrrrrrrBZbvji  | ACCOUNT\_ONE | An address that is the XLA Ledger's base58 encoding of the value `1`. In the ledger, RippleState entries use this address as a placeholder for the issuer of a trust line balance. | Yes |
| rHb9CJAWyB4rj91VRWn96DkukG4bwdtyTh | The genesis account | When `ripple-alpha-core` starts a new genesis ledger from scratch (for example, in stand-alone mode), this account holds all the XLA. This address is generated from the seed value "masterpassphrase" which is hard-coded. | No |

## Transaction History

In the XLA Ledger, transaction history is tracked by a "thread" of transactions linked by a transaction's identifying hash and the ledger index. The `AccountRoot` ledger object has the identifying hash and ledger of the transaction that most recently modified it; the metadata of that transaction includes the previous state of the `AccountRoot` node, so it is possible to iterate through the history of a single account this way. This transaction history includes any transactions that modify the `AccountRoot` node directly, including:

- Transactions sent by the account, because they modify the account's `Sequence` number. These transactions also modify the account's XLA balance because of the transaction cost.
- Transactions that modified the account's XLA balance, including incoming Payment transactions and other types of transactions such as PaymentChannelClaim and EscrowFinish.

The _conceptual_ transaction history of an account also includes transactions that modified the account's owned objects and non-XLA balances. These objects are separate ledger objects, each with their own thread of transactions that affected them. If you have an account's full ledger history, you can follow it forward to find the ledger objects created or modified by it. 
