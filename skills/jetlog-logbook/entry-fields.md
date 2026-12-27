# Entry fields you can set

Reference for the jetlog-logbook skill: the fields of an `entry` that a `propose_changes` operation may carry in `data`, and their exact shapes. Send only the fields the pilot gave you. Times are UTC, `HH:MM`. Dates are `YYYY-MM-DD`.

## Every entry

- `date`, `type` (`flight` or `fstd`), `remarks` (text).
- `people`: the crew, a list of `{"person_id": "...", "role": "..."}`. Use `"SELF"` for the pilot. Role codes are below.

## Flights (`type: "flight"`)

- `flight_number`, `registration`, `from`, `to` (ICAO codes).
- Actual times: `off_blocks`, `airborne`, `touchdown`, `on_blocks`. These are the times the logbook counts. Block time is off-blocks to on-blocks.
- `update_flight_data` (true or false): whether automatic flight tracking may fill in and update the times. Set it to `false` when the pilot gives you their own times and wants them kept. A time the pilot enters by hand is respected either way.
- `ifr` (true or false).
- `is_cross_country`: the pilot's own answer. `true`: the whole block time counts as cross-country, or the `cross_country` time in `manual_times` when there is one, at most the block time. `false`: nothing counts, also when the flight is over 300 NM. `null`: not answered, and then only a logged `cross_country` time counts. Set it only when the pilot tells you, never from the distance. It does nothing on a carry-over entry or a simulator session.
- `takeoffs_and_landings`, one of two shapes:
  - Counted by Jetlog, split into day and night from the times: `{"type": "auto", "takeoffs": 1, "landings": 1}`.
  - Given by the pilot per day and night: `{"type": "manual", "takeoffs_day": 1, "takeoffs_night": 0, "landings_day": 0, "landings_night": 1}`. All four are required in this shape.
- `approaches`: a list of `{"type": "...", "count": 1, "autolands": 0}`. Copy the approach type the pilot uses on earlier entries (read one with `get_entry`); ask if you have not seen it.
- `go_arounds`, `passengers_on_board`, `fuel_planned`, `fuel_used`, `cargo_on_board` (whole numbers), only when the pilot asks.

## Simulator sessions (`type: "fstd"`)

- `date`, `start_time`, `end_time` (the session's own start and end, `HH:MM` UTC).
- `fstd_id`: the device. Use the id of a device in the logbook (an `fstd` resource). A new device can be created in the same proposal with a `create` operation on `resource: "fstd"`.
- `session_type`: copy the value the pilot's earlier sessions use (for example a recurrent, LPC, OPC or LOE session).
- `fstd_takeoffs`, `fstd_landings` (whole numbers).
- No route, registration or block times on a session, and no flight fields on a session.

## Per-function time overrides (`manual_times`)

`manual_times` is a map of durations in `H:MM` (hours can run past 24 only on a carry-over entry). Keys: `total_time_of_flight`, `total_air_time`, `night`, `ifr`, `cross_country`, `pilot_in_command`, `co_pilot`, `dual`, `spic`, `picus`, `instructor`, `examiner`, `single_pilot_single_engine`, `single_pilot_multi_engine`, `multi_pilot`, `cruise_relief_co_pilot`, `fstd_session`.

`night` and `ifr` count on every flight: a value there wins over what Jetlog works out, `0:00` included. Leave `night` out of the map and Jetlog works it out again. Off blocks at `00:00` often means the earlier logbook held only a duration: night would then count the whole flight, so leave those flights out unless the pilot confirms the time. Leave `ifr` out and Jetlog counts the whole block time as IFR when `update_flight_data` or `ifr` is true, else none, so never remove an `ifr` of `0:00` unless the pilot says the flight was flown IFR. On a carry-over entry the map is the only source. `cross_country` counts on a flight too, see `is_cross_country` above. `pilot_in_command`, `co_pilot`, `dual` and `multi_pilot` can also count on a normal flight, depending on the role. The map is replaced as a whole, so always send all the keys the entry should keep and never drop one the pilot did not ask about.

The other figures count only on:

- A carry-over entry: the totals from a previous logbook, entered as one entry. Any value of 24 hours or more makes the entry a carry-over entry automatically.
- An entry imported from another logbook, where `total_time_of_flight` is the block time from that logbook.

On a normal flight Jetlog calculates the other function times from the actual times, the role, the aircraft type and the airports. To correct a normal flight's time, correct its actual times, not `manual_times`. Do not use `manual_times` to force a total; tell the pilot what drives the figure instead.

## Role codes

Use these exact codes in `people`. Prefer the code the pilot's earlier entries use for the same seat.

| Code | Role |
| --- | --- |
| `PIC` | Pilot in command |
| `CP` (also `FO`) | Co-pilot |
| `CRCP` | Cruise relief co-pilot |
| `PICUS` | Pilot in command under supervision |
| `SPIC` | Student pilot in command |
| `FI` | Flight instructor |
| `FE` | Flight examiner |
| `RI`, `RI_CP` | Route instructor (in the left or right seat) |
| `LCA`, `LCAI`, `LCAIFO` | Line check airman, line check initial, line check initial as FO |
| `SI_PIC`, `SI_CP`, `SI_OBS` | Senior instructor as PIC, as co-pilot, as observer |
| `STU` | Student |
| `OBS` | Observer |
| `SAFETY` | Safety pilot |
| `Flight Engineer` | Flight engineer (not `FE`, which is Flight examiner) |
| `DH` | Deadhead (positioning as a passenger) |
| `CA`, `CS`, `Purser`, `SP` | Cabin crew roles (other crew on the entry) |
| `FSTD_TRN`, `FSTD_INS`, `FSTD_EXA`, `FSTD_OBS`, `FSTD_SI` | Simulator session roles: trainee, instructor, examiner, observer, senior instructor |

On a simulator session use the `FSTD_*` codes, on a flight the others. Any other string is kept as a custom role but credits no pilot-function time, so do not make one up.
