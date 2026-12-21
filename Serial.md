# Serial
## Version 1.003
### Author: Arnaud Cassone © Artcraft Visuals

>[CKUI](https://github.com/CraftKontrol/CKUI/wiki) > [Sensors](https://github.com/CraftKontrol/CKUI/wiki/Sensors) > [Serial](https://github.com/CraftKontrol/CKUI/wiki/Serial)

This module exchanges text messages with an Arduino, an ESP32, or any serial device, **in both directions**.
The communication runs in the background: a device that is off never blocks TouchDesigner, and the link comes back by itself.

## Choose the connection

| Connection | Devices | Device |
|------------|---------|--------|
|Bluetooth|HC-05, HC-06, ESP32|Address of the device|
|Bluetooth LE|Nano 33 BLE, Nano 33 IoT, Uno R4 WiFi, ESP32, HM-10|Address of the device|
|USB|Any Arduino on a cable|Port, for example `com3`|
|Network|ESP32 with Wi-Fi, or any TCP server|`address:port`, for example `192.168.1.50:8080`|

> note: the Arduino Nano 33 BLE has only Bluetooth LE, it does not work with *Bluetooth*.

### Bluetooth
1. In Windows, *Settings*, *Bluetooth*, add the device. The code of a HC-06 is usually `1234`.
2. Press **Refresh Devices**, and choose the device in **Device**. You can also type its address.
3. Turn **Active** on. **State** becomes *Connected*.

### Bluetooth LE
1. Press **Install Bluetooth LE**, only once for each project. The library is copied in the project, in `Assets/Libs/BluetoothLE`: it works without internet on the exhibition computer.
2. Press **Refresh Devices** and wait 5 seconds, then choose the device. You do not need to add it in Windows.
3. Turn **Active** on.

### USB
Choose the port, and the same **Baud Rate** as `Serial.begin` in the Arduino. Close the Serial Monitor of the Arduino IDE: only one program can use the port.

## Messages
One message for each line, with the same format in both directions: `name value`.

### From the Arduino
```cpp
Serial.print("distance ");
Serial.println(42.5);
```
- `op.Sensors.op('Serial1/out1')` is a CHOP. It starts with `connected` (1 or 0), then has one channel for each name: `distance`.
- `distance:42.5`, `x 1, y 2` and only `42.5` (channel `value`) work too.
- Any other text, `Ready` for example, goes to the table `op.Sensors.op('Serial1/out2')`.
- When the link is lost, the channels keep their last value: use `connected` to know it.

### To the Arduino
From a script:
```python
op.Sensors.op('Serial1').Send('led 1')
```
`Send` returns False when the device is not connected. The message is not kept for later, so that a relay does not move by surprise when the link comes back.

With **Send CHOP**, each channel that changes is sent by itself, without code. **Send Rate** limits the number of messages.

## Arduino examples
In the library, `TOX/Inputs/Serial/Arduino`:
- `Serial_Example`: HC-05, HC-06 or USB,
- `Serial_BLE_Example`: Bluetooth LE, with the library *ArduinoBLE*.

## Several devices
Copy the component in the Sensors module: `Serial1`, `Serial2`... Each one has its own settings.

## Lost device
A message is written in the Logger and shown in the UI when the link is cut. A device that says nothing is not lost. To change this, set **Lost After**: 5 = lost after 5 seconds without a message.

## Troubleshooting
- **Not connected, the device did not respond:** it is off, too far, or already connected to another computer or phone.
- **Connected, but no channel:** each message must end with a new line. Use `println`.
- **Strange characters:** the baud rate is not the same on both sides.
- **The Bluetooth LE device is not in the list:** another device is maybe connected to it. It is then hidden.

## Parameters
| Parameter | Type | Description |
|----------------------|------|---------------------------------|
|Active|Toggle|Connects to the device, and connects again if the link is lost|
|Connection|Menu|Bluetooth: HC-05, HC-06, ESP32. Bluetooth LE: Nano 33 BLE, ESP32, HM-10. USB: cable. Network: TCP, ESP32 with Wi-Fi|
|State|Str|State of the link|
|Device|StrMenu|Bluetooth: address of the device, pair it in Windows first. USB: port. Network: address:port, for example 192.168.1.50:8080|
|Refresh|Pulse|Updates the menu Device. Bluetooth LE: searches during 5 seconds|
|Baudrate|Int|USB only, same value as Serial.begin in the Arduino|
|Installble|Pulse|Installs the Bluetooth LE library in the project folder. Only once, needs internet|
|Silence|Float|The sensor is lost when nothing is received during this time, in seconds. 0 = only when the link is cut|
|Message|Str|Text to send|
|Send|Pulse|Sends Message to the device|
|Sendchop|CHOP|Each channel that changes is sent: "name value"|
|Sendrate|Int|Send CHOP: maximum number of times per second. At 9600 bauds, about 60 short lines per second|
