# Smart robot car: line following, obstacle avoidance and cliff detection

An ESP32 robot car with two modes: an automatic mode that follows a black line, stops for obstacles and refuses to drive off a table edge, and a Bluetooth manual mode driven from a phone. Sensor priority is fixed in the control task: cliff first, then obstacle, then line following or manual driving.

Built for an embedded systems course; the wiring and hardware notes are in `Smart Robot Car.pdf`.

## Hardware

| Part | Role |
| --- | --- |
| ESP32 dev board | Control, PWM generation, Bluetooth Classic serial |
| L298N-style dual H-bridge | Left and right motor channels (ENA 13, ENB 25, IN1 14, IN2 12, IN3 27, IN4 26) |
| 3 x IR reflectance sensors | Line following: left 34, centre 32, right 35 |
| 2 x IR cliff sensors | Table-edge detection: left 33, right 39 |
| HC-SR04 ultrasonic | Distance to obstacle: trigger 5, echo 4 |
| 2 x DC gear motors | Differential drive |

Motor speed comes from LEDC PWM at 1 kHz with 8-bit resolution on channels 0 and 1.

## How the control loop works

The firmware runs FreeRTOS with two pinned tasks instead of one blocking `loop()`:

- `TaskBT` on core 0 reads Bluetooth commands and only updates shared control flags, so a slow serial read never delays motor control.
- `TaskControl` on core 1 decides in a fixed order on every pass: cliff, obstacle, then auto or manual, then motor output, with a 20 ms delay at the end of the loop.

Behaviour:

- **Cliff.** Either cliff sensor reading LOW (no reflection) means the floor is missing: stop, back up, turn away.
- **Obstacle.** Ultrasonic distance under 25 cm triggers a stop and a turn; a failed echo returns 999 and is treated as clear.
- **Line following.** Three sensors: centre on line drives straight, line under the left or right sensor spins that way, all three on line drives straight through an intersection, no line at all stops the car.
- **Manual.** `SerialBT` takes single-character commands for forward, back, left, right, spin and stop.
- **Bluetooth.** The device advertises as `ESP32_Pro_Robot`.

Sensor polarity is documented in the source: line sensors read LOW on black, cliff sensors read LOW when no floor is detected. If your modules are inverted, `isCliffLeft`, `isCliffRight` and `lineFollowerLogic` are the places to change.

## Build and flash

1. Arduino IDE with the ESP32 board package. The code uses `BluetoothSerial`, so it needs the classic ESP32 Arduino core rather than a C3/S3-only build.
2. Open `Code Robot Car.c`, select the board and port.
3. Upload; the serial monitor runs at 115200 baud.
4. Pair the phone with `ESP32_Pro_Robot` and send characters to drive it manually.

## Files

| File | Contents |
| --- | --- |
| `Code Robot Car.c` | Complete firmware: motor driver, sensor reads, line follower, two FreeRTOS tasks |
| `Smart Robot Car.pdf` | Project report: hardware, wiring, tests |
| `ROBOT Car.png` | Photo of the assembled car |

## Limits

- Line following is bang-bang control over three discrete sensors, not PID: it holds a line but does not smooth out at speed.
- Thresholds are compile-time constants (`stopDistance`, PWM levels), not tunable at runtime.
- The ultrasonic sensor is read synchronously with a 20 ms timeout inside the control task.
