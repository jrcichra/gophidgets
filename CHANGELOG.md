# Changelog

## 2026-10-01

### Added
- Every remaining libphidget22 channel class: `MotorPositionController`,
  `MotorVelocityController`, `CurrentOutput`, `RFID`, `Hub`, `IR`, `PowerGuard`,
  `LEDArray`, `Dictionary`, `FirmwareUpgrade`, `DataAdapter` and `Generic`. Each
  can be registered by the `PhidgetManager`.
- The rest of the `PhidgetLCD` API: framebuffers, font sizes, bitmaps, backlight
  and contrast limits.
- The rest of the base `Phidget` API:
  - device identity and firmware info
  - channel class and persistence
  - hub identity and port-speed / VINT-speed settings
  - data rate and data interval
  - server info and local/channel state
  - property-change handlers, reboot, and label/flash writes
- `Open()`, attach, detach and error handlers on the base `Phidget`.
- State handlers on `DigitalInput`, distance handlers on `DistanceSensor`, and a
  fix-state handler on `GPS` that now reports a true/false fix.
- `DigitalOutput` duty-cycle and LED-current-limit controls.
- `PhidgetManager` removes detached channels from `ListPhidgets()`, with an
  optional `SetOnDetachHandler`.
- Typed errors: `PhidgetError` carries the `EPHIDGET_*` code, so `errors.Is` can
  match sentinels such as `phidgets.ErrTimeout`. The `EEPHIDGET_*` event codes
  delivered to error handlers are named.

### Changed
- Enums are named Go types (`LCDFont`, `ChannelClass`, `RFIDProtocol`,
  `ErrorEvent`, ...) instead of bare `int`s.
- String getters size their own buffers, and some signatures changed:
  - `Dictionary.Get(key)` and `Dictionary.Scan(start) []string`
  - `RFID.GetLastTag()` now returns a string
  - `IR.GetLastCode()` and `IR.GetLastLearnedCode()`
  - `DataAdapter.SendPacketWaitResponse(data)` and `DataAdapter.I2CComplexTransaction(...)`
- Handler contexts use `runtime/cgo.Handle`; the `go-pointer` dependency is gone.

### Fixed
- The package-level dictionary functions (`AddDictionary`, ...) no longer return
  a non-nil error on success.

## 2025-02-10

### Changed
- `GetSonarReflections()` returns only the `distance` and `amplitude` slices.
  The count is not needed because Go can take the length, and a check now
  validates that both slices are the same length.

## 2022-11-24

### Fixed
- `VoltageInput` and `VoltageRatioInput` `GetValue()` always called
  `getVoltage()` instead of `getSensorValue()`. The functions are now split to
  match the library's names, because the two types are used differently
  depending on the hardware.
