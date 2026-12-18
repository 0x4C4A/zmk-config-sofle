# ZMK Wired Split Debug Session — 2026-03-16

Continuation of 2026-03-15 session. See also `debug-session-2026-03-15.md`.

## Status
- Right (central): working — own keys produce HID output
- Left (peripheral): **still no key output** despite firmware fix, correct UART mode, TRRS connected

---

## What is confirmed working (software)

### Fix 1: UART async/interrupt mode conflict (right side) — CONFIRMED FIXED
The `studio-rpc-usb-uart` snippet sets `UART_INTERRUPT_DRIVEN=y`, which blocks `UART_0_ASYNC`.
Default wired split mode was async — so UART callbacks never fired.
**Fix:** `CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y` in `config/sofle.conf`.

### Fix 2: SYS_INIT ordering race (left side) — APPLIED
`zmk_split_wired_peripheral_init` must run BEFORE `peripheral_init` to set the IRQ callback
before `uart_irq_rx_enable` is called (otherwise ISR fires with null callback).

**Fix:** Changed `SYS_INIT(zmk_split_wired_peripheral_init, APPLICATION, CONFIG_KERNEL_INIT_PRIORITY_DEFAULT)` →
`SYS_INIT(zmk_split_wired_peripheral_init, APPLICATION, 39)` in
`../zmk/app/src/split/wired/peripheral.c`.

**Verified via ELF:** `__init_zmk_split_wired_peripheral_init` @ `0x3120c` (first),
`__init_peripheral_init` @ `0x31214` (second). CMakeLists.txt already had wired
subdir before peripheral.c, so link order was correct anyway — but priority 39 is
a cleaner explicit guarantee.

---

## Left peripheral software path — traced and appears correct

### Init sequence (after fix)
```
PRE_KERNEL_1: uart_nrfx_uarte driver init
  → nrf_uarte_enable, STARTRX triggered, TXSTOPPED event set
  → pm_device_driver_init → device ACTIVE

APPLICATION 39: zmk_split_wired_peripheral_init
  → device_is_ready(uart0) ← must succeed
  → pm_device_action_run(SUSPEND) ← saves rx_irq_enabled=false, stops RX, disables UARTE
  → uart_irq_callback_user_data_set(uart, serial_cb, NULL) ← registers ISR callback

APPLICATION 40: peripheral_init
  → select_first_available_transport()
  → wired_peripheral found (no get_status → always available)
  → split_peripheral_wired_set_enabled(true)
  → begin_rx():
      pm_device_action_run(RESUME) → uarte_periph_enable:
        nrf_uarte_enable, poll_in_byte buffer set, STARTRX triggered
        rx_irq_enabled=false → does NOT enable ENDRX interrupt yet
      uart_irq_rx_enable(uart) → nrf_uarte_int_enable(ENDRX_MASK)
        ← RX interrupt now enabled
```

### Key press TX path (full-duplex interrupt mode)
```
key pressed
→ kscan detects (matrix GPIO scan)
→ zmk_position_state_changed event
→ split_peripheral_listener
→ zmk_split_peripheral_report_event (checks active_transport != NULL)
→ split_peripheral_wired_report_event
→ builds event_envelope (16 bytes total for key press):
    msg_prefix:    5 bytes (magic "ZmKw" + payload_size=7)
    event_payload: 7 bytes (source=0, type=KEY_POSITION, pos+pressed)
    msg_postfix:   4 bytes (CRC32)
→ ring_buf_put(chosen_tx_buf, envelope, 16)
→ begin_tx() → uart_irq_tx_enable(uart):
    tx_irq_enabled=true, nrf_uarte_int_enable(TXSTOPPED_MASK)
    TXSTOPPED already set → ISR fires immediately

ISR (uarte_nrfx_isr_int):
→ txstopped=true → fifo_fill_lock=0, calls serial_cb

serial_cb:
→ uart_irq_tx_complete → returns 32 (tx_buff_size), clears fifo_fill_lock
→ ring_buf not empty → don't disable TX
→ uart_irq_tx_ready → returns 32
→ zmk_split_wired_fifo_fill:
    ring_buf_get_claim(16 bytes)
    uart_fifo_fill(dev, buf, 16):
      atomic_cas(lock 0→1) succeeds
      tx_start: TXSTOPPED cleared, DMA STARTTX triggered
    ring_buf_get_finish(16) → ring_buf empty → loop exits

DMA completes → TXSTOPPED fires → ISR again:
→ tx_irq_enabled=true, TXSTOPPED=true → serial_cb
→ ring_buf empty → uart_irq_tx_disable (disable_tx_irq=true)
→ TXSTOPPED interrupt disabled
```

### Central RX path (right side)
```
uart0 RX (P0.08) receives 16 bytes, one byte per ENDRX DMA cycle
→ ENDRX fires for each byte → central serial_cb → uart_irq_rx_ready
→ zmk_split_wired_fifo_read → uart_fifo_read → reads poll_in_byte
→ re-triggers STARTRX for next byte
After all 16 bytes accumulated in rx_buf:
→ zmk_split_wired_fifo_read submits publish_events work
→ publish_events_work → zmk_split_wired_get_item → validates CRC
→ zmk_split_transport_central_peripheral_event_handler
→ raise_zmk_position_state_changed → USB HID
```

**All code paths analyzed and appear correct.**

---

## Left peripheral confirmed config state

From `build/left/zephyr/.config`:
```
CONFIG_ZMK_SPLIT=y
CONFIG_ZMK_SPLIT_WIRED=y
CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y
# CONFIG_ZMK_SPLIT_WIRED_UART_MODE_ASYNC is not set
CONFIG_UART_INTERRUPT_DRIVEN=y
CONFIG_UART_0_INTERRUPT_DRIVEN=y
CONFIG_UART_0_ENHANCED_POLL_OUT=y   ← PPI ENDTX→STOPTX shortcut
# CONFIG_UART_0_ASYNC is not set    ← correct, not blocked
CONFIG_UART_NRFX_UARTE_LEGACY_SHIM=y
CONFIG_UART_0_NRF_TX_BUFFER_SIZE=32
CONFIG_PM_DEVICE=y
# CONFIG_PM_DEVICE_RUNTIME is not set
CONFIG_DT_HAS_ZMK_WIRED_SPLIT_ENABLED=y
# CONFIG_ZMK_SPLIT_ROLE_CENTRAL is not set  ← is peripheral
CONFIG_ZMK_IDLE_TIMEOUT=30000
CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=900000   ← 15 min, not a concern for testing
```

Pin assignments (confirmed, no conflicts):
- uart0 TX: P0.06 (D1) — goes to TRRS
- uart0 RX: P0.08 (D0) — comes from TRRS
- kscan rows: D5/D6/D7/D8/D9 = P0.24/P1.00/P0.11/P1.04/P1.06
- kscan cols: D10/D14/D15/D16/D18/D19 = P0.09/P1.11/P1.13/P0.10/P1.15/P0.02
- No kscan pin overlaps with uart0

---

## Remaining suspects (ranked by likelihood)

### 1. HARDWARE: TRRS cable does not carry D0/D1 serial data (MOST LIKELY)

The standard Sofle PCB (v1/v2 by Josef Adamcik) was designed for QMK with Pro Micro.
QMK uses UART serial on D0/D1, which ARE connected through TRRS on that PCB.

**However:** ZMK builds of the Sofle with nice!nano typically use BLE wireless.
If this specific PCB build was wired for BLE-only, the TRRS might carry only GND+VCC
(no serial data), or be connected to I2C pins (D2/D3) instead of D0/D1.

**To diagnose:** Check PCB schematic or TRRS jack pin assignments.
Probe P0.06 (TX) with oscilloscope when pressing a key — should see UART activity.

### 2. SOFTWARE: tx_start PM state check silently drops TX

In `uart_nrfx_uarte.c` `tx_start()`:
```c
#if defined(CONFIG_PM_DEVICE) && !defined(CONFIG_PM_DEVICE_RUNTIME)
    if (state != PM_DEVICE_STATE_ACTIVE) { return; }
#endif
```
If uart0 is somehow not ACTIVE when TX fires, data is silently dropped.
After `begin_rx()` resumes the device, it should be ACTIVE. But if something
re-suspends it between resume and the first key press, TX would fail silently.

**To diagnose:** Check if `pm_device_action_run(RESUME)` in `begin_rx()` returns 0.
(Currently return value is ignored in both central.c and peripheral.c.)

### 3. SOFTWARE: uart_irq_callback_user_data_set fails

In `zmk_split_wired_peripheral_init`:
```c
int ret = uart_irq_callback_user_data_set(uart, serial_cb, NULL);
if (ret < 0) {
    LOG_ERR("...");
    return ret;  ← init fails if this errors
}
```
If the callback isn't set, serial_cb is never called. This would be logged as error,
but we have no log output to see.

**To diagnose:** Enable logging to see init errors.

---

## Diagnostic next steps

### A. Switch to polling mode (easiest — no hardware needed)

Change `config/sofle.conf`:
```
# CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT is not set
CONFIG_ZMK_SPLIT_WIRED_UART_MODE_POLLING=y
```

Polling mode uses `uart_poll_out` (blocking byte-by-byte TX, no DMA/interrupts) and
a 10-tick timer for RX. Much simpler code path. If polling works → interrupt mode
has a bug. If polling also fails → almost certainly hardware (TRRS).

Note: Polling mode is slower (~1ms/byte vs DMA) but fine for diagnostics.

### B. Enable USB logging on right (central) side

Add `config/sofle_right.conf` (ZMK picks this up for right-only builds):
```
CONFIG_ZMK_USB_LOGGING=y
```

Then connect serial monitor (115200 baud) to the right keyboard's USB CDC ACM
device (separate from ZMK Studio port) to see ZMK log output. This will show
if the central is receiving any UART data from the left.

**Caveat:** `ZMK_USB_LOGGING` selects `USB_UART_CONSOLE` which was removed in
Zephyr 3.0. ZMK's Zephyr may silently ignore this. Also need to add CDC ACM UART
DTS node to `sofle_right.overlay` for the console:
```dts
/ {
    chosen {
        zephyr,console = &cdc_acm_console;
        zephyr,shell-uart = &cdc_acm_console;
    };
};
&zephyr_udc0 {
    cdc_acm_console: cdc_acm_console {
        compatible = "zephyr,cdc-acm-uart";
    };
};
```

### C. Physical verification

Probe uart0 TX line (P0.06 / D1 pin on left nice!nano) with oscilloscope.
Press a key and observe whether UART signal appears. If nothing: either
kscan isn't detecting keys, or TX is silently failing. If signal present but
right side doesn't respond: TRRS doesn't carry this pin.

---

## Files changed this session

| File | Change |
|------|--------|
| `../zmk/app/src/split/wired/peripheral.c` | `SYS_INIT` priority: 40 → 39 |
| `config/sofle.conf` | Added `CONFIG_ZMK_SPLIT_WIRED_UART_MODE_INTERRUPT=y`, `CONFIG_ZMK_SLEEP=y` |
| `config/sofle_left.overlay` (new) | uart0 enable + wired_split DT node |
| `config/sofle_right.overlay` (new) | uart0 enable + wired_split DT node (identical to left) |

## Build commands

```bash
cd /home/x4c4a/Research/zmk/build/left && ~/py-venv-zmk/bin/west build --cmake-only && ninja
cd /home/x4c4a/Research/zmk/build/right && ~/py-venv-zmk/bin/west build --cmake-only && ninja
```

UF2 outputs:
- Left: `../zmk/build/left/zephyr/zmk.uf2`
- Right: `../zmk/build/right/zephyr/zmk.uf2`

## Key ZMK source files

| File | Purpose |
|------|---------|
| `../zmk/app/src/split/wired/peripheral.c` | **MODIFIED** — wired peripheral transport |
| `../zmk/app/src/split/wired/central.c` | Wired central transport |
| `../zmk/app/src/split/wired/wired.c` | Shared UART helpers (fifo_fill, fifo_read, poll) |
| `../zmk/app/src/split/wired/Kconfig` | UART mode choice (interrupt/async/polling) |
| `../zmk/app/src/split/wired/Kconfig.defaults` | Default values for wired split config |
| `../zmk/app/src/split/peripheral.c` | Generic peripheral transport framework |
| `../zmk/app/src/split/central.c` | Generic central transport framework |
| `../zmk/zephyr/drivers/serial/uart_nrfx_uarte.c` | nRF52840 UARTE driver |
| `../zmk/app/src/split/wired/wired.h` | Message envelope structures |
| `../zmk/app/boards/shields/sofle/sofle_left.overlay` | Shield col-gpios (ZMK source) |
| `../zmk/app/module/boards/nicekeyboards/nice_nano/arduino_pro_micro_pins.dtsi` | Pin mapping |
| `../zmk/app/module/boards/nicekeyboards/nice_nano/nice_nano-pinctrl.dtsi` | uart0 pins |
