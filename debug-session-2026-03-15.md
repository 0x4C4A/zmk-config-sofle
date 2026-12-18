# ZMK Wired Split Debug Session — 2026-03-15

## Status
- Right (central) working after fix
- Left (peripheral) not working — investigation ongoing

---

## Hardware
- Board: nice!nano v2 (nRF52840) on both halves
- Shield: sofle (left/right)
- Split: wired over TRRS cable, uart0 (TX=P0.06/D1, RX=P0.08/D0)
- Right = central (USB connected, ZMK Studio)
- Left = peripheral

---

## What was changed (uncommitted local state)

### `config/sofle.conf` (modified)
Added:
```
CONFIG_ZMK_BLE=n
CONFIG_ZMK_SLEEP=y
CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y   ← fix applied this session
```

### `config/sofle_left.overlay` (new, untracked)
```dts
&spi3 { status = "disabled"; };
&uart0 { status = "okay"; };
/ {
    wired_split: wired_split {
        compatible = "zmk,wired-split";
        device = <&uart0>;
    };
};
```

### `config/sofle_right.overlay` (new, untracked) — identical to left

### `build.yaml` (committed in f9d0fc4)
```yaml
include:
  - board: nice_nano_v2
    shield: sofle_left
    cmake-args: -DCONFIG_ZMK_SPLIT=y -DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=n
  - board: nice_nano_v2
    shield: sofle_right
    snippet: studio-rpc-usb-uart
    cmake-args: -DCONFIG_ZMK_STUDIO=y -DCONFIG_ZMK_SPLIT=y -DCONFIG_ZMK_SPLIT_ROLE_CENTRAL=y
```

---

## Root cause found and fixed (right side)

**Bug:** `studio-rpc-usb-uart` snippet sets `CONFIG_UART_INTERRUPT_DRIVEN=y` globally.

Per `zephyr/drivers/serial/Kconfig.nrfx_uart_instance`:
```kconfig
config UART_0_ASYNC
    depends on UART_ASYNC_API && !UART_0_INTERRUPT_DRIVEN   ← MUTUALLY EXCLUSIVE
```

So on the right (central):
- `UART_INTERRUPT_DRIVEN=y` (from snippet) → `UART_0_INTERRUPT_DRIVEN=y`
- → `UART_0_ASYNC` blocked
- → wired split compiled for async but uart0 was interrupt-only
- → UART async callbacks never fired → no split communication → neither side worked

**Fix applied:** Added `CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y` to `config/sofle.conf`.

This aligns the wired split transport with how uart0 is configured on both sides.
Both sides now have `UART_0_INTERRUPT_DRIVEN=y` and `ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y`.

Build outputs (verified, both build cleanly):
- `../zmk/build/left/zephyr/zmk.uf2`  — peripheral
- `../zmk/build/right/zephyr/zmk.uf2` — central

---

## Remaining issue: left (peripheral) keys not working

After flashing both sides with the new firmware, only the right side works.

### Confirmed config state (left .config)
```
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_WIRED=y
CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y
CONFIG_UART_0_INTERRUPT_DRIVEN=y
CONFIG_UART_0_ENHANCED_POLL_OUT=y
# UART_0_ASYNC is NOT set — correct
```

### Possible causes (not yet ruled out)

1. **Left firmware not reflashed** — most likely first thing to check.
   The left UF2 is at `../zmk/build/left/zephyr/zmk.uf2`.
   Enter bootloader via double-tap reset, then drag-drop or copy the UF2.

2. **TRRS cable not connected / wrong direction**
   UART needs TX↔RX crossing between halves:
   - Left TX (P0.06/D1) → Right RX (P0.08/D0)
   - Left RX (P0.08/D0) ← Right TX (P0.06/D1)
   The standard Sofle PCB routes D0/D1 through TRRS and crosses them.
   Confirm cable is plugged in on both sides.

3. **TRRS on this Sofle build doesn't carry serial data**
   Some nice!nano Sofle builds use TRRS only for power (VCC/GND), not data.
   If D0/D1 aren't routed to the TRRS jack on the PCB, wired split can never work.

4. **PM_DEVICE interaction (less likely)**
   Both sides have `CONFIG_PM_DEVICE=y` and `CONFIG_ZMK_PM_DEVICE_SUSPEND_RESUME=y`.
   The wired split peripheral suspends uart0 during init then resumes in `begin_rx()`.
   The TX path (`begin_tx()`) does NOT explicitly resume the device — could be an issue
   if the device gets re-suspended before a key event is sent. Only relevant after
   the sleep timeout (900s default), not at fresh boot.

5. **SYS_INIT ordering race (unlikely)**
   `zmk_split_wired_peripheral_init` and `peripheral_init` both use
   `APPLICATION, CONFIG_KERNEL_INIT_PRIORITY_DEFAULT`. If `peripheral_init` runs first,
   it calls `set_enabled(true)` → `begin_rx()` → `uart_irq_rx_enable(uart)` before
   the IRQ callback is set. The callback is set shortly after, so this likely resolves
   itself. But worth noting.

### Code flow for peripheral key events (full-duplex interrupt mode)
```
key pressed → kscan detects → split_peripheral_listener
  → zmk_split_peripheral_report_event
  → split_peripheral_wired_report_event
  → puts data in TX ring buffer
  → begin_tx() → uart_irq_tx_enable(uart)
  → serial_cb fires → uart_irq_tx_ready → zmk_split_wired_fifo_fill
  → data sent over UART TX (P0.06)
  → TRRS cable → Right RX (P0.08)
  → central serial_cb → zmk_split_wired_fifo_read
  → publish_events work → zmk_split_transport_central_peripheral_event_handler
  → raise_zmk_position_state_changed → USB HID
```

---

## Build environment
- ZMK source: `../zmk` (main branch)
- Python venv: `~/py-venv-zmk`
- Left build dir: `/home/x4c4a/Research/zmk/build/left`
- Right build dir: `/home/x4c4a/Research/zmk/build/right`

To rebuild:
```bash
cd /home/x4c4a/Research/zmk/build/left && ~/py-venv-zmk/bin/west build --cmake-only && ninja
cd /home/x4c4a/Research/zmk/build/right && ~/py-venv-zmk/bin/west build --cmake-only && ninja
```

---

## Files investigated
- `config/sofle.conf` — user config
- `config/sofle_left.overlay` / `sofle_right.overlay` — wired split DTS
- `config/sofle.keymap` — standard sofle keymap (has bt bindings, ok with BLE=n)
- `build.yaml` — CI build matrix
- `../zmk/app/src/split/wired/peripheral.c` — peripheral wired split impl
- `../zmk/app/src/split/wired/central.c` — central wired split impl
- `../zmk/app/src/split/wired/wired.c` — shared UART helpers
- `../zmk/app/src/split/peripheral.c` — ZMK split transport framework (peripheral)
- `../zmk/app/src/split/central.c` — ZMK split transport framework (central)
- `../zmk/app/src/split/wired/Kconfig` — wired split Kconfig (UART mode choice)
- `../zmk/app/src/split/Kconfig` — split Kconfig (ZMK_SPLIT_WIRED auto-enables from DT)
- `../zmk/zephyr/drivers/serial/Kconfig.nrfx_uart_instance` — KEY FILE showing UART_0_ASYNC/INTERRUPT_DRIVEN mutex
- `../zmk/app/src/pm.c` — ZMK PM device suspend/resume on sleep
- `../zmk/app/snippets/studio-rpc-usb-uart/` — Studio snippet (sets UART_INTERRUPT_DRIVEN=y)
- `../zmk/app/module/boards/nicekeyboards/nice_nano/nice_nano-pinctrl.dtsi` — uart0 pins (TX=P0.06, RX=P0.08)
- `../zmk/app/boards/shields/sofle/sofle.dtsi` — shield base (kscan, encoders, OLED)
- `../zmk/app/boards/shields/sofle/sofle_left.overlay` / `sofle_right.overlay` — shield overlays (col-gpios, encoders)
