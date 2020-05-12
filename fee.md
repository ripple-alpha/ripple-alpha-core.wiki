# fee

The `fee` command reports the current state of the open-ledger requirements for the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost). This requires the FeeEscalation amendment to be enabled.

This is a public command available to unprivileged users.

## Request Format
An example of the request format:

<!-- MULTICODE_BLOCK_START -->

*WebSocket*

```
{
  "id": "fee_websocket_example",
  "command": "fee"
}
```

*JSON-RPC*

```
{
    "method": "fee",
    "params": [{}]
}
```

*Commandline*

```
#Syntax: fee
rippled fee
```

<!-- MULTICODE_BLOCK_END -->

The request does not include any parameters.

## Response Format

The response follows the [standard format](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Response-Formatting), with a successful result containing the following fields:

| `Field`                    | Type             | Description                  |
|:---------------------------|:-----------------|:-----------------------------|
| `current_ledger_size`      | String (Integer) | Number of transactions provisionally included in the in-progress ledger. |
| `current_queue_size`       | String (Integer) | Number of transactions currently queued for the next ledger. |
| `drops`                    | Object           | Various information about the transaction cost (the `Fee` field of a transaction), in drops of XLA. |
| `drops.base_fee`           | String (Integer) | The transaction cost required for a [reference transaction](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#reference-transaction-cost) to be included in a ledger under minimum load, represented in drops of XLA. |
| `drops.median_fee`         | String (Integer) | An approximation of the median transaction cost among transactions included in the previous validated ledger, represented in drops of XLA. |
| `drops.minimum_fee`        | String (Integer) | The minimum transaction cost for a [reference transaction](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#reference-transaction-cost) to be queued for a later ledger, represented in drops of XLA. If greater than `base_fee`, the transaction queue is full. |
| `drops.open_ledger_fee`    | String (Integer) | The minimum transaction cost that a [reference transaction](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) must pay to be included in the current open ledger, represented in drops of XLA. |
| `expected_ledger_size`     | String (Integer) | The approximate number of transactions expected to be included in the current ledger. This is based on the number of transactions in the previous ledger. |
| `ledger_current_index`     | Number           | The [Ledger Index](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Basic-Data-Types#ledger-index) of the current open ledger these stats describe. |
| `levels`                   | Object           | Various information about the transaction cost, in [fee levels](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#fee-levels). The ratio in fee levels applies to any transaction relative to the minimum cost of that particular transaction. |
| `levels.median_level`      | String (Integer) | The median transaction cost among transactions in the previous validated ledger, represented in [fee levels](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#fee-levels). |
| `levels.minimum_level`     | String (Integer) | The minimum transaction cost required to be queued for a future ledger, represented in [fee levels](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#fee-levels). |
| `levels.open_ledger_level` | String (Integer) | The minimum transaction cost required to be included in the current open ledger, represented in [fee levels](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#fee-levels). |
| `levels.reference_level`   | String (Integer) | The equivalent of the minimum transaction cost, represented in [fee levels](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#fee-levels). |
| `max_queue_size`           | String (Integer) | The maximum number of transactions that the [transaction queue](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#queued-transactions) can currently hold. |

## Possible Errors

* Any of the [universal error types](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Error-Formatting#universal-errors).


