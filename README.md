# PoCAN Fan Controller

**Firmware won't be here for a while, boards won't be ordered until late 2027**

Fan controller for 5x 12V PWM fans with tach feedback.
Connects to the PoCAN bus for remote control, or allows local control via encoders.

## Firmware

Only generated the CubeMX project so far, as a reference for the electronics on the back board.

## Electronics

Two-board stack to keep the front panel minimal: front board carries only
the encoders and LEDs, everything else (STM32G0B1 MCU, dual FDCAN, power
regulation, fan headers) is on the back board.

### Front board

**Not done yet**

### Back board

![Back board, top](electronics/back/v0/exports/render/fan-controller-PoCAN-back-top.png)
![Back board, bottom](electronics/back/v0/exports/render/fan-controller-PoCAN-back-bottom.png)

## Mechanical

**Not done yet**
