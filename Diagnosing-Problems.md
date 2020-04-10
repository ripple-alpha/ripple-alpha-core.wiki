# Diagnosing Problems with ripple-alpha-core

If you are having problems with `ripple-alpha-core`, the first step is to collect more information to accurately characterize the problem. From there, it can be easier to figure out a root cause and a fix.

If your server does not start (such as crashing or otherwise shutting down automatically), see [ripple-alpha-core Server Won't Start](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Server-Wont-Start) for a list of some possible causes and fixes.

The remainder of this document suggests steps for diagnosing problems that happen while your server is up and running (including if the process is active but unable to sync with the network).

## Get the server_info

You can use the commandline to get server status information from the local `ripple-alpha-core` instance. For example:

```
ripple-alpha-core server_info
```

The response to this command has a lot of information, which is documented along with the server_info method.
For troubleshooting purposes, the most important fields are (from most commonly used to least):

- **`server_state`** - Most of the time, this field should show `proposing` for a server that is configured as a validator, or `full` for a non-validating server. The value `connected` means that the server can communicate with the rest of the peer-to-peer network, but it does not yet have enough data to track progress of the shared ledger state. Normally, syncing to the state of the rest of the ledger takes about 5-15 minutes after starting.

    - If your server remains in the `connected` state for hours, or returns to the `connected` state after being in the `full` or `proposing` states, that usually indicates that your server cannot keep up with the rest of the network. The most common bottlenecks are disk I/O, network bandwidth, and RAM.

    - For example, the following server state information shows a healthy server that took less than 3 minutes to sync (split between the `disconnected`, `connected`, and `syncing` states), and is currently in the fully-synced `proposing` state, where it has remained for approximately 90 minutes:

            $ ./ripple-alpha-core server_info
            Loading: "/etc/opt/ripple/ripple-alpha-core.cfg"
            2020-Jan-03 22:49:32.834134358 HTTPClient:NFO Connecting to 127.0.0.1:5005

            {
              "result" : {
                "info" : {
                  ... (trimmed) ...
                  "server_state" : "proposing",
                  "server_state_duration_us" : "5183282365",
                  "state_accounting" : {
                    "connected" : {
                      "duration_us" : "126164786",
                      "transitions" : 1
                    },
                    "disconnected" : {
                      "duration_us" : "2111321",
                      "transitions" : 1
                    },
                    "full" : {
                      "duration_us" : "5183282365",
                      "transitions" : 1
                    },
                    "syncing" : {
                      "duration_us" : "5545604",
                      "transitions" : 1
                    },
                    "tracking" : {
                      "duration_us" : "0",
                      "transitions" : 1
                    }
                  },
                  ... (trimmed) ...
                }
              }
            }

        If your server shows multiple `transitions` between the same states, that indicates that your server was unable to stay synced. If you do not have a `full` or `proposing` state, then your server has not yet synced to the network. Over a long period of time, it's likely your server may occasionally lose sync because internet connections fluctuate, so this is only a problem if the amount of time spent not in sync is a significant portion of your uptime. After about 24 hours of uptime, if less than 99% of your server's total runtime is spent in the `full` or `proposing` states, you may want to investigate possible sources of instability.

    - For help debugging syncing issues, see [Server Doesn't Sync](https://github.com/ripple-alpha/ripple-alpha-core/wiki/Server-Doesnt-Sync).

- **`complete_ledgers`** - This field shows which ledger indexes your server has complete ledger data for. Healthy servers usually have a single range of recent ledgers, such as `"12133424-12133858"`.

    - If you have a disjoint set of complete ledgers such as `"11845721-12133420,12133424-12133858"`, that could indicate that your server has had intermittent outages or has temporarily fallen out of sync with the rest of the network. The most common causes for this are insufficient disk I/O or network bandwidth.

    - Normally, a `ripple-alpha-core` server downloads recent ledger history from its peers. If gaps in your ledger history persist for more than a few hours, you may not be connected to any peers who have the missing data. If this occurs, you can force your server to try and peer with one of RippleAlpha's full-history public servers by adding the following stanza to your config file and restarting:

            [ips_fixed]
            s1.ripplealpha.com 51236

- **`amendment_blocked`** - This field is normally omitted from the `server_info` response. If this field appears with the value `true`, then the network has approved an amendment for which your server doesn't have an implementation. Most likely, you can fix this by updating ripple-alpha-core to the latest version. You can also use the feature method to see what amendment IDs are currently enabled and which one(s) your server does and does not support.

- **`peers`** - This field indicates how many other servers in the XLA Ledger peer-to-peer network your server is connected to.

    - If you have 0 peers, your server may be unable to contact the network, or your system clock may be wrong. (Ripple Alpha recommends running an [NTP](http://www.ntp.org/) daemon on all servers to keep their clocks synced.)

    - If you have exactly 10 peers, that may indicate that your `ripple-alpha-core` is unable to receive incoming connections through a router using [NAT](https://en.wikipedia.org/wiki/Network_address_translation). You can improve connectivity by configuring your router's firewall to forward the port used for peer-to-peer connections (port 51236).

### No Response from Server

The `ripple-alpha-core` executable returns the following message if it wasn't able to connect as a client to the `ripple-alpha-core` server:

```json
{
   "error" : "internal",
   "error_code" : 71,
   "error_message" : "Internal error.",
   "error_what" : "no response from server"
}
```

This generally indicates one of several problems:

- The `ripple-alpha-core` server is just starting up, or is not running at all. Check the status of the service; if it is running, wait a few seconds and try again.
- You may need to pass different parameters to the `ripple-alpha-core` commandline client to connect to your server.
- The `ripple-alpha-core` server may be configured not to accept JSON-RPC connections.


## Check the server log

By default, `ripple-alpha-core` writes the server's debug log to the file `/var/log/ripple-alpha-core/debug.log`. The location of the debug log can differ based on your server's config file. If you start the `ripple-alpha-core` service directly (instead of using `systemctl` or `service` to start it), it also prints log messages to the console by default.

The default config file sets the log level to severity "warning" for all categories of log messages by internally using the log_level method during startup. You can control the verbosity of the debug log using the `--silent` commandline option during startup and with the log_level method while the server is running.

It is normal for a `ripple-alpha-core` the server to print many warning-level (`WRN`) messages during startup and a few warning-level messages from time to time later on. You can **safely ignore** most warnings in the first 5 to 15 minutes of server startup.


