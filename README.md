<p align="center">
  <a href="https://calfus-hackathon-ep26-h2.github.io/Spark/"><img src="docs/banner.svg" alt="nine lives: we look inside the box" width="100%"></a>
</p>

# nine lives

> **4 AI agents · 3 attack types · 1 human approval step · Target time: less than 20 seconds**

Connected devices accept all the data that they receive. A fake device or a hacked device can send incorrect data to a full business. **nine lives** monitors a fleet of devices. It finds the device that sends false data. It explains the event in plain English. Before a large action, it asks a person for approval.

Team SPARK makes this system during Schrödinger's Sprint, the 36-hour Calfus hackathon.

**[Try to fool the cat →](https://calfus-hackathon-ep26-h2.github.io/Spark/)** · [Operation](#operation) · [Attack types](#attack-types) · [Roadmap](#roadmap)

---

## Description

A warehouse keeps vaccines in 10 fridges. Each fridge sends its temperature every 10 seconds. If the temperature is more than 8°C, the vaccines become damaged.

At night, a person does not close the door of fridge 7. The temperature increases to 12°C. A fake device uses the name "fridge 7" and continues to send 4.2°C. The dashboard shows no problem. In the morning, the vaccines are damaged, and nobody knows the cause.

nine lives finds this attack in seconds. It uses four agents:

| Step | Agent | Function |
|:---:|---|---|
| 1 | **Watcher** | Examines each message. It checks the signature, the device name and the destination of the message. |
| 2 | **Investigator** | Collects the evidence. It gives a decision and a confidence value. |
| 3 | **Responder** | Stops a fake device automatically. For a trusted device, it asks a person first. |
| 4 | **Reporter** | Sends a plain-English report to Teams and to the dashboard. |

## Use the demo

1. Open the **[live demo](https://calfus-hackathon-ep26-h2.github.io/Spark/)**.
2. Select an attack.
3. Monitor the four agents.
4. For the Insider attack, select **Approve** or **Reject**.

<p align="center">
  <a href="https://calfus-hackathon-ep26-h2.github.io/Spark/"><img src="docs/demo.svg" alt="Preview of the Try to fool the cat demo after it stops The Liar" width="85%"></a>
</p>

> **Note:** The demo is a simulation in your browser. It operates faster than the real system. The real system uses simulated fridges. It does not use real devices.

## Operation

```mermaid
flowchart LR
  D["10 fridges<br/>signed data"] --> B(("Message hub"))
  A["Attack scripts"] --> B
  B --> W["Watcher<br/>rules, less than 1 s"]
  W --> I["Investigator<br/>AI decision"]
  I --> R["Responder<br/>stop, or ask a person"]
  R --> P["Reporter<br/>plain English"]
  P --> T["Teams and dashboard"]
```

- **Signed messages.** Each device has a secret key and a counter. Thus, the system can find a forged message or a repeated message.
- **Recorded evidence.** The system records all messages that do not obey the rules. The Investigator uses these records.
- **Limited actions.** An agent can do only five actions: stop a device, isolate a device, change a key, set the trust status, or do nothing.
- **Human approval.** The system does not disconnect a trusted fleet device without approval from a person.

## Star History

<a href="https://star-history.com/#calfus-hackathon-ep26-h2/Spark&Date">
  <img src="https://api.star-history.com/svg?repos=calfus-hackathon-ep26-h2/Spark&type=Date" alt="Star history chart for Spark" width="70%">
</a>

To show your interest in this project, give it a star.

## Attack types

| Attack | Action of the attacker | Sign of the attack | Response |
|---|---|---|---|
| **The Liar** | A fake device uses the name "fridge 7". It sends a constant 4.2°C. | No valid signature. Two sources for one device. The value does not change. | Automatic stop |
| **The Stranger** | An unknown device ("fridge 99") connects. It reads all messages. | The device is not on the approved list. It reads all topics. | Automatic stop |
| **The Insider** | An attacker gets control of trusted fridge 3. The fridge sends many messages. | 200 messages each second. Commands to a different device. | A person approves. Then the system isolates the device. |
| *Control* | The door of fridge 2 is open. There is no attack. | The temperature is more than 8°C. | Temperature alert only. No device stops. |

The control test is important. It shows that nine lives does not stop a real device because of a high temperature.

## Scope

### In scope

- Find fake devices, unknown devices and hacked devices in a connected fleet.
- Explain each decision in plain English, with the evidence.
- Keep a person in control of large decisions.

### Out of scope

- **Real hardware.** All devices are simulated. The hardware cost is zero.
- **Replacement of your monitoring system.** nine lives checks the device that sends a value. It does not check the value.
- **Other actions.** An agent cannot do an action that is not on its list.

## Components

| Part | Technology |
|---|---|
| Devices | Python and `paho-mqtt`. Optional: ESP32 code in the Wokwi simulator. |
| Message hub | Mosquitto 2.x with the dynamic-security plugin |
| Evidence store | SQLite. It records all messages and connections. |
| Watcher | Python rules engine |
| Investigator and Reporter | Python and the Claude API |
| Responder | Python and broker admin commands, with safety limits |
| Dashboard | HTML and MQTT over WebSocket |

In the design, one command starts all components: `docker compose up`.

## Contents

| Path | Contents |
|---|---|
| [`docs/index.html`](docs/index.html) | The "Try to fool the cat" demo page |
| [`docs/`](docs/) | The banner and the demo preview image for this README |

The team adds the full system during the hackathon.

## Roadmap

- [x] Make the brand, the story and the demo page.
- [ ] Freeze the message formats. Start the broker, the recorder and the 10 devices.
- [ ] Start the three attacks. Make sure that the Watcher finds each attack.
- [ ] Connect the full chain: attack, decision, stop and Teams alert.
- [ ] Add approvals, undo, the control test and the fallbacks.
- [ ] Do three full rehearsals. Record a backup video.

## Team SPARK

**Leader:** Amith V, CEO

**Members:** Gautam Kumar · Piyush Lawtawar · Shruti Jain · Namish Arora · Sarayu Reddy · Kiranjot Hundal · Wasi

## Purpose

Most monitoring systems show the value from a device. Few systems check if the device is real. Factories, hospitals, warehouses and smart buildings use fleets of connected devices. One false sensor can cause large damage.

---

> *Every device is both trusted and compromised — until our agents observe it.*

<p align="center"><b>We look inside the box.</b><br><sub>#hackathonep26h2 · #calfus · #memsy · #NineLives · #IoTSecurity · #AIAgents</sub></p>
