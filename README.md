# Laser Intrusion Alarm: Museum Model

> Early learning build and solo course project, November 2025. The code is AI-generated.

A model museum with an artifact that is guarded three ways. If someone crosses the laser beam or lifts the artifact, the buzzer sounds.

![Complete setup](images/complete%20setup.jpeg)

**Video:** https://youtu.be/TsVnbvH-dkg

## How it works

| Sensor | Job | Alarms when |
|---|---|---|
| Laser and LDR on A1 | Tripwire | Something blocks the beam |
| Laser and LDR on A0 | Lift detector | The artifact is lifted and the beam reaches the LDR |
| IR sensor under the artifact | Second lift detector | The artifact is no longer there |

In the second row the artifact itself blocks the laser. Lifting it lets the beam through.

- **Armed:** the blue LEDs are on and the OLED shows both LDR readings.
- **Alarm:** the red LEDs flash along with six beeps, and the OLED shows which sensor tripped.
- If the cause is still there afterwards, the alarm repeats.

## Parts

| Part | Qty |
|---|---|
| Arduino Nano | 1 |
| LDR module, with the LDR replaced | 2 |
| 650 nm laser module | 2 |
| IR proximity sensor | 1 |
| 0.96" I2C OLED display | 1 |
| Active buzzer (5 V) | 1 |
| LEDs, blue and red | 2 of each |
| 3S LiPo battery (11.1 V) and buck converter to 5 V | 1 of each |
| Current-limiting resistors, sunboard for the model | |

## Pin connections

Follow this table, which matches the code. The diagram in `schematics/` shows the general wiring, but its pin numbers differ.

| Part | Nano pin |
|---|---|
| IR sensor | D3 |
| LDR, lift detector | A0 |
| LDR, tripwire | A1 |
| Laser modules | D10, D11 |
| Blue LEDs | D4, D5 |
| Red LEDs | D6, D7 |
| Sensor status outputs | D8, D9 |
| Buzzer | D12 |
| OLED (address 0x3C) | A4 (SDA), A5 (SCL) |

## Running it

1. Install the Adafruit GFX and Adafruit SSD1306 libraries in the Arduino IDE.
2. Upload `src/Laser_Intrusion_System.ino` to the Nano.
3. Open the Serial Monitor at 9600 baud, read both LDR values with the beams clear and blocked, and set `th1` and `th2` to match.

## What I did

- Came up with the placement of the lasers, LDRs and IR sensor, including the blocked-laser lift detector.
- Built the model museum and wired and assembled the electronics.
- Aligned the lasers on their sensors.
- Replaced the LDRs on the cheap modules and tuned the thresholds in code.

## What I learned

- Room light changes the readings, so the thresholds had to be tuned for the conditions.
- Laser alignment on the sensor decides whether the system is reliable.

## Limitations

- Thresholds are fixed in the code, so a change in room light can need retuning.
- After an alarm starts, the sensors are not read for about 4 seconds.
- If the OLED is not found at startup, the program stops and nothing is monitored.
- The "OK" lines on the boot screen are only an animation. No sensor is tested.

![Top view](images/top%20view.jpeg)
