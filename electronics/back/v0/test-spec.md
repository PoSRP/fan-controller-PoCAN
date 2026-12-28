# PoCAN back board v0: test specification

**Not a complete doc by any means, just meant as an initial starting point if I ever design a test jig for this. I probably won't :)**

Test point locations are in `exports/test/fan-controller-PoCAN-back-testpoints.csv`
(mm from the drill/place origin, Y positive up). Locations in IPC-D-356 format are in
`exports/test/fan-controller-PoCAN-back.ipc`.

## Test point reference

| Test point | Description                            |
|------------|----------------------------------------|
| TP1        | CAN1 connector GND (J1 pin 3)          |
| TP2        | GND, scope hook (bottom side)          |
| TP3        | GND, scope hook (bottom side)          |
| TP4        | GND                                    |
| TP5        | GND                                    |
| TP6        | GND                                    |
| TP7        | GND                                    |
| TP8        | CAN1 TXD                               |
| TP9        | CAN1 CANH                              |
| TP10       | CAN1 RXD                               |
| TP11       | CAN1 CANL                              |
| TP12       | CAN1 STB                               |
| TP13       | MCU NRST                               |
| TP14       | SWD SWCLK                              |
| TP15       | SWD SWDIO                              |
| TP16       | VCC sense (ADC1_IN0)                   |
| TP17       | Debug UART TX                          |
| TP18       | MCU VREF+/VBAT (after R8)              |
| TP19       | Input after F1 and L1 (TVS node)       |
| TP20       | VCC, after reverse polarity protection |
| TP21       | +12V rail                              |
| TP22       | +5V rail                               |
| TP23       | +3V3 rail                              |
| TP24       | Power input (VDC, before F1)           |
| TP25       | Power input (VDC, before F1)           |
| TP26       | GND, power return                      |
| TP27       | GND, power return                      |
| TP28       | Front board SPI SCLK (J5)              |
| TP29       | Front board SPI MOSI (J5)              |
| TP30       | Fan 1 power (switched)                 |
| TP31       | Fan 1 tach                             |
| TP32       | Fan 1 PWM                              |
| TP33       | Fan 2 power (switched)                 |
| TP34       | Fan 2 tach                             |
| TP35       | Fan 2 PWM                              |
| TP36       | Fan 3 power (switched)                 |
| TP37       | Fan 3 tach                             |
| TP38       | Fan 3 PWM                              |
| TP39       | Fan 4 power (switched)                 |
| TP40       | Fan 4 tach                             |
| TP41       | Fan 4 PWM                              |
| TP42       | CAN2 TXD                               |
| TP43       | CAN2 CANH                              |
| TP44       | CAN2 RXD                               |
| TP45       | CAN2 CANL                              |
| TP46       | CAN2 STB                               |
| TP47       | GND, scope hook (top side)             |

## 1. Scope

<!-- What this spec covers. -->

## 2. Fixture

### 2.1 Probes

| Probe  | Test points            | Notes                      |
|--------|------------------------|----------------------------|
| P125-D | TP24, TP25, TP26, TP27 | Power input and GND return |
| P75-J  | All other top-side TPs |                            |

TP2 and TP3 (bottom side, Keystone 5019) are scope hooks, not jig points.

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
| TP24, TP25 | VDC           |          |           |                          |
| TP19       | Net-(D5-A2)   |          |           | After F1 and L1          |
| TP20       | VCC           |          |           | After reverse protection |
| TP21       | +12V          |          |           |                          |
| TP22       | +5V           |          |           |                          |
| TP23       | +3V3          |          |           |                          |
| TP18       | /MCU/D2_VREF  |          |           | VREF+/VBAT after R8      |

## 5. Programming

<!-- SWD via TP13 (NRST), TP14 (SWCLK) and TP15 (SWDIO). Test firmware image and version. -->

## 6. Functional tests

### 6.1 Fan channels

<!-- One fan per channel: PWR, TACH and PWM via TP30–TP41. -->

| Channel | PWR  | TACH | PWM  | Stimulus | Expected | Tolerance |
|---------|------|------|------|----------|----------|-----------|
| FAN1    | TP30 | TP31 | TP32 |          |          |           |
| FAN2    | TP33 | TP34 | TP35 |          |          |           |
| FAN3    | TP36 | TP37 | TP38 |          |          |           |
| FAN4    | TP39 | TP40 | TP41 |          |          |           |

### 6.2 CAN

<!-- CAN1: TP8 TXD, TP10 RXD, TP12 STB, TP9/TP11 CANH/CANL, TP1 loose GND.
     CAN2: TP42 TXD, TP44 RXD, TP46 STB, TP43/TP45 CANH/CANL. -->

#### 6.2.1 Termination

#### 6.2.2 Hard link detection

#### 6.2.3 Transceivers

### 6.3 Front board interface (J5)

<!-- TP29 /Board Header/MOSI, TP28 /Board Header/SCLK. -->

### 6.4 Status LED

### 6.5 VCC sense (ADC)

<!-- TP16 /MCU/H2_ADC1_IN0. -->

### 6.6 Debug UART

<!-- TP17 /MCU/DEBUG_TX. -->
