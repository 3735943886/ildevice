# IL: rationale, worked examples and history

> **Informative.** Nothing here adds a requirement to [il.md](il.md); where the two differ,
> il.md wins. This is where the reasons live, so that the specification itself can stay short:
> how properties of real devices were mapped, what each device changed in the model, and the
> changelog.

## 1. Mapping from other property models

The types are the intersection of what devices express and what consumers render,
so producers on other stacks map in directly:

| source model | IL |
|---|---|
| Tuya `bool` | `binary` |
| Tuya `value` (with `scale`) | `number` (the producer applies the scale and reports the real unit) |
| Tuya `enum` | `select` |
| Tuya `string` | `text` |
| Image bytes (for example, a vacuum map) | `image` with an optional `content_type` |
| Tuya `bitmap` / `fault` | `number` (raw) or one `binary` per bit |
| Tuya `raw` | not represented; keep it private under `x-` |
| LG TLV tag | per the tag's meaning; the tag goes in `src` |

## 2. Worked examples

### First device: DHUM_056905_WW (LG dehumidifier, via rusthinq)

| wire tag | property | type | role | note |
|---|---|---|---|---|
| (connection) | `available` | binary | `available` | |
| 0x1f7 | `power` | binary | `on` | |
| 0x1f9 | `mode` | select | `mode` | smart, jet, silent, spot, laundry |
| 0x253 | `target` | number | `target_humidity` | 30..70, step 1 |
| 0x336 | `humidity` | number | `current_humidity` | |
| 0x1fa | `fan` | select | `fan_speed` | low, high |
| 0x1fd | `temperature` | number | `current_temperature` | wire is half degrees; reported in °C |
| 0x186 | `tank_full` | binary | | true for wire 1 or 2 |
| 0x186 | `tank_state` | select | | not_full, full_stopped, full_fan_mode |
| 0x360 | `sterilize` | binary | | |
| 0x2a2 | `uvnano` | binary | | |
| 0x21e | `bucket_light` | binary | | |
| 0x21b | `off_timer` | number | | minutes, 0 = none; the appliance takes whole hours, so `step` is 60 |
| 0x221 | `error` | number | | raw fault code |

The tank has three wire states; `tank_full` reports a boolean, and what the third state
means is to be settled on the real device. That is the intended way the IL is refined.

### Second device: AIR_910604_WW (LG air purifier, via rusthinq)

`kind: "fan"`, `class: "air_purifier"`. Properties: `available`, `power` (`on`), `mode`
(`mode`: circulator_clean, baby_care, dual_clean, auto), `fan` (`fan_speed`: low, mid, high,
power, auto), `pm1`, `pm25`, `pm10` (μg/m³), `air_quality`, `odor` (1..4), `filter_life`,
`top_filter_life` (percent, computed from two wire tags: hours left over the budget),
`light`, `sterilize`, `sleep_timer` (min), `error`.

What the second device changed:

- **`fan_speed` was promoted to a role.** Both appliances have a fan-strength select, with
  different options (`low, high` here, `low, mid, high, power, auto` there), which is what
  roles are for: the meaning is standard, the options stay the device's own. The
  dehumidifier's `fan` gained the role; no property name changed.
- `sterilize` (wire 0x360) is the same thing on both appliances and already had the same
  name. It is a candidate for a role once a third device has it.
- A property may be **derived from several wire tags** (`filter_life` from hours left and
  the budget), and one wire tag may feed several properties (`tank_full`, `tank_state`).
  Both are driver business and needed nothing from the model.

### Third device: 1WPU4CIGCR__2 (LG water purifier, via rusthinq)

`kind: "dispenser"`, `class: "water_purifier"`; an AABB (non-TLV) appliance, which the model
did not care about: `status`, `tap_uv`, `water_selection`, `water_amount` (selects),
`default_water` and `default_amount` (writable selects), `auto_care`, `button_sound`,
`not_use_notice` (writable binaries), four "dispensed today" numbers, and `self_clean_next`.

- **The `text` type is now used**, by `self_clean_next` (a month-day and time the wire
  carries without a year, in UTC). It stays: nothing else in the model fits a date-like
  value, and turning it into local time is a consumer's job (it needs a calendar and a
  timezone), so the driver reports it as it is.
- **Proposed then, adopted since:** the "dispensed today" numbers reset every day, which a
  consumer wants to know (Home Assistant calls it a total that may reset). An optional
  hint on a `number` would say so. This became the property field `series: "counter"`.
- `select` options are free tokens per device (`120ml`, `250ml`, `continuous`), a writable
  select may list fewer options than its read-only sibling (`default_amount` has no
  `continuous`), and nothing in the model had to change for that.

### Fourth and fifth devices: D140110 (dishwasher) and WBEY3GT (cooktop)

The dishwasher (`kind: "washer"`, `class: "dishwasher"`) is read-only: no `rw` property at
all, which the model already allowed. The cooktop (`kind: "cooktop"`) is the first device
whose controls are dangerous and conditional, and it changed the model twice:

- **`trigger` type.** "Switch this ring off" and "switch the cooktop off" are actions, not
  values. A `binary` with `rw` would invent a state that is never reported; `trigger` says
  what it is (a button). Consumers that do not know it skip it, per the compatibility rules.
- **`requires`.** The appliance obeys a network command only while the panel's own remote
  button has been pressed; that permission is itself reported (`remote_start`). `requires`
  ties a control to a binary property, so a consumer can disable it and a producer rejects
  it otherwise. rethink did this with a per-entity availability topic; here it is data.
- **`group` was needed and sufficient.** Each of the three rings has its own state, level
  and timers: `right_state`, `right_power_level`, ... all with `group: "right"`.
- **A driver may refuse to do a thing at all.** No command here lights a ring: the app never
  sent one, so it is not invented. That is a driver decision and needs no model support.

### Sixth to ninth devices: the laundry family (mini washer, dryer, styler, washer)

Four appliances on one protocol (`kind: "washer"`, `"dryer"`, `"clothing_care"`), so this is
where the model got its repeated use:

- **A writable property that is driver state, not appliance state.** The appliance reports
  where the dial sits (`course`, read only) but has no notion of a pending course, while a
  Start command has to name one. `course_select` is a writable `select` the driver keeps
  itself: it follows the dial when the dial moves, keeps a choice across the appliance's
  status repeats, and is what `start` asks for. Two properties for two facts, and nothing
  in the model was needed for it; the descriptor's label ("Course for Start") says which is
  which.
- **`trigger` and `requires` carried all of it.** Start, Pause and Power off are triggers
  that require `remote_start`, the flag the appliance reports for "armed at the panel".
- **A command the appliance acknowledges and ignores is not a feature.** The styler answers
  a power-on with a plain acknowledgement and does nothing, so none is offered; an
  acknowledgement only says the frame was well formed. A refusal (status 0xff) is reported
  as a `Reject` against the property whose command it answers.
- **Enumerations are free tokens per device** (`heavy_duty`, `kids_wear`), a device may
  carry several selects that share a token set (`course`, `op_course`, `download_course`),
  and a select may list options the appliance reports but no command can select
  (`course` lists the dial's downloaded-course position, `course_select` does not).

### Tenth device: CST_570004_WW (LG ceiling-cassette air conditioner, via rusthinq)

`kind: "climate"`, `class: "air_conditioner"`; one indoor unit of a cooling-only multi-split.
Properties: `available`, `power` (`on`), `mode` (`mode`: cool, dry, fan_only, auto), `fan`
(`fan_speed`: auto, very_low, low, medium, high, power), `target` (`target_temperature`,
16..30, step 0.5), `temperature` (`current_temperature`), `humidity` (`current_humidity`),
`action` (off, idle, cooling, drying, fan, active), `swing_vertical`, `swing_horizontal`,
`energy_save`, `comfort_saving`, `wind_mode` (off, manner, long_power, study, auto_temp),
`auto_dry` (off, 10min, 30min, 60min, smart), `auto_dry_remaining`, `sleep_timer` (min),
`display` (off, 50%, 100%), `power_draw` (W), `filter_remaining` (%), `filter_used`,
`filter_life` (h), `error`.

What the tenth device changed:

- **`current_temperature` was promoted to a role** (the dehumidifier's `temperature` had
  none), and **`target_temperature` was added** with it: a climate device cannot be
  described without them. Both are in °C whatever the wire scale (half degrees here).
- **Power and mode stay separate.** The wire reports a mode even while the unit is off, so
  `mode` always carries the wire's mode and `power` says whether it runs; a consumer that
  has a single "off" mode derives it (`power` false).
- **`action` began as a plain read-only select and is now a standard role.** It describes what
  the unit is doing right now, derived from power, mode and, when available, whether it is
  really cooling. `active` means running in `auto`, where the wire does not say which it is.
- **A value that only counts in some state.** `energy_save` takes effect only while
  cooling and the appliance forgets it over a power cycle. The driver keeps the wanted
  value, publishes it, and writes it again when the unit next enters cool; the descriptor
  originally could not express "only in cool" because `requires` accepted only a binary.
  The current object form, `{ "prop": "mode", "in": ["cool"] }`, expresses that write
  condition (P-5). Remembering a requested value and reapplying it remains driver policy.
- **Two properties from one tag.** `filter_remaining` and `filter_used` are computed from
  the same pair of tags (hours left, rated life).

## 3. Evolving the IL

- **Extras first, roles later.** A device-specific value starts as a property without a
  role. When a second device, in any project, has the same thing, promote it: add a role
  with meaning, type and unit, and tag both. No property name has to change.
- **Gaps are proposed, not patched around.** Anything a device needed that the model
  cannot say is written down here as a proposed change with the device that raised it.
- **The spec follows the drivers.** A declarative driver definition is deferred until two
  devices show which operations actually repeat.
- **Found while writing the first driver:** all three points were settled in the specification pass
  (section 5 below): unlisted `select` values (V-3), where `Reject` goes (il-mqtt), and the initial
  value of `available` (A-2).
- **Reserved for later, deliberately absent from v0:** structured values. (One-shot events
  are no longer reserved: they are the `event` type; their `data` is a flat set of declared typed
  fields, not a structured value.)

## 4. Changelog

### Unreleased

- Add the property field `enabled_by_default` (default `true`): `false` asks a consumer to register the property but keep it out of use until the user turns it on (section 11.4, N-1 to N-4). For a setting only some units of a model need, such as the refresh interval of a Tuya metering plug. A consumer that does not know it shows the property as before (X-1). Additive; `il` remains `0`.
- Add M-17: a producer publishes its presence, descriptors and current values again after every broker (re)connection, because a broker may lose retained messages (Homey's in-app broker keeps none across a restart). Producers that already did so are unchanged; `il` remains `0`.
- Add the class `battery` on a read-only `select`: the battery as a level (`critical`, `low`, `medium`, `high`, `full`; L-6), for devices such as LG's robot vacuums that report no percentage. A consumer that does not know it shows a select, as before (L-1). Additive; `il` remains `0`.
- Add the roles `operation_state` (`stopped`, `running`, `paused`, `error`, from Matter's Operational State cluster) and `remaining_time` (minutes or seconds), for appliances that run a programme: washers, dryers, dishwashers, ovens. Additive; `il` remains `0`.
- Add `data` on an `event` property: the fields an occurrence may carry (who unlocked a door, with what), sent with the occurrence (P-9, V-6; il-messages.md `event.data`). **Breaking** on MQTT for event properties that declare it: their occurrences are a JSON object (M-16), which a consumer that predates it drops as an unknown kind. Events without `data` are unchanged; `il` remains `0`.
- Add the lock roles `lock` and `unlock` (triggers). A lock with either forms the composite even when its `locked` is read only; an action it lacks is not offered (K-9). `unlock` joins S-1's list. Additive; `il` remains `0`.
- Add the class `time` on a `text`: a time of day, 24-hour `HH:MM`, for settings such as a do-not-disturb window or a clock. A consumer that does not know it shows a text, as before (L-1). Additive; `il` remains `0`.
- Add the classes plugs and sensors bridged from Home Assistant carry: `current`, `voltage`, `frequency`, `illuminance` and `battery` numbers, and the read-only binaries `smoke`, `gas`, `carbon_monoxide`, `moisture`, `motion`, `occupancy`, `tamper`, `safety`, `battery_charging`; and the unit `mA`. Additive; `il` remains `0`.
- Add the air quality classes of the Matter concentration measurement clusters (section 11.1.1: CO2, CO, NO2, O3, formaldehyde, TVOC, radon, beside PM1/2.5/10), their level form on a `select`, the overall `air_quality` level, and the units `ppb`, `ppt`, `mg/m³`, `ng/m³`, `p/m³`, `Bq/m³`. Additive; `il` remains `0`.
- Add the read-only `image` property type, media type metadata, and MQTT raw-byte mapping. This is an additive draft change; `il` remains `0`.
- Documentation: distinguish release versions from `il`, document the limits of rusthinq
  compatibility evidence, correct consumer mapping guidance, and separate historical findings
  from current roles and resolved gaps. No wire format or normative rule is changed.

### Released versions

- **v0.1.0** (2026-10-20, initial specification release; `il: 0`): **breaking**: W-7 snapshots include `absent` for every state-bearing
  property without a current value, and cannot interleave with live updates of that device.
  This makes a repeated `sync` clear stale cached values. **Breaking**: M-2's MQTT id restrictions
  also apply with `x-mqtt`; overriding state topics cannot change descriptor discovery.
  Clarified W-12: state updates are observations, not correlated success acknowledgements;
  successful triggers and unchanged writes can be silent. S-1 explicitly requires unauthorised
  triggers to be omitted. M-13 defines retained cleanup for descriptor changes; M-14 makes
  producer-instance presence identities unambiguous. MQTT retained replay is explicitly partial,
  not an atomic snapshot, and a fresh consumer cache is recommended on reconnection.

- `0` (draft): rule X-7: while `il` is `0`, breaking changes may be made without bumping `il`; they are
  marked **breaking** here, and implementations name the revision they conform to. `il` `1` freezes the
  draft.

- `0` (draft): [il-messages.md](il-messages.md): the transport-independent message forms, snapshot and
  `sync`, `presence`; il-mqtt.md is now one mapping of them. `requires` may name a `select` and its
  allowed values; roles and kinds for `alarm` and `vacuum`, role `battery`; property class `datetime`.

- `0` (draft): il.md rewritten as a normative document (RFC 2119 keywords, rule ids, glossary,
  per-kind required roles, class and unit registries, safety and conformance sections); history
  moved here. Additions: `Reject.code` and its list, the rules V-2 (empty text is absent), V-3
  (unlisted select values), A-2 (initial availability), C-3 (step tolerance); kind `switch`.

- `0` (draft): property type `event` (an occurrence, the mirror of `trigger`); role `opened`
  (valve); kind `siren` (role `on`); property `class` also applies to a writable binary and a
  trigger, and `category: diagnostic` to a trigger.
- `0` (draft): descriptor field `groups`: a group with a `kind` is a composite of its own, so a
  device can be a cover and a light, or have two lights (13 of 285 Tuya fixture devices did).

- `0` (pre-release draft): light roles `brightness`, `color_temperature`, `color`, `color_mode`;
  cover roles `position`, `tilt`, `open`, `close`, `stop`; lock roles `locked`, `unlatch`.
  The provisional cover role `motion` was replaced by `cover_state` before v0.1.0; `lock_state`
  was added as a read-only companion to `locked`.


## 5. Decisions taken in the specification pass

The first restructuring into a normative document settled these points, which had been open
proposals. Each is a default that a later device can overturn by the rules of section 3.

| point | decision | rule |
|---|---|---|
| A `select` value the options do not list | a producer lists it or treats the property as absent; a consumer tolerates one it receives | V-3 |
| Empty `text` vs absent (found by the MQTT mapping, where an empty retained payload means absent) | an empty text is not a value | V-2 |
| Initial value of `available` | `false` until the first complete state, and after `Disconnected` | A-2 |
| Why a write failed | `Reject` carries a standard `code`, with unknown codes treated as generic failure, plus free text | C-4, C-5 |
| Step and range check | inclusive range, exact decimal step, 1e-9 tolerance for floats | C-3 |
| What a composite needs | a required and an optional role list per kind | section 10 |
| `requires` naming a `select` value | adopted as an object form `{ prop, in }`; the string form stays | P-5 |
| Structured / date-time value | no new type; a `text` with class `datetime` (RFC 3339 with offset), or class `time` for a time of day (`HH:MM`). A driver whose wire has no year or zone reports plain text without the class, or `time` when it is a time of day | section 11.1 |
| `camera`, `alarm_control_panel`, `vacuum` | `alarm` and `vacuum` composites with provisional roles taken from Home Assistant and Matter, not yet tried on a device; `camera` has no composite (motion and recording switches are plain properties) | section 10 |
| Producer presence | a `presence` message (MQTT: a retained topic with a Last Will) | il-messages.md W-6 |
| Message size | descriptor 64 KiB, text 1 KiB | W-13 |
| Transport | none in the model; the data shape is in il-messages.md and MQTT is one mapping | il-messages.md |

## 6. Open points

- Whether a driver is written as Rhai returning `Output` values, as native Rust, or both behind the
  same interface. The interface allows either.
- Whether `group` is enough for multi-component devices or needs a real nested form. `groups` with a
  `kind` is the answer so far (found by the Tuya spike, see
  [notes/tuya-spike-gaps.md](notes/tuya-spike-gaps.md)).
- Roles for `alarm` and `vacuum` are provisional until a device uses them; `camera` roles wait for
  a device that needs one.
- Conformance vectors cover command validation, wire values, topics and composites ([vectors/](vectors/)); driver
  input/output sequences wait for a first driver's captured frames.

## 7. Subsequent design decisions

### Fan roles `speed`, `oscillate`, `direction`

Found by comparing a Tuya producer with Home Assistant core's tuya fans: a fan there is one entity with a
percentage, an oscillation switch and a direction. The IL had only the select `fan_speed`, so a producer had to
publish the three as unrelated properties and a consumer showed them as three extra entities beside the fan.
`speed` (number, percent), `oscillate` (binary) and `direction` (select, `forward`/`reverse`) are optional roles of
the `fan` kind; `fan_speed` stays for devices whose speeds are named levels.

### Read-only locks and valves (K-6)

il.md section 10 said a lock needs `locked` and a valve `opened`, and S-1 said a producer publishes both read only unless
the owner asked for remote control. S-3 already said a `locked` that is not `rw` is no lock, but nothing said it for `opened`, and section 10 did not say when the composite forms. Two consumers
answered differently in practice (a Home Assistant integration made a binary sensor of it; the wording suggested a lock),
and a lock that answers every command with an error is worse for a person than a state that says what it is. K-6 settles it
for the composite: it requires a writable property. A consumer that has a native read-only lock-state concept is not
prevented from using it for the plain property.

`opened` was also taken out of S-1's list. The first producer with valves (Tuya irrigation valves) offered them as writable, as
Home Assistant core does; making every water valve read only by default would have made the default useless, while the
things S-1 exists for (a lock, an alarm's disarm, a garage door, a heating element) stay guarded. A valve on a hazardous
supply is still covered by the general sentence of S-1.

### Cover and lock states (`cover_state`, `lock_state`)

Found by trying the cover, lock and light roles on Tuya devices. The cover's `motion` (opening, closing, stopped) could
not say that a cover is closed, so a cover without a `position` (many curtain motors) had no state at all; Tuya
reports `open`, `closed`, `opening` and `closing` for it. `motion` became `cover_state` with those five values, which also
names it the way `alarm_state` and `vacuum_state` are named. It was renamed rather than kept beside a second role because
it had not been used by a released producer. A cover that has a `position` still says whether it is closed by it (K-7).

A lock's `locked` is a boolean, so a bolt that is moving or blocked had no way to be shown; Home Assistant and Matter both
have `locking`, `unlocking`, `jammed`, and a released latch. `lock_state` is a read-only companion (K-8) and does not replace
`locked`, which is still what is written and what makes the composite (K-6): a state alone is not a control.

### Locks operated by command (`lock`, `unlock`)

Found by the Zigbang door lock (a Korean Wi-Fi door lock, local through zigbang-relay). It reports whether it is locked
and whether the bolt is jammed, and it can be unlocked remotely by a command (open, with a key it holds), but there is no
command to lock it: it locks itself a few seconds after the door closes. A writable `locked` would have said it can be
locked, and answering every `true` with `unsupported` is the lock that answers commands with an error that K-6 was written
against. A read-only `locked` gave no lock at all.

The actions became triggers, as a cover's `open` and `close` are beside its `position` (K-2): a lock is formed by a
writable `locked` or by either trigger, and an action the lock has no way to do is not offered (K-9). A write of `locked`
remains the form for a lock whose wire is a state; a lock may have both. Only `unlock` is guarded by S-1: locking a door
from afar is not what S-1 protects against. Home Assistant's lock entity has no flag for "unlock only", so the Home
Assistant consumer refuses the lock service there; Homey's `locked` capability is the same.

### Event data

Found by the Zigbang door lock. Its activity record says not only that the door was unlocked but how (fingerprint,
code, card, remote) and with whose key, and that a key was added or removed and which. An `event` carried only its kind,
so the rest had to become properties (`last_user`, `last_method`). Those are state, retained per topic: they arrive
separately from the occurrence, a consumer can see the occurrence before or after them, and the second of two quick
unlocks overwrites the first's. Who and how belong to the occurrence.

`data` declares the fields in the descriptor, typed like properties, so a consumer knows them before the first
occurrence (Homey needs Flow tokens up front) and can check them. It is flat: each field is a single value of a property
type, which is all the lock needed and keeps structured values out of the model (section 3). Data is not a timestamp:
the occurrence still is its time. On MQTT the kind and data must arrive together, so an event that declares data sends one
JSON object; the kind of an event without data stays a bare string, and nothing changes for those.

