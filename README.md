# EcoBin – Smart Waste Management for Smart Cities

EcoBin is a smart city dustbin system built for **NYPO 2026**.
A hand near the bin opens the lid automatically. A second sensor measures how full the bin is,
and when it is full, the Municipal Corporation gets an alert. Every bin in the city is shown
live on one dashboard.

**Live demo:** https://shrujalpawar9-a11y.github.io/ecobin-nypo/

## The problem
City bins overflow before collection trucks arrive, while trucks still visit half-empty bins
on fixed routes. EcoBin sends crews only to the bins that actually need emptying.

## Features
- Touch-free lid: a front ultrasonic sensor detects a hand and a servo opens the lid
- Live fill level (0–100%) from a second ultrasonic sensor at the top of the bin
- City map with colour-coded bins (green = normal, orange = high, red = full)
- Charts: fill level over 24 hours, weekly alerts and pickups, fill level by bin
- Open, hold or close any bin's lid remotely from the dashboard
- Schedule pickups with a crew, date and time slot
- Automatic IFTTT alert to the Municipal Corporation when a bin is 90% full
- Daily report, CSV download, Hindi / English language switch
- Binny, a friendly mascot who gives tips and quick actions
- Works on phones and computers

## How it works
1. **ESP32 bin**: reads both sensors, moves the lid, and sends the bin's status to Firebase every 5 seconds.
2. **Firebase Realtime Database**: connects every bin in the city to the dashboard.
3. **Dashboard (index.html)**: shows all bins live and sends lid commands back to the bins.
4. **IFTTT Webhooks**: emails or notifies the Municipal Corporation when a bin is full.

## Hardware (one bin)
| Part | Qty |
| --- | --- |
| ESP32 DevKit V1 | 1 |
| HC-SR04 ultrasonic sensor | 2 |
| Servo motor (SG90 / MG996R) | 1 |
| 1 kΩ and 2 kΩ resistors | 2 each |
| 470–1000 µF capacitor | 1 |
| 5 V 2–3 A power supply | 1 |

## Wiring
| Part | Pin | ESP32 |
| --- | --- | --- |
| Front sensor | TRIG | D18 |
| Front sensor | ECHO | D5 (through 1k/2k divider) |
| Level sensor | TRIG | D21 |
| Level sensor | ECHO | D19 (through 1k/2k divider) |
| Servo | Signal | D13 |
| Buzzer (optional) | + | D25 |
| 5 V supply | + / − | VIN / GND |

All VCC pins and the servo's red wire go to the 5 V supply. All grounds are joined.

## Try it
Open the live demo link above. It starts with 12 demo bins, so every screen works without hardware.
To connect real bins, go to **Settings → Data source → Cloud (Firebase)**.

## Built with
HTML, CSS and JavaScript (single file) · ESP32 (Arduino) · Firebase Realtime Database · IFTTT Webhooks · Kiro

## Team
Team ___ · NYPO 2026
