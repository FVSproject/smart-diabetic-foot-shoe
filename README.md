# Smart Diabetic Foot Shoe — Live Dashboard

**حذاء ذكي للقدم السكرية** — research prototype dashboard for an exhibition demo.

A real-time monitoring web app that connects to a custom wearable controller over USB (Web Serial) and runs the project's full diagnostic trigger matrix entirely in the browser:

- Pressure (FSR402 ×2 + derived toe), skin temperature (DS18B20 with calibration offset), in-shoe humidity (DHT11), barometric activity context (BMP280)
- Patient-condition narrative + per-zone risk classification
- Closed-loop response: dashboard sends pulse / buzzer commands back to the firmware on rising-edge alerts
- Bilingual EN / AR with full RTL switch
- Tunable thresholds, dark / light themes, hardware-test buttons

## Live demo

Open the GitHub Pages URL once it's enabled in repo settings.

## Browser requirements

Web Serial is required to talk to the controller. Supported in:

- ✅ Chrome
- ✅ Edge
- ✅ Opera
- ❌ Firefox / Safari / iOS

Without a device the dashboard falls back to a simulated demo source so the UI is still alive.

## Hardware

- Seeed Studio XIAO nRF52840 Sense Plus
- 2× FSR402 force-sensing resistors
- 1× DS18B20 waterproof temperature probe (1-Wire)
- 1× DHT11 humidity module
- 1× BMP280 atmospheric-pressure breakout (I²C)
- 1× coin vibration motor (driven via 2N2222 + 1N4007 flyback)
- 1× active piezo buzzer

The controller streams a single-line JSON telemetry packet per loop and accepts single-character commands (`p` pulse, `b` beep, digits set continuous PWM, `s` stop). Full firmware lives in a separate sketch, not in this repo.

## Scientific framing

This is a **research demonstration**, not a regulated medical device. The dashboard text is honest about what the system **does** (continuous monitoring + targeted vibration as a sensory backup channel) and what it **does not claim** (does not treat neuropathy, does not prevent ulcers without clinical trials, is not approved for unsupervised patient use).
