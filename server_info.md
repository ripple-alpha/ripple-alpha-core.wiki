# server_info

The `server_info` command asks the server for a human-readable version of various information about the `ripple-alpha-core` server being queried.

## Request Format
An example of the request format:

<!-- MULTICODE_BLOCK_START -->

*WebSocket*

```
{
  "id": 1,
  "command": "server_info"
}
```

*JSON-RPC*

```
{
    "method": "server_info",
    "params": [
        {}
    ]
}
```

*Commandline*

```
#Syntax: server_info
ripple-alpha-core server_info
```

<!-- MULTICODE_BLOCK_END -->

The request does not take any parameters.

## Response Format

The response follows the [standard format](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Response-Formatting), with a successful result containing an `info` object as its only field.

The `info` object may have some arrangement of the following fields:

| `Field`                             | Type                      | Description |
|:------------------------------------|:--------------------------|:-----------|
| `amendment_blocked`                 | Boolean                   | _(May be omitted)_ If `true`, this server is amendment blocked. If the server is not amendment blocked, the response omits this field. |
| `build_version`                     | String                    | The version number of the running `ripple-alpha-core` version. |
| `closed_ledger`                     | Object                    | (May be omitted) Information on the most recently closed ledger that has not been validated by consensus. If the most recently validated ledger is available, the response omits this field and includes `validated_ledger` instead. The member fields are the same as the `validated_ledger` field. |
| `complete_ledgers`                  | String                    | Range expression indicating the sequence numbers of the ledger versions the local `ripple-alpha-core` has in its database. This may be a disjoint sequence such as `24900901-24900984,24901116-24901158`. If the server does not have any complete ledgers (for example, it just started syncing with the network), this is the string `empty`. |
| `hostid`                            | String                    | On an admin request, returns the hostname of the server running the `ripple-alpha-core` instance; otherwise, returns a single RFC1751 word based on the node public key. |
| `io_latency_ms`                     | Number                    | Amount of time spent waiting for I/O operations, in milliseconds. If this number is not very, very low, then the `ripple-alpha-core` server is probably having serious load issues. |
| `jq_trans_overflow`                 | String - Number           | The number of times (since starting up) that this server has had over 250 transactions waiting to be processed at once. A large number here may mean that your server is unable to handle the transaction load of the XLA Ledger network. For detailed recommendations of future-proof server specifications, see [Capacity Planning](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Capacity-Planning).  |
| `last_close`                        | Object                    | Information about the last time the server closed a ledger, including the amount of time it took to reach a consensus and the number of trusted validators participating. |
| `load`                              | Object                    | _(Admin only)_ Detailed information about the current load state of the server. |
| `load.job_types`                    | Array                     | _(Admin only)_ Information about the rate of different types of jobs the server is doing and how much time it spends on each. |
| `load.threads`                      | Number                    | _(Admin only)_ The number of threads in the server's main job pool. |
| `load_factor`                       | Number                    | The load-scaled open ledger transaction cost the server is currently enforcing, as a multiplier on the base transaction cost. For example, at `1000` load factor and a reference transaction cost of 10 drops of XLA, the load-scaled transaction cost is 10,000 drops (0.01 XLA). The load factor is determined by the highest of the [individual server's load factor](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#local-load-cost), the cluster's load factor, the [open ledger cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#open-ledger-cost) and the overall network's load factor. |
| `load_factor_local`                 | Number                    | _(May be omitted)_ Current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) based on load to this server. |
| `load_factor_net`                   | Number                    | _(May be omitted)_ Current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) being used by the rest of the network (estimated from other servers' reported load values). |
| `load_factor_cluster`               | Number                    | _(May be omitted)_ Current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) based on load to servers in this cluster. |
| `load_factor_fee_escalation`        | Number                    | _(May be omitted)_ The current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) that a transaction must pay to get into the open ledger. |
| `load_factor_fee_queue`             | Number                    | _(May be omitted)_ The current multiplier to the [transaction cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost) that a transaction must pay to get into the queue, if the queue is full. |
| `load_factor_server`                | Number                    | _(May be omitted)_ The load factor the server is enforcing, not including the [open ledger cost](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Transaction-Cost#open-ledger-cost). |
| `peers`                             | Number                    | How many other `ripple-alpha-core` servers this one is currently connected to. |
| `pubkey_node`                       | String                    | Public key used to verify this server for peer-to-peer communications. This _node key pair_ is automatically generated by the server the first time it starts up. (If deleted, the server can create a new pair of keys.) You can set a persistent value in the config file using the `[node_seed]` config option, which is useful for clustering. |
| `pubkey_validator`                  | String                    | _(Admin only)_ Public key used by this node to sign ledger validations. This _validation key pair_ is derived from the `[validator_token]` or `[validation_seed]` config field. |
| `server_state`                      | String                    | A string indicating to what extent the server is participating in the network. See [Possible Server States](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Ripple-Alpha-Core-Server-States) for more details. |
| `server_state_duration_us` | Number | The number of consecutive microseconds the server has been in the current state. |
| `state_accounting`                  | Object                    | A map of various [server states](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Ripple-Alpha-Core-Server-States) with information about the time the server spends in each. This can be useful for tracking the long-term health of your server's connectivity to the network.  |
| `state_accounting.*.duration_us`    | String                    | The number of microseconds the server has spent in this state. (This is updated whenever the server transitions into another state.)  |
| `state_accounting.*.transitions`    | Number                    | The number of times the server has transitioned into this state.  |
| `time`                              | String                    | The current time in UTC, according to the server's clock. |
| `uptime`                            | Number                    | Number of consecutive seconds that the server has been operational.  |
| `validated_ledger`                  | Object                    | _(May be omitted)_ Information about the most recent fully-validated ledger. If the most recent validated ledger is not available, the response omits this field and includes `closed_ledger` instead. |
| `validated_ledger.age`              | Number                    | The time since the ledger was closed, in seconds. |
| `validated_ledger.base_fee_xrp`     | Number                    | Base fee, in XLA. This may be represented in scientific notation such as `1e-05` for 0.00005. |
| `validated_ledger.hash`             | String                    | Unique hash for the ledger, as hexadecimal. |
| `validated_ledger.reserve_base_xrp` | Unsigned Integer          | Minimum amount of XLA (not drops) necessary for every account to keep in reserve |
| `validated_ledger.reserve_inc_xrp`  | Unsigned Integer          | Amount of XLA (not drops) added to the account reserve for each object an account owns in the ledger. |
| `validated_ledger.seq`              | Number - [Ledger Index](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Basic-Data-Types#ledger-index) | The [ledger index](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Basic-Data-Types#ledger-index) of the latest validate ledger. |
| `validation_quorum`                 | Number                    | Minimum number of trusted validations required to validate a ledger version. Some circumstances may cause the server to require more validations. |
| `validator_list_expires`            | String                    | _(Admin only)_ Either the human readable time, in UTC, when the current validator list will expire, the string `unknown` if the server has yet to load a published validator list or the string `never` if the server uses a static validator list. |

**Note:** If the `closed_ledger` field is present and has a small `seq` value (less than 8 digits), that indicates `ripple-alpha-core` does not currently have a copy of the validated ledger from the peer-to-peer network. This could mean your server is still syncing. Typically, it takes about 5 minutes to sync with the network, depending on your connection speed and hardware specs.

## Possible Errors

* Any of the [universal error types](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Error-Formatting#universal-errors).
