# XLA

**XLA** is the native cryptocurrency of the XLA Ledger. All [accounts](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Accounts) in the XLA Ledger can send XLA among one another and must hold a minimum amount of XLA as a [reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves). XLA can be sent directly from any XLA Ledger address to any other, without needing a gateway or liquidity provider. This helps make XLA a convenient bridge currency.

XLA also serves as a protective measure against spamming the network. All XLA Ledger addresses need a small amount of XLA to offset the costs of maintaining the XLA Ledger. The transaction cost and [reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) are neutral fees denominated in XLA and not paid to any party. In the ledger's data format, XLA is stored in AccountRoot objects.


## XLA Properties

The very first ledger contained 5 billion XLA, and no new XLA can be created. XLA can be destroyed by transaction costs or lost by sending it to addresses for which no one holds a key, so XLA is slightly [deflationary](https://en.wikipedia.org/wiki/Deflation) by nature. No need to worry about running out.

In technical contexts, XLA is measured precisely to the nearest 0.000001 XLA, called a "drop" of XLA. The `ripple-alpha-core` APIs require all XLA amounts to be specified in drops of XLA. For example, 1 XLA is represented as `1000000` drops.