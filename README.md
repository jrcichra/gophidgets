# gophidgets

Go bindings for the [Phidgets](https://www.phidgets.com/) `libphidget22` C
library. One Go type per channel class (temperature sensor, voltage input,
digital output, RFID, ...), with the library's getters, setters and event
callbacks as methods, and library errors as typed Go errors.

It talks to Phidgets plugged in over USB or reached over the network (a VINT
hub's IP), using the same calls either way.

See [CHANGELOG.md](CHANGELOG.md) for what changed and when.

## Install

```
go get github.com/jrcichra/gophidgets/phidgets
```

## Requirements

These are CGO bindings, so you need a C toolchain and `libphidget22` (headers
and library) installed where you build and run.

Use a current `libphidget22`: some classes (Motor Velocity Controller, Current
Output and a few other APIs) only exist in the 1.26.x generation and older
installs fail to compile them. CI builds it from Phidgets' source tarball:

```
sudo apt install -y libusb-1.0-0-dev
wget https://www.phidgets.com/downloads/phidget22/libraries/linux/libphidget22.tar.gz
tar zxvf libphidget22.tar.gz && cd libphidget22*
./configure --prefix=/usr && make -j"$(nproc)" && sudo make install
```

## Quick start

Read a temperature sensor that sits on port 0 of a network hub:

```go
package main

import (
	"fmt"
	"time"

	"github.com/jrcichra/gophidgets/phidgets"
)

func main() {
	// Network hubs have to be registered once, before opening channels on them.
	phidgets.AddServer("hub", "10.0.0.50", 5661, "", 0)

	t := phidgets.PhidgetTemperatureSensor{}
	t.Create()
	t.SetIsRemote(true) // omit for a USB device
	t.SetDeviceSerialNumber(11111)
	t.SetHubPort(0)
	if err := t.OpenWaitForAttachment(2 * time.Second); err != nil {
		panic(err)
	}
	defer t.Close()

	for {
		c, err := t.GetValue() // degrees Celsius
		if err != nil {
			panic(err)
		}
		fmt.Printf("%.1f F\n", c*9.0/5.0+32)
		time.Sleep(5 * time.Second)
	}
}
```

## How it works

1. `Create()` a channel of the type you want, then say which one with
   `SetDeviceSerialNumber`, `SetHubPort`, `SetChannel` and `SetIsRemote`.
   Voltage inputs on a hub port directly (no interface board) also need
   `SetIsHubPortDevice(true)`.
2. `Open()` returns at once; `OpenWaitForAttachment(timeout)` waits until the
   channel is attached or returns an error that matches `phidgets.ErrTimeout`.
3. Call the getters and setters, or register callbacks such as
   `SetOnTemperatureChangeHandler`, `SetOnAttachHandler`, `SetOnDetachHandler`
   and `SetOnErrorHandler`. Callbacks run on the library's own thread, so keep
   them short and don't call back into the channel from inside one.
4. `Close()` when finished.

`phidgets.NewPhidgetManager()` instead watches for whatever is connected: its
`ListPhidgets()` returns each attached channel wrapped in its own class, and
detached channels drop out of the list.

`VoltageInput` and `VoltageRatioInput` expose both the raw `GetVoltage` /
`GetVoltageRatio` and the sensor-aware `GetSensorValue`; which one is right
depends on the hardware, so they are separate methods.

### Errors

Failed calls return a `*phidgets.PhidgetError` with the `EPHIDGET_*` code
(`Code()`) and the library's message. Match the common cases with `errors.Is`:

```go
if errors.Is(err, phidgets.ErrTimeout) { /* not attached in time */ }
```

Also available: `ErrUnknownValue`, `ErrNotAttached`, `ErrClosed`,
`ErrUnsupported`, `ErrInvalidArg` and `ErrFailSafe`.

## Supported devices

Every channel class in `libphidget22` has a Go type:

- [x] Accelerometer
- [x] BLDC Motor
- [x] Capacitive Touch
- [x] Current Input
- [x] Current Output
- [x] Data Adapter
- [x] DC Motor
- [x] Dictionary
- [x] Digital Input
- [x] Digital Output
- [x] Distance Sensor
- [x] Encoder
- [x] Firmware Upgrade
- [x] Frequency Counter
- [x] Generic
- [x] GPS
- [x] Gyroscope
- [x] Hub
- [x] Humidity Sensor
- [x] IR
- [x] LCD
- [x] LED Array
- [x] Light Sensor
- [x] Magnetometer
- [x] Motor Position Controller
- [x] Motor Velocity Controller
- [x] PH Sensor
- [x] Power Guard
- [x] Pressure Sensor
- [x] RC Servo
- [x] RFID
- [x] Resistance Input
- [x] Sound Sensor
- [x] Spatial
- [x] Stepper
- [x] Temperature Sensor
- [x] Voltage Input
- [x] Voltage Ratio Input
- [x] Voltage Output

## License

MIT, see [LICENSE](LICENSE).
