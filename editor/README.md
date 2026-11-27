# Maintenance Slot

![Keel-billed toucan](https://github.com/Rahulchaube1/blyx-maintenance-slot/raw/v0.1.2/editor/icon.png)

Track the maintenance window deadline, prevent late starts and flag overrun on completion.

Reliability and delivery · framework · 0.1.2

Framework bird: Keel-billed toucan.

## Drive the workflow

Start with `maintenance_slot_start()`. For each event call `maintenance_slot_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `maintenance_slot_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `maintenance_slot_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | reserve | x>0 | scheduled | store_end | x |
| scheduled | start | x<r | running | suppress_alerts | r |
| scheduled | start | x>=r | missed | release_slot | r |
| running | finish | x<=r | done | resume_alerts | r |
| running | finish | x>r | done | record_overrun | x-r |

Phase IDs in order from zero: idle, scheduled, running, missed, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- reserve 30 start 24 finish 32
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo maintenance_slot@0.1.2
blyxc native-run maintenance_slot-demo/main.blyx
```

Install with `nest add maintenance_slot@0.1.2` and import `vendor::maintenance_slot::maintenance_slot`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)


## Editor snippets

Use this extension with the Blyx Language extension. In a .blyx file, type one of the following prefixes and invoke editor completion.

- `maintenance_slot_start`
- `maintenance_slot_step`
- `maintenance_slot_command`
- `maintenance_slot_replay`
- `use_maintenance_slot`
