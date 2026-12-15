# Try IL over MQTT by hand

A device you play yourself with `mosquitto_pub` and `mosquitto_sub`: register it, report its state,
receive commands, and remove it. Any IL consumer on the same broker and prefix shows it (Home
Assistant's ildevice integration, Homey's IL Device app, …). The rules are in
[il-mqtt.md](../il-mqtt.md).

Set the broker and prefix once (leave out `-u`/`-P` if the broker has no login):

```sh
B="-h 192.168.1.10 -p 1883 -u user -P pass"
P=il
```

## 1. Register

The descriptor, retained, on `<prefix>/<id>` (M-1). This one is a dimmable lamp:

```sh
mosquitto_pub $B -r -q 1 -t $P/demo-lamp -m '{"il":0,"id":"demo-lamp","source":"demo","kind":"light","label":"Demo lamp","props":{"available":{"type":"binary","role":"available"},"power":{"type":"binary","rw":true,"role":"on"},"brightness":{"type":"number","rw":true,"role":"brightness","unit":"%","min":1,"max":100}}}'
```

The consumer lists the device now; add it there.

## 2. Report state (monitoring)

Each value, retained, on `<prefix>/<id>/<prop>` (M-7). Until `available` is `true` the device shows as
unavailable:

```sh
mosquitto_pub $B -r -q 1 -t $P/demo-lamp/available -m true
mosquitto_pub $B -r -q 1 -t $P/demo-lamp/power -m true
mosquitto_pub $B -r -q 1 -t $P/demo-lamp/brightness -m 40
```

Change a value and the consumer follows: this is how a real device reports a change made on the
device itself.

## 3. Receive commands (control)

Switch the lamp or move its dimmer in the consumer. The command arrives on
`<prefix>/<id>/<prop>/set`, never retained (M-9):

```sh
mosquitto_sub $B -v -t "$P/demo-lamp/+/set"
# il/demo-lamp/power/set false
# il/demo-lamp/brightness/set 75
```

A producer applies the command and then reports the new state; until it does, the consumer keeps
the last reported value. Play the device by answering:

```sh
mosquitto_pub $B -r -q 1 -t $P/demo-lamp/power -m false
```

To refuse a command instead, publish on `<prefix>/<id>/reject` (il-messages.md):

```sh
mosquitto_pub $B -q 1 -t $P/demo-lamp/reject -m '{"prop":"power","code":"unavailable","reason":"busy"}'
```

## 4. Remove

Clear the retained values first, then the descriptor (M-11):

```sh
for prop in available power brightness; do mosquitto_pub $B -r -q 1 -t $P/demo-lamp/$prop -n; done
mosquitto_pub $B -r -q 1 -t $P/demo-lamp -n
```
