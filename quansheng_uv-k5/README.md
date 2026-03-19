# Quansheng UV-K5 / UV-K5 (8)

This document contains information on where to find tools, firmwares and CHIRP drivers for the Quansheng UV-K5 radio. The UV-K5 (8) model is compatible with aforementioned model since the hardware differences are minimal. Also, here are documented some quirks with this radio model.

## Quirks

### Motherboard versions

There are two widely available versions of the UV-K5 motherboard and some reports of a third version. Issue is that v2 is relatively new while v1 is already heavily hacked on and has a large community.

There is one firmware port for v2 but it's not the most popular firmware, rather a fork of it.

## Firmwares

| Firmware developer | Link                                                        | Motherboard version | Note                                                                    | Tested |
| ------------------ | ----------------------------------------------------------- | ------------------- | ----------------------------------------------------------------------- | ------ |
| egzumer            | [link](https://github.com/egzumer/uv-k5-firmware-custom)    | v1                  | og cool firmware, not much activity                                     | ✅     |
| armel              | [link](https://github.com/armel/uv-k5-firmware-custom)      | v1                  | fork of egzumer, multiple variants for various use cases, pretty active | ❌     |
| muzkr              | [link](https://github.com/muzkr/uv-k5-firmware-custom)      | v2                  | port of armel for v2                                                    | ✅     |
| armel              | [link](https://github.com/armel/uv-k1-k5v3-firmware-custom) | v3                  | looks like a port for v3                                                | ❌     |

## Tools

To flash the firmware there is several tools you could use.

- [K5TOOL](https://github.com/qrp73/K5TOOL) - for flashing using a cli tool
- [UVMOD](https://whosmatt.github.io/uvmod/) - for flashing from a web browser (you'll probably need a chromium based browser)
- [UV-K5 V3 & UV-K1 Web Tool](https://armel.github.io/uvtools2/) - for flashing v3 motherboards

## How to flash

In order to flash the radio, you need to enter the flashing mode. Steps to do it are the following:

1. Turn off the radio.
2. Press and hold the PTT button.
3. Turn on the radio.
4. Once the flashlight is turned on (indicator for the flashing mode... obviously), release the PTT button.
