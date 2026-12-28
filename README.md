# ESPHome firmware for the Tuya WG-PCB68-V7 door sensor (CB3S / BK7231N)

Local, cloud-free [ESPHome](https://esphome.io) firmware for a generic battery-powered Wi-Fi door sensor sold on AliExpress. It replaces the stock Tuya firmware and reports to Home Assistant over MQTT.

The configuration is the result of disassembling the stock firmware binary of the board shown below.

| Top | Bottom |
|---|---|
| ![Top side of the board](images/pcb_top.jpg) | ![Bottom side of the board](images/pcb_bottom.jpg) |

## Is this your board?

These sensors look alike from the outside, so open the case and compare:

- main board marked `WG-PCB68-V7`, date code `20240314`
- Wi-Fi module `CB3S` (BK7231N, 2 MB flash)
- stock firmware `oem_bk7231n_gate_magnet` 1.0.10

Other revisions may use different pins.

## Pinout

These pins match the hardware settings stored by the stock firmware.

| Pin | Function | Stock setting | Notes |
|---|---|---|---|
| P22 | Door contact | `basic_pin_pin`, active level 1 | Wakes the chip on every change |
| P20 | Button | `bt_pin`, active level 0 | Pulled up, wakes the chip |
| P23 | Battery voltage (ADC) | `samp_pin` | Divider ratio assumed to be 2.0 |
| P14 | Battery divider enable | `samp_sw_pin`, active level 1 | On only while measuring |
| P26 | Status LED | `status_led_pin`, active level 1 | Lit in maintenance mode |

The stock firmware treats 1.8 V as an empty battery and 3.0 V as a full one.

## Features

- Deep sleep between events. The chip wakes on a door change, a button press or an 8-hour heartbeat.
- Short door pulses are not lost. If the door has already returned to its previous state by the time the chip is up, both changes are replayed over MQTT.
- Retained states and discovery, so entities survive a Home Assistant restart while the sensor sleeps.
- Battery voltage measured before Wi-Fi starts, when the battery is at rest.
- Retries after 5 min, 30 min and 2 h if the network or broker is down, then back to the heartbeat.
- Maintenance mode that keeps the device awake for over-the-air updates.

### Entities

| Entity | Type | Description |
|---|---|---|
| Door | binary sensor | On = open |
| Openings | sensor | Opening counter, kept across sleep |
| Battery, Battery Voltage | sensor | Percentage and volts |
| Connect Time | sensor | Seconds from boot to MQTT connection |
| Wake Reason | text sensor | `door`, `button`, `timer` or `power-on` |
| Maintenance Mode | switch | Keeps the device awake for up to 15 minutes |

## Installation

You need ESPHome 2026.12.2 or newer, an MQTT broker, Home Assistant with the MQTT integration, a 3.3 V USB-to-UART adapter and a stable 3.3 V supply.

### 1. Configure

```sh
cp secrets.example.yaml secrets.yaml
```

Fill in `secrets.yaml`. In `door_sensor_cb3s.yaml`, set `name`, `friendly_name` and `mqtt_prefix`. Each sensor needs its own `name`, `mqtt_prefix` and static IP address.

### 2. Wire up

Remove the batteries first. The pads are on the bottom side:

| Board pad | Connect to |
|---|---|
| `TXD1` | Adapter RX |
| `RXD1` | Adapter TX |
| `GND1` | Ground of the adapter and the supply |
| `3V1` | 3.3 V supply |
| `RST` | Touch to ground to reset the chip |

The pad functions are read from the board markings, so check them with a multimeter before applying power. The regulator on a USB-to-UART adapter is often too weak for this chip. See the [LibreTiny guide for BK72xx](https://docs.libretiny.eu/docs/platform/beken-72xx/) for details.

### 3. Back up the stock firmware

```sh
pip install ltchiptool
ltchiptool flash read bk7231n stock_backup.bin
```

When the tool starts connecting, touch `RST` to ground briefly. Keep the backup private: it contains the unique keys of your device and, if the sensor was ever paired, may contain your Wi-Fi password.

### 4. Flash

```sh
pip install esphome
esphome run door_sensor_cb3s.yaml
```

Choose the serial port and reset the chip the same way.

### 5. Calibrate

- **Door direction:** if open and closed are swapped, set `door_inverted: "true"`.
- **Battery voltage:** measure the battery with a multimeter and set `battery_multiply` to `measured / reported * 2.0`.
- **Battery percentage:** the curve is approximate and meant for two alkaline AAA cells. Adjust it for NiMH.

## Updating over the air

The sensor is asleep almost all the time, so put it into maintenance mode first:

- hold the button for 3 seconds, or
- turn on **Maintenance Mode** in Home Assistant. The command is retained and applies on the next wake.

The LED stays lit while the mode is active. Then run `esphome run door_sensor_cb3s.yaml` again.

OTA updates have no password by default. To add one, set `password` under `ota:` in the configuration.

## Known limitations

- The polarity of P22 (high = open) and the divider ratio of 2.0 are assumptions. Check both on your board.
- Wake detection reads BK7231N registers directly, because LibreTiny does not report which pin woke the chip. It will not work on other chips.
- The `Door` entity name is tied to the MQTT topic used by the `replay_missed_pulse` script. Rename both together.

## Repository contents

| Path | Contents |
|---|---|
| `door_sensor_cb3s.yaml` | ESPHome configuration |
| `secrets.example.yaml` | Template for `secrets.yaml` |
| `images/` | Board photos, with the module's serial number and QR code masked |
| `firmware/` | Stock firmware dump for reference, with device data removed |

The dump in `firmware/` keeps only the bootloader and the application. Everything from offset `0x12A000` is blank, including the device keys. Do not flash it as a full image: it would erase data that is unique to your device. Use your own backup to go back to stock.

## Disclaimer

This is an unofficial project, not affiliated with Tuya or the board manufacturer. The stock firmware belongs to its respective owners. Flash at your own risk.
