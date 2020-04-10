# ripple-alpha-core Server Won't Start

This page explains possible reasons the `ripple-alpha-core` server does not start and how to fix them.

These instructions assume you have installed `ripple-alpha-core` on a supported platform.


## File Descriptors Limit

On some Linux variants, you may get an error message such as the following when trying to run `ripple-alpha-core`:

```text
WARNING: There are only 1024 file descriptors (soft limit) available, which
limit the number of simultaneous connections.
```

This occurs because the system has a security limit on the number of files a single process may open, but the limit is set too low for `ripple-alpha-core`. To fix the problem, **root access is required**. Increase the number of files `ripple-alpha-core` is allowed to open with the following steps:

1. Add the following lines to the end of your `/etc/security/limits.conf` file:

        *                soft    nofile          65536
        *                hard    nofile          65536

2. Check that the [hard limit on number of files that can be opened](https://ss64.com/bash/ulimit.html) is now `65536`:

        ulimit -Hn

    The command should output `65536`.

3. Try starting `ripple-alpha-core` again.

        systemctl start ripple-alpha-core

4. If `ripple-alpha-core` still does not start, open `/etc/sysctl.conf` and append the following kernel-level setting:

        fs.file-max = 65536


## Failed to open /etc/opt/ripple-alpha/ripple-alpha-core.cfg

If `ripple-alpha-core` crashes on startup with an error such as the following, it means that `ripple-alpha-core` cannot read its config file:

```text
Loading: "/etc/opt/ripple-alpha/ripple-alpha-core.cfg"
Failed to open '"/etc/opt/ripple-alpha/ripple-alpha-core.cfg"'.
Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'Can not create "/var/opt/ripple-alpha"'
Aborted (core dumped)
```

Possible solutions:

- Check that the config file exists (the default location is `/etc/opt/ripple-alpha/ripple-alpha-core.cfg`) and the user that runs your `ripple-alpha-core` process (usually `ripple-alpha-core`) has read permissions to the file.

- Create a config file that can be read by the `ripple-alpha-core` user at `$HOME/.config/ripple-alpha/ripple-alpha-core.cfg` (where `$HOME` points to the `ripple-alpha-core` user's home directory).

    **Tip:** The `ripple-alpha-core` repository contains [an example `ripple-alpha-core.cfg` file](https://github.com/ripple-alpha/ripple-alpha-core/blob/master/cfg/ripple-alpha-core-example.cfg) which is provided as the default config when you do an RPM installation. If you do not have the file, you can copy it from there.

- Specify the path to your preferred config file using the `--conf` commandline option.

## Failed to open validators file

If `ripple-alpha-core` crashes on startup with an error such as the following, it means it can read its primary config file, but that config file specifies a separate validators config file (typically named `validators.txt`), which `ripple-alpha-core` cannot read.

```text
Loading: "/home/ripple-alpha-core/.config/ripple-alpha/ripple-alpha-core.cfg"
Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'The file specified in [validators_file] does not exist: /home/ripple-alpha-core/.config/ripple-alpha/validators.txt'
Aborted (core dumped)
```

Possible solutions:

- Check that the `[validators.txt]` file exists and the `ripple-alpha-core` user has permissions to read it.

    **Tip:** The `ripple-alpha-core` repository contains [an example `validators.txt` file](https://github.com/ripple-alpha/ripple-alpha-core/blob/master/cfg/validators-example.txt) which is provided as the default config when you do an RPM installation. If you do not have the file, you can copy it from there.

- Edit your `ripple-alpha-core.cfg` file and modify the `[validators_file]` setting to have the correct path to your `validators.txt` (or equivalent) file. Check for extra whitespace before or after the filename.

## Cannot create database path

If `ripple-alpha-core` crashes on startup with an error such as the following, it means the server does not have write permissions to the `[database_path]` from its config file.

```text
Loading: "/home/ripple-alpha-core/.config/ripple-alpha/ripple-alpha-core.cfg"
    Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'Can not create "/var/lib/ripple-alpha-core/db"'
Aborted (core dumped)
```

The paths to the configuration file (`/home/ripple-alpha-core/.config/ripple-alpha/ripple-alpha-core.cfg`) and the database path (`/var/lib/ripple-alpha-core/db`) may vary depending on your system.

Possible solutions:

- Run `ripple-alpha-core` as a different user that has write permissions to the database path printed in the error message.

- Edit your `ripple-alpha-core.cfg` file and change the `[database_path]` setting to use a path that the `ripple-alpha-core` user has write permissions to.

- Grant the `ripple-alpha-core` user write permissions to the configured database path.


## State DB Error

The following error can occur if the `ripple-alpha-core` server's state database is corrupted. This can occur as the result of being shutdown unexpectedly, or if you change the type of database from RocksDB to NuDB without changing the `path` and `[database_path]` settings in the config file.

```text
2018-Aug-21 23:06:38.675117810 SHAMapStore:ERR state db error:
  writableDbExists false archiveDbExists false
  writableDb '/var/lib/ripple-alpha-core/db/rocksdb/ripple-alpha-coreb.11a9' archiveDb '/var/lib/ripple-alpha-core/db/rocksdb/ripple-alpha-coreb.2d73'

To resume operation, make backups of and remove the files matching /var/lib/ripple-alpha-core/db/state* and contents of the directory /var/lib/ripple-alpha-core/db/rocksdb

Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'state db error'
```

The easiest way to fix this problem is to delete the databases entirely. You may want to back them up elsewhere instead. For example:

```sh
mv /var/lib/ripple-alpha-core/db /var/lib/ripple-alpha-core/db-bak
```

Or, if you are sure you don't need the databases:

```sh
rm -r /var/lib/ripple-alpha-core/db
```

**Tip:** It is generally safe to delete the `ripple-alpha-core` databases, because any individual server can re-download ledger history from other servers in the XLA Ledger network.

Alternatively, you can change the paths to the databases in the config file. For example:

```
[node_db]
type=NuDB
path=/var/lib/ripple-alpha-core/custom_nudb_path

[database_path]
/var/lib/ripple-alpha-core/custom_sqlite_db_path
```


## Online Delete is Less Than Ledger History

An error message such as the following indicates that the `ripple-alpha-core.cfg` file has contradictory values for `[ledger_history]` and `online_delete`.

```text
Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'online_delete must not be less than ledger_history (currently 3000)
```

The `[ledger_history]` setting represents how many ledgers of history the server should seek to back-fill. The `online_delete` field (in the `[node_db]` stanza) indicates how many ledgers of history to keep when dropping older history. The `online_delete` value must be equal to or larger than `[ledger_history]` to prevent the server from deleting historical ledgers that it is also trying to download.

To fix the problem, edit the `ripple-alpha-core.cfg` file and change or remove either the `[ledger_history]` or `online_delete` options. (If you omit `[ledger_history]`, it defaults to 256 ledger versions, so `online_delete`, if present, must be larger than 256. If you omit `online_delete`, it disables automatic deletion of old ledger versions.)


## Bad node_size value

An error such as the following indicates that the `ripple-alpha-core.cfg` file has an improper value for the `node_size` setting:

```text
Terminating thread ripple-alpha-core: main: unhandled N5beast14BadLexicalCastE 'std::bad_cast'
```

Valid parameters for the `node_size` field are `tiny`, `small`, `medium`, `large`, or `huge`.


## Shard path missing

An error such as the following indicates that the `ripple-alpha-core.cfg` has an incomplete history sharding configuration:

```text
Terminating thread ripple-alpha-core: main: unhandled St13runtime_error 'shard path missing'
``` 

If your config includes a `[shard_db]` stanza, it must contain a `path` field, which points to a directory where `ripple-alpha-core` can write the data for the shard store. This error means the `path` field is missing or located in the wrong place. Check for extra whitespace or typos in your config file.
RocksDB is not supported as a backend for history sharding.

