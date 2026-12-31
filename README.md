# PoCAN Fan Controller

**Firmware won't be here for a while, boards won't be ordered until late 2027**

Fan controller for 4x 12V PWM fans with tach feedback, designed for long cable runs of 10+ meters.
Connects to a *PoCAN* bus (to come later) for remote control, or allows local control via encoders.

Since *PoCAN* is just CAN with a protocol, it could be made to work directly with NMEA2000 as well, 
I just don't want to put potentially data-heavy devices on there or mess with it more that I really 
have to. For this project something like updating over CAN could render the bus full for long periods.  
Using a separate net also means higher speeds and rate switching is possible, and freedom in how the 
data is structured in the protocol.

## Firmware

**It'll happen**

## Electronics

Two-board stack to keep the front panel minimal: front board carries only
the encoders and LEDs, everything else is on the back board.

### Front board

![Front board, top](electronics/front/v0/exports/render/fan-controller-PoCAN-front-top.png)
![Front board, bottom](electronics/front/v0/exports/render/fan-controller-PoCAN-front-bottom.png)

### Back board

![Back board, top](electronics/back/v0/exports/render/fan-controller-PoCAN-back-top.png)
![Back board, bottom](electronics/back/v0/exports/render/fan-controller-PoCAN-back-bottom.png)

## Mechanical

The new Claude 5.6 3D builder is surprisingly good

![Case, front](mechanical/v0/fan-controller-PoCAN-render-front.png)
![Case, rear](mechanical/v0/fan-controller-PoCAN-render-rear.png)
![Case, exploded](mechanical/v0/fan-controller-PoCAN-render-exploded.png)
