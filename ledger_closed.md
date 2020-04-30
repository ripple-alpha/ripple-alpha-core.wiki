# ledger_closed

The `ledger_closed` method returns the unique identifiers of the most recently closed ledger. (This ledger is not necessarily validated and immutable yet.)

## Request Format
An example of the request format:

<!-- MULTICODE_BLOCK_START -->

*WebSocket*

```
{
   "id": 2,
   "command": "ledger_closed"
}
```

*JSON-RPC*

```
{
    "method": "ledger_closed",
    "params": [
        {}
    ]
}
```

*Commandline*

```
#Syntax: ledger_closed
ripple-alpha-core ledger_closed
```

<!-- MULTICODE_BLOCK_END -->

This method accepts no parameters.

## Response Format

The response follows the [standard format](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Response-Formatting), with a successful result containing the following fields:

| `Field`        | Type             | Description                              |
|:---------------|:-----------------|:-----------------------------------------|
| `ledger_hash`  | String           | The unique [Hash](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Basic-Data-Types#hashes) of this ledger version, in hexadecimal. |
| `ledger_index` | Unsigned Integer | The [ledger index](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Basic-Data-Types#ledger-index) of this ledger version.           |

## Possible Errors

* Any of the [universal error types](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Error-Formatting#universal-errors).
