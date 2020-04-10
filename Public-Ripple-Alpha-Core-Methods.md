# Public ripple-alpha-core Methods

Communicate directly with a `ripple-alpha-core` server using the following public API methods. Public methods are not necessarily meant for the general public, but they are used by any client attached to the server. Think of public methods as being for members or customers of the organization running the server.


## Account Methods

An account in the XRP Ledger represents a holder of XRP and a sender of transactions. Use these methods to work with account info.

* **[`account_info`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/account_info)** - Get basic data about an account.
* **[`account_tx`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/account_tx)** - Get info about an account's transactions.


## Ledger Methods

A ledger version contains a header, a transaction tree, and a state tree, which contain account settings, trustlines, balances, transactions, and other data. Use these methods to retrieve ledger info.

* **[`ledger`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/ledger)** - Get info about a ledger version.
* **[`ledger_closed`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/ledger_closed)** - Get the latest closed ledger version.
* **[`ledger_data`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/ledger_data)** - Get the raw contents of a ledger version.


## Transaction Methods

Transactions are the only thing that can modify the shared state of the XRP Ledger. All business on the XRP Ledger takes the form of transactions. Use these methods to work with transactions.

* **[`sign`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/sign)** - Cryptographically sign a transaction.
* **[`submit`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/submit)** - Send a transaction to the network.
* **[`tx`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/tx)** - Retrieve info about a transaction from all the ledgers on hand.
* **[`tx_history`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/tx_history)** - Retrieve info about all recent transactions.


## Subscription Methods

Use these methods to enable the server to push updates to your client when various events happen, so that you can know and react right away. _WebSocket API only._

* **[`subscribe`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/subscribe)** - Listen for updates about a particular subject.
* **[`unsubscribe`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/unsubscribe)** - Stop listening for updates about a particular subject.


## Server Info Methods

Use these methods to retrieve information about the current state of the `ripple-alpha-core` server.

* **[`fee`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/fee)** - Get information about transaction cost.
* **[`server_info`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/server_info)** - Retrieve status of the server in human-readable format.
* **[`server_state`](https://github.com/ripple-alpha/ripple-alpha-core/wiki/server_state)** - Retrieve status of the server in machine-readable format.
