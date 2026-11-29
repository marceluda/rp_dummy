
# Devbuild  changes

## 0.1.1-devbuild (2026-11-27)
  - Calibration of the board read from the EEPROM in every format (`dummy/src/calib.c` / `calib.h`, copied unchanged
    from lock_in+pid 2.2.18): the old layout of 0.9x (format 1, or no header) and the universal formats 5 / 6 of the
    OS 2.x and of the STEMlab 125-14 Gen2 boards. Before, the 40 bytes at 0x0008 were read with the 2013 layout
    whatever the format: on a board recalibrated with the OS 2.x calibration App (or a Gen2 board) IN1 read a constant
    above 30 V and IN2 about 0 V. The user zone is used; if it is not valid the factory zone (0x1c00); otherwise nominal
    values (1 V / 20 V, offsets 0, instead of the 0.6543 V / 14.56 V of apps-free 0.9x). One line "Calibration: ..." in
    the log of the App says what was used. The EEPROM is only read.
  - ADC offset: subtracted, as the official library (`rpbase` of 0.95 and `librp` of 2.x; apps-free/scope added it),
    and the LV range uses its own offset (format 1 with magic: 0x34 / 0x38). `src/worker.c`: each scope channel takes
    the offset of the input it shows (`oscA_sw` / `oscB_sw` = 1 in1, 2 in2, the wiring of the template `dummy.v`;
    `rp_osc_input_of_sw()`), in the range of that input; any other signal, no offset. Before, channel A always used
    the IN1 offset and channel B the IN2 one, and the long acquisitions used the IN1 offset on channel B.
  - Raw Mode: the Measure table shows the integers as they are (it added the calibration offset to Min / Max / Avg).
  - `src/Makefile`: the controller is linked with `-lm`.
  - Not changed (Ecosystem 1 template, kept as it was): the full scale of channel A / B is the one of IN1 / IN2 for any
    signal; no calibration warning on the page. The Ecosystem 2.0 version of the template (rp_dummy2 2.0.3) shows
    in1 / in2 / out1 / out2 with their calibration and any other signal with the nominal 8192 counts = 1 V.

## 0.1.0.0-devbuild
  - Start
