# tx_history

The `tx_history` method retrieves some of the most recent transactions made.

**Caution:** This method is deprecated, and may be removed without further notice.

## Request Format
An example of the request format:

<!-- MULTICODE_BLOCK_START -->

*WebSocket*

```
{
  "id": 5,
  "command": "tx_history",
  "start": 0
}
```

*JSON-RPC*

```
{
    "method": "tx_history",
    "params": [
        {
            "start": 0
        }
    ]
}
```

*Commandline*

```
#Syntax: tx_history [start]
ripple-alpha-core tx_history 0
```

<!-- MULTICODE_BLOCK_END -->

The request includes the following parameters:

| `Field` | Type             | Description                          |
|:--------|:-----------------|:-------------------------------------|
| `start` | Unsigned Integer | Number of transactions to skip over. |

## Response Format

The response follows the [standard format](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Response-Formatting), with a successful result containing the following fields:

| `Field` | Type             | Description                               |
|:--------|:-----------------|:------------------------------------------|
| `index` | Unsigned Integer | The value of `start` used in the request. |
| `txs`   | Array            | Array of transaction objects.             |

The fields included in each transaction object vary slightly depending on the type of transaction. See Transaction Format for details.

## Possible Errors

* Any of the [universal error types](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Error-Formatting#universal-errors).
* `invalidParams` - One or more fields are specified incorrectly, or one or more required fields are missing.
* `noPermission` - The `start` field specified was greater than 10000, but you are not connected to the server as an admin.

