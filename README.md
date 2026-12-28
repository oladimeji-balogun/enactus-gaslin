# enactus-gaslin

Firmware for **GasLin**, a household cooking-gas (LPG) leak detector built by the Enactus FUTA
team. When the gas reading crosses a threshold, the device sounds a buzzer, switches from a green
to a red LED, and sends WhatsApp and SMS alerts to saved phone numbers.

![Gas Leakage System Diagram](./assets/images/gas-leakage-detector-1.jpg)

## Hardware (as wired in the prototype)

- NodeMCU-style board running MicroPython (pins below use the board's D labels)
- MQ-6 gas sensor on the analogue input (A0)
- Buzzer on D5; green LED on D6, red LED on D7
- SIM800L GSM module over UART (D1 TX, D2 RX) for SMS
- Wi-Fi for WhatsApp alerts through [CallMeBot](https://www.callmebot.com/)

## Code

- `code-from-tife/program1.py`: the working prototype script, from teammate Tife. It reads the
  sensor, compares it with a threshold (300 on the raw ADC scale; calibrate for your sensor),
  waits a cooldown between alerts and sends WhatsApp and SMS messages.
- `micropython/`: a modular rewrite in progress (Wi-Fi, sensor, LED/buzzer and SMS modules;
  `main.py` and the WhatsApp module are not written yet). Settings live in
  `micropython/src/config.py`.
- `arduino/`: an Arduino port that has been started (sensor and SMS headers).

## Setup

Before flashing, replace the placeholders for the Wi-Fi network, CallMeBot API key and phone
numbers with your own values. Never commit real credentials or phone numbers.

## Team

Part of the Enactus FUTA GasLin project. Software by Oladimeji Balogun, with the prototype
script by Tife.
