# server_state

The `server_state` command asks the server for various machine-readable information about the `ripple-alpha-core` server's current state. The response is almost the same as the [server_info method](https://github.com/ripple-alpha/ripple-alpha-core/wiki/server_info), but uses units that are easier to process instead of easier to read. (For example, XLA values are given in integer drops instead of scientific notation or decimal values, and time is given in milliseconds instead of seconds.)

## Request Format
An example of the request format:

<!-- MULTICODE_BLOCK_START -->

*WebSocket*

```
{
  "id": 2,
  "command": "server_state"
}
```

*JSON-RPC*

```
{
    "method": "server_state",
    "params": [
        {}
    ]
}
```

*Commandline*

```
#Syntax: server_state
ripple-alpha-core server_state
```

<!-- MULTICODE_BLOCK_END -->

The request does not takes any parameters.

## Response Format

The response follows the [standard format](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Response-Formatting), with a successful result containing a `state` object as its only field.

The `state` object may have some arrangement of the following fields:

| `Field`                          | Type            | Description             |
|:---------------------------------|:----------------|:------------------------|
| `amendment_blocked`              | Boolean         | _(May be omitted)_ If `true`, this server is amendment blocked. If the server is not amendment blocked, the response omits this field. |
| `build_version`                  | String          | The version number of the running `ripple-alpha-core` version. |
| `complete_ledgers`               | String          | Range expression indicating the sequence numbers of the ledger versions the local `ripple-alpha-core` has in its database. It is possible to be a disjoint sequence, e.g. "2500-5000,32570-7695432". If the server does not have any complete ledgers (for example, it just started syncing with the network), this is the string `empty`. |
| `closed_ledger`                  | Object          | _(May be omitted)_ Information on the most recently closed ledger that has not been validated by consensus. If the most recently validated ledger is available, the response omits this field and includes `validated_ledger` instead. The member fields are the same as the `validated_ledger` field. |
| `io_latency_ms`                  | Number          | Amount of time spent waiting for I/O operations, in milliseconds. If this number is not very, very low, then the `ripple-alpha-core` server is probably having serious load issues. |
| `jq_trans_overflow`              | String - Number | The number of times this server has had over 250 transactions waiting to be processed at once. A large number here may mean that your server is unable to handle the transaction load of the XLA Ledger network. For detailed recommendations of future-proof server specifications, see [Capacity Planning](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Capacity-Planning). |
| `load`                           | Object          | _(Admin only)_ Detailed information about the current load state of the server. |
| `load.job_types`                 | Array           | _(Admin only)_ Information about the rate of different types of jobs the server is doing and how much time it spends on each. |
| `load.threads`                   | Number          | _(Admin only)_ The number of threads in the server's main job pool. |
| `load_base`                      | Integer         | This is the baseline amount of server load used in [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) calculations. If the `load_factor` is equal to the `load_base` then only the base transaction cost is enforced. If the `load_factor` is higher than the `load_base`, then transaction costs are multiplied by the ratio between them. For example, if the `load_factor` is double the `load_base`, then transaction costs are doubled. |
| `load_factor`                    | Number          | The load factor the server is currently enforcing. The ratio between this value and the `load_base` determines the multiplier for transaction costs. The load factor is determined by the highest of the individual server's load factor, cluster's load factor, the [open ledger cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#open-ledger-cost), and the overall network's load factor. |
| `load_factor_fee_escalation`     | Number          | _(May be omitted)_ The current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) to get into the open ledger, in fee levels. |
| `load_factor_fee_queue`          | Number          | _(May be omitted)_ The current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) to get into the queue, if the queue is full, in fee levels. |
| `load_factor_fee_reference`      | Number          | _(May be omitted)_ The [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) with no load scaling, in fee levels. |
| `load_factor_server`             | Number          | _(May be omitted)_ The load factor the server is enforcing, not including the [open ledger cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#open-ledger-cost). |
| `peers`                          | Number          | How many other `ripple-alpha-core` servers this one is currently connected to. |
| `pubkey_node`                    | String          | Public key used to verify this server for peer-to-peer communications. This _node key pair_ is automatically generated by the server the first time it starts up. (If deleted, the server can create a new pair of keys.) You can set a persistent value in the config file using the `[node_seed]` config option, which is useful for clustering. |
| `pubkey_validator`               | String          | _(Admin only)_ Public key used by this node to sign ledger validations. This _validation key pair_ is derived from the `[validator_token]` or `[validation_seed]` config field. |
| `server_state`                   | String          | A string indicating to what extent the server is participating in the network. See [Possible Server States](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Ripple-Alpha-Core-Server-States) for more details. |
| `server_state_duration_us`       | Number          | The number of consecutive microseconds the server has been in the current state. |
| `state_accounting`               | Object          | A map of various [server states](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Ripple-Alpha-Core-Server-States) with information about the time the server spends in each. This can be useful for tracking the long-term health of your server's connectivity to the network. |
| `state_accounting.*.duration_us` | String          | The number of microseconds the server has spent in this state. (This is updated whenever the server transitions into another state.) |
| `state_accounting.*.transitions` | Number          | The number of times the server has transitioned into this state. |
| `time`                           | String          | The current time in UTC, according to the server's clock. |
| `uptime`                         | Number          | Number of consecutive seconds that the server has been operational. |
| `validated_ledger`               | Object          | _(May be omitted)_ Information about the most recent fully-validated ledger. If the most recent validated ledger is not available, the response omits this field and includes `closed_ledger` instead. |
| `validated_ledger.base_fee`      | Number          | Base fee, in drops of XLA, for propagating a transaction to the network. |
| `validated_ledger.close_time`    | Number          | Time this ledger was closed, in seconds since the Ripple Epoch. |
| `validated_ledger.hash`          | String          | Unique hash of this ledger version, as hexadecimal. |
| `validated_ledger.reserve_base`  | Number          | The minimum [account reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves), as of the most recent validated ledger version. |
| `validated_ledger.reserve_inc`   | Number          | The [owner reserve](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Reserves) for each item an account owns, as of the most recent validated ledger version. |
| `validated_ledger.seq`           | Number          | The ledger index of the most recently validated ledger version. |
| `validation_quorum`              | Number          | Minimum number of trusted validations required to validate a ledger version. Some circumstances may cause the server to require more validations. |
| `validator_list_expires`         | Number          | _(Admin only)_ When the current validator list will expire, in seconds since the Ripple Epoch, or 0 if the server has yet to load a published validator list. |


## Possible Errors

* Any of the [universal error types](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Error-Formatting#universal-errors).
