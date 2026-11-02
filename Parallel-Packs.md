# Parallel Packs

RS485 works well for a single Seplos pack. Parallel stacks are different: the Seplos V2 firmware does not expose per-pack telemetry reliably over RS485, so readings can be stale, duplicated or attributed to the wrong pack.

## What works

- **One entry per pack**, each on its own adapter (USB-RS485 or a dedicated Telnet bridge). Set the matching DIP/battery address for each entry.
- Multiple entries are supported; each pack gets its own device and settings device.

## What does not work reliably

- Several packs chained on **one** RS485 bus with a single adapter.
- Addresses beyond `0x00` on firmware that ignores the address byte.
- Expecting pack-level data from the stack's master address.

## Recommended alternative

For true per-pack data from a parallel stack, use an ESP32 running the BLE component:

**[flip555/seplos-v2-esp32-ble](https://github.com/flip555/seplos-v2-esp32-ble)** — Seplos V2 over Bluetooth LE on an ESP32. It talks to each pack's BLE interface directly and does not depend on the RS485 bus.

## Troubleshooting

- Verify the battery address with the vendor tool before adding the entry.
- Use one adapter per pack if readings look mixed.
- If only `0x00` answers, the pack may not honour its DIP address over RS485; leave it at `0x00` and use one adapter per pack.
