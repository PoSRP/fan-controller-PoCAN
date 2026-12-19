# PoCAN back board v0: test specification

**Not a complete doc by any means, just meant as an initial starting point if I ever design a test jig for this. I probably won't :)**

Test point locations are in `exports/test/fan-controller-PoCAN-back-testpoints.csv`
(mm from the drill/place origin, Y positive up). Locations in IPC-D-356 format are in
`exports/test/fan-controller-PoCAN-back.ipc`.

## Test point reference

| Test point | Description                            |
|------------|----------------------------------------|
| TP1        | Power input (VIN, before F1)           |
| TP2        | Power input (VIN, before F1)           |
| TP3        | Input after F1 (TVS node)              |
| TP4        | VCC, after reverse polarity protection |
| TP5        | +12V rail                              |
| TP6        | GND, power return                      |
| TP7        | GND, power return                      |
| TP8        | +5V rail                               |
| TP9        | +3V3 rail                              |
| TP10       | GND, scope hook (bottom side)          |
| TP11       | GND, scope hook (bottom side)          |
| TP12       | GND                                    |
| TP13       | GND                                    |
| TP14       | GND                                    |
| TP15       | GND                                    |
| TP16       | Fan 1 power (after fuse)               |
| TP17       | Fan 4 power (after fuse)               |
| TP18       | Fan 1 tach                             |
| TP19       | Fan 4 tach                             |
| TP20       | Fan 1 PWM                              |
| TP21       | Fan 4 PWM                              |
| TP22       | Fan 2 power (after fuse)               |
| TP23       | Fan 5 power (after fuse)               |
| TP24       | Fan 2 tach                             |
| TP25       | Fan 5 tach                             |
| TP26       | Fan 2 PWM                              |
| TP27       | Fan 5 PWM                              |
| TP28       | Fan 3 power (after fuse)               |
| TP29       | Fan 3 tach                             |
| TP30       | Fan 3 PWM                              |
| TP31       | Debug UART TX                          |
| TP32       | MCU NRST                               |
| TP33       | SWD SWCLK                              |
| TP34       | SWD SWDIO                              |
| TP35       | MCU VREF+/VBAT (after FB3)             |
| TP36       | VCC sense (ADC1_IN16)                  |
| TP37       | Front board SPI MOSI (J7)              |
| TP38       | Front board SPI SCLK (J7)              |
| TP39       | CAN1 connector GND (J10 pin 3)         |
| TP40       | CAN1 CANH                              |
| TP41       | CAN1 CANL                              |
| TP42       | CAN1 TXD                               |
| TP43       | CAN1 RXD                               |
| TP44       | CAN1 STB                               |
| TP45       | CAN2 TXD                               |
| TP46       | CAN2 RXD                               |
| TP47       | CAN2 STB                               |
| TP48       | CAN2 CANH                              |
| TP49       | CAN2 CANL                              |

## 1. Scope

<!-- What this spec covers. -->

## 2. Fixture

### 2.1 Probes

| Probe  | Test points            | Notes                      |
|--------|------------------------|----------------------------|
| P125-D | TP1, TP2, TP6, TP7     | Power input and GND return |
| P75-J  | All other top-side TPs |                            |

TP10 and TP11 (bottom side, Keystone 5019) are scope hooks, not jig points.

### 2.2 Equipment

### 2.3 Board configuration

| Item      | Setting | Notes |
|-----------|---------|-------|
| SW1 TERM1 |         |       |
| SW1 LINK  |         |       |
| SW1 TERM2 |         |       |

## 3. Unpowered checks

| Step | Test point(s) | Measurement | Limit | Notes |
|------|---------------|-------------|-------|-------|
|      |               |             |       |       |

## 4. Power-up

### 4.1 Supply

<!-- Voltage, current limit, inrush or current-draw limits. -->

### 4.2 Rails

| Test point | Net           | Expected | Tolerance | Notes                    |
|------------|---------------|----------|-----------|--------------------------|
| TP1, TP2   | /VIN          |          |           |                          |
| TP3        | Net-(D1-A2)   |          |           | After F1                 |
| TP4        | VCC           |          |           | After reverse protection |
| TP5        | +12V          |          |           |                          |
| TP8        | +5V           |          |           |                          |
| TP9        | +3V3          |          |           |                          |
| TP35       | Net-(U4-VBAT) |          |           | VREF+/VBAT after FB3     |

## 5. Programming

<!-- SWD via TP32 (NRST), TP33 (SWCLK) and TP34 (SWDIO). Test firmware image and version. -->

## 6. Functional tests

### 6.1 Fan channels

<!-- One fan per channel: PWR, TACH and PWM via TP16–TP30. -->

| Channel | PWR  | TACH | PWM  | Stimulus | Expected | Tolerance |
|---------|------|------|------|----------|----------|-----------|
| FAN1    | TP16 | TP18 | TP20 |          |          |           |
| FAN2    | TP22 | TP24 | TP26 |          |          |           |
| FAN3    | TP28 | TP29 | TP30 |          |          |           |
| FAN4    | TP17 | TP19 | TP21 |          |          |           |
| FAN5    | TP23 | TP25 | TP27 |          |          |           |

### 6.2 CAN

<!-- CAN1: TP42 TXD, TP43 RXD, TP44 STB, TP40/TP41 CANH/CANL, TP39 loose GND.
     CAN2: TP45 TXD, TP46 RXD, TP47 STB, TP48/TP49 CANH/CANL. -->

#### 6.2.1 Termination

#### 6.2.2 Hard link detection

#### 6.2.3 Transceivers

### 6.3 Front board interface (J7)

<!-- TP37 /MOSI, TP38 /SCLK. -->

### 6.4 Status LED

### 6.5 VCC sense (ADC)

<!-- TP36 /MCU/ADC1_IN16. -->

### 6.6 Debug UART

<!-- TP31 /MCU/USART3_TX. -->
