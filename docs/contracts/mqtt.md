# Station telemetry

Publish JSON under `smartbin/{stationId}/`. The backend [validator](../../backend/src/contract.js) defines accepted fields. An optional `ts` gives Unix time in seconds.

| Topic suffix | Example payload |
| --- | --- |
| `online` | `true` |
| `fill` | `{"organic":20,"recyclable":null,"non_recyclable":90,"ts":1765263600}` |
| `event` | `{"eventId":"evt-1","label":"organic","confidence":0.92,"outcome":"sorted","reason":null,"ts":1765263600}` |

A null level indicates an unavailable reading. A compartment is full at 90% or higher. A rejected event reports `full` or `no_label`. The [contract tests](../../backend/test/contract.test.js) cover missing readings and invalid messages.
