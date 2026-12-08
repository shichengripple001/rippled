# `--archive` (range node)

A small patch on xrpld 3.4.1 (`00e6407514`) for nodes that only serve ledgers already in their own
database, such as the range nodes behind [xrpl-router](https://github.com/shichengripple001/xrpl-router).
The ledgers are loaded from [xrpl-ledger-archive](https://github.com/shichengripple001/xrpl-ledger-archive)
chunks.

```
xrpld --conf xrpld.cfg --archive --ledger <last> --force_ledger_present_range <first>,<last>
```

## What it does

`--archive` behaves like `--standalone` (no peers, no network) with one difference: the job queue
keeps its normal number of worker threads.

`--standalone` gives xrpld one worker thread (`Application.cpp`, unless `forceMultiThread` is set,
and no config option sets it). On the test machine one thread held a node to about 6,500 requests/s
with 2 of 16 cores busy. With `--archive` the same node served about 11,200 requests/s on a
Clio-style request mix.

## The change

`src/xrpld/app/main/Main.cpp` only:

- declare the `archive` option;
- treat it as `standalone` when setting up the config;
- set `config->forceMultiThread = true` when it is given.

Nothing else changes. Without the flag xrpld behaves as before.

## Not done

- Not built or tested on a version other than 3.4.1.
- Not submitted upstream.
