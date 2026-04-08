Welcome file
Welcome file
<div align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00979D,100:6C63FF&height=200&section=header&text=Smart%20SenseStick&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Arduino-Based%20Assistive%20Navigation%20Device%20for%20the%20Visually%20Impaired&descAlignY=58&descSize=15" width="100%"/> <br/>

[![Arduino](https://img.shields.io/badge/Arduino-Uno-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/) [![Sensor](https://img.shields.io/badge/Sensor-HC--SR04-6C63FF?style=for-the-badge&logoColor=white)](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55) [![License](https://img.shields.io/badge/License-MIT-FF6584?style=for-the-badge)](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55) [![Status](https://img.shields.io/badge/Status-Tested%20%26%20Working-00C851?style=for-the-badge)](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55)

<br/>

> 🦯 A smart walking stick for visually impaired individuals that detects obstacles in real-time and alerts the user through **proximity-based audio feedback** — no screen, no app, just intuitive beeps.

</div>

----------

## 📋 Table of Contents

-   [Problem Statement](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-problem-statement)
-   [How It Works](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-how-it-works)
-   [Components](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-components)
-   [Circuit Diagram](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-circuit-diagram)
-   [Distance & Alert Logic](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-distance--alert-logic)
-   [Code](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-code)
-   [Results & Testing](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-results--testing)
-   [Project Info](https://claude.ai/chat/8ddd9cb3-bff0-447b-92d9-a51a67d76b55#-project-info)

----------

## 🚨 Problem Statement

Traditional white canes only detect **ground-level obstacles** and fail to warn users of mid-air or close-range obstructions — creating serious safety risks in everyday environments like streets, corridors, and public spaces.

The **Smart SenseStick** solves this by integrating an **HC-SR04 ultrasonic sensor** with an **Arduino Uno** to deliver real-time proximity alerts through a buzzer. Alert frequency and speed vary based on obstacle distance, giving the user an intuitive, hands-free warning system.

----------

## ⚙️ How It Works

The system follows a **three-layer architecture:**

```
┌─────────────────────┬─────────────────────┬─────────────────────┐
│    INPUT LAYER      │  PROCESSING LAYER   │    OUTPUT LAYER     │
│  HC-SR04 Ultrasonic │    Arduino Uno      │   Piezo Buzzer      │
│  continuously reads │  applies distance   │  beeps at speed &   │
│  distance to object │  threshold logic    │  pitch based on     │
│                     │                     │  obstacle range     │
└─────────────────────┴─────────────────────┴─────────────────────┘

```

**Distance Formula:**

```
Distance (cm) = (Echo Duration × 0.034) / 2

```

The trigger pin fires a high-frequency sound pulse; the echo pin measures the return time, which is converted to distance in centimeters.

----------

## 🔧 Components

Component

Description

**Arduino Uno**

Main microcontroller (also compatible with ESP32 with minor pin adjustments)

**HC-SR04**

Ultrasonic distance sensor — measures obstacle proximity

**Piezoelectric Buzzer**

Audio output for proximity alerts

**9V Battery / Fixed Voltage Supply**

Power source

**Breadboard + Jumper Wires**

Circuit assembly

**USB Cable**

Programming via Arduino IDE 2.3.8

----------

## 🔌 Circuit Diagram

```
HC-SR04          Arduino Uno
─────────        ───────────
  VCC    ──────→  5V
  GND    ──────→  GND
  Trig   ──────→  Pin 9
  Echo   ──────→  Pin 10

Buzzer           Arduino Uno
──────           ───────────
  (+)    ──────→  Pin 8
  (-)    ──────→  GND

```

> 📐 _Full circuit diagram available as Tinkercad simulation (see project report Figure 1)._

----------

## 📊 Distance & Alert Logic

Distance

Zone

Buzzer Behavior

`< 20 cm`

🔴 **Very Close**

Fast high-pitched beep — **2000 Hz**, 100ms on/off

`20 – 50 cm`

🟡 **Medium Range**

Slow low-pitched beep — **1000 Hz**, 400ms on/off

`> 50 cm`

🟢 **Safe Zone**

Silent — no obstacle detected

----------

## 💻 Code

### Real Hardware Code (Arduino Uno)

```cpp
// Pin definitions
#define TRIG_PIN 9
#define ECHO_PIN 10
#define BUZZER   8

long duration;
int distance;

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // 1. Send ultrasonic pulse
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // 2. Measure pulse duration
  duration = pulseIn(ECHO_PIN, HIGH);

  // 3. Calculate distance in cm
  distance = duration * 0.034 / 2;
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // 4. Buzzer logic based on distance
  if (distance > 0 && distance < 20) {
    tone(BUZZER, 2000);   // Very close — fast high-pitch
    delay(100);
    noTone(BUZZER);
    delay(100);
  }
  else if (distance >= 20 && distance < 50) {
    tone(BUZZER, 1000);   // Medium — slow low-pitch
    delay(400);
    noTone(BUZZER);
    delay(400);
  }
  else {
    noTone(BUZZER);       // Safe — silent
  }

  delay(50);
}

```

### Simulation Code (Tinkercad)

```cpp
#define trigPin 9
#define echoPin 10
#define buzzer  8

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance < 20) {
    tone(buzzer, 2000);
    delay(100);
    noTone(buzzer);
    delay(100);
  }
  else if (distance < 50) {
    tone(buzzer, 1000);
    delay(400);
    noTone(buzzer);
    delay(400);
  }
  else {
    noTone(buzzer);
  }

  delay(100);
}

```

### Real vs. Simulation — Key Differences

Feature

Real Hardware

Simulation (Tinkercad)

Pin naming

`TRIG_PIN`, `ECHO_PIN`, `BUZZER`

`trigPin`, `echoPin`, `buzzer`

Buzzer `pinMode`

✅ Included

❌ Omitted

Distance guard

`distance > 0 && distance < 20`

`distance < 20` only

Serial output

`"Distance: X cm"` (with unit)

`"Distance: X"` (no unit)

Loop delay

`50ms` — faster refresh

`100ms` — slower refresh

----------

## ✅ Results & Testing

The system was tested in both **Tinkercad simulation** and **real hardware** environments — both confirmed correct operation.

**Serial Monitor readings — Arduino IDE 2.3.8 (COM6, 9600 baud):**

#

Distance

Zone

Response

1

37 cm

🟢 Safe

Buzzer silent

2

11 cm

🔴 Very Close

Fast high-pitched beep

3

21 cm

🟡 Medium

Slow low-pitched beep

4

8 cm

🔴 Very Close

Fast high-pitched beep

5

10 cm

🔴 Very Close

Fast high-pitched beep

> ✔️ Simullide simulation also confirmed the circuit wiring is correct and sensor-to-buzzer logic operates as expected.

----------

## 📁 Project Info

Field

Details

**Project Title**

Smart SenseStick

**Assignment**

#1 — Sensor-Based Smart Product Design

**Student**

Abdullah Saad

**Reg. Number**

23-CP-72

**IDE**

Arduino IDE 2.3.8

**Simulation Tool**

Tinkercad / Simullide

----------

<div align="center"> <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6C63FF,100:00979D&height=120&section=footer" width="100%"/>

**Built with ❤️ to make the world more accessible**

_Arduino · HC-SR04 · Assistive Technology_

</div>

Arduino Sensor License Status


🦯 A smart walking stick for visually impaired individuals that detects obstacles in real-time and alerts the user through proximity-based audio feedback — no screen, no app, just intuitive beeps.

📋 Table of Contents
Problem Statement
How It Works
Components
Circuit Diagram
Distance & Alert Logic
Code
Results & Testing
Project Info
🚨 Problem Statement
Traditional white canes only detect ground-level obstacles and fail to warn users of mid-air or close-range obstructions — creating serious safety risks in everyday environments like streets, corridors, and public spaces.

The Smart SenseStick solves this by integrating an HC-SR04 ultrasonic sensor with an Arduino Uno to deliver real-time proximity alerts through a buzzer. Alert frequency and speed vary based on obstacle distance, giving the user an intuitive, hands-free warning system.

⚙️ How It Works
The system follows a three-layer architecture:

┌─────────────────────┬─────────────────────┬─────────────────────┐
│    INPUT LAYER      │  PROCESSING LAYER   │    OUTPUT LAYER     │
│  HC-SR04 Ultrasonic │    Arduino Uno      │   Piezo Buzzer      │
│  continuously reads │  applies distance   │  beeps at speed &   │
│  distance to object │  threshold logic    │  pitch based on     │
│                     │                     │  obstacle range     │
└─────────────────────┴─────────────────────┴─────────────────────┘

Distance Formula:

Distance (cm) = (Echo Duration × 0.034) / 2

The trigger pin fires a high-frequency sound pulse; the echo pin measures the return time, which is converted to distance in centimeters.

🔧 Components
Component

Description

Arduino Uno

Main microcontroller (also compatible with ESP32 with minor pin adjustments)

HC-SR04

Ultrasonic distance sensor — measures obstacle proximity

Piezoelectric Buzzer

Audio output for proximity alerts

9V Battery / Fixed Voltage Supply

Power source

Breadboard + Jumper Wires

Circuit assembly

USB Cable

Programming via Arduino IDE 2.3.8

🔌 Circuit Diagram
HC-SR04          Arduino Uno
─────────        ───────────
  VCC    ──────→  5V
  GND    ──────→  GND
  Trig   ──────→  Pin 9
  Echo   ──────→  Pin 10

Buzzer           Arduino Uno
──────           ───────────
  (+)    ──────→  Pin 8
  (-)    ──────→  GND

📐 Full circuit diagram available as Tinkercad simulation (see project report Figure 1).

📊 Distance & Alert Logic
Distance

Zone

Buzzer Behavior

< 20 cm

🔴 Very Close

Fast high-pitched beep — 2000 Hz, 100ms on/off

20 – 50 cm

🟡 Medium Range

Slow low-pitched beep — 1000 Hz, 400ms on/off

> 50 cm

🟢 Safe Zone

Silent — no obstacle detected

💻 Code
Real Hardware Code (Arduino Uno)
// Pin definitions
#define TRIG_PIN 9
#define ECHO_PIN 10
#define BUZZER   8

long duration;
int distance;

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(BUZZER, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  // 1. Send ultrasonic pulse
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // 2. Measure pulse duration
  duration = pulseIn(ECHO_PIN, HIGH);

  // 3. Calculate distance in cm
  distance = duration * 0.034 / 2;
  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // 4. Buzzer logic based on distance
  if (distance > 0 && distance < 20) {
    tone(BUZZER, 2000);   // Very close — fast high-pitch
    delay(100);
    noTone(BUZZER);
    delay(100);
  }
  else if (distance >= 20 && distance < 50) {
    tone(BUZZER, 1000);   // Medium — slow low-pitch
    delay(400);
    noTone(BUZZER);
    delay(400);
  }
  else {
    noTone(BUZZER);       // Safe — silent
  }

  delay(50);
}

Simulation Code (Tinkercad)
#define trigPin 9
#define echoPin 10
#define buzzer  8

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.034 / 2;

  Serial.print("Distance: ");
  Serial.println(distance);

  if (distance < 20) {
    tone(buzzer, 2000);
    delay(100);
    noTone(buzzer);
    delay(100);
  }
  else if (distance < 50) {
    tone(buzzer, 1000);
    delay(400);
    noTone(buzzer);
    delay(400);
  }
  else {
    noTone(buzzer);
  }

  delay(100);
}

Real vs. Simulation — Key Differences
Feature

Real Hardware

Simulation (Tinkercad)

Pin naming

TRIG_PIN, ECHO_PIN, BUZZER

trigPin, echoPin, buzzer

Buzzer pinMode

✅ Included

❌ Omitted

Distance guard

distance > 0 && distance < 20

distance < 20 only

Serial output

"Distance: X cm" (with unit)

"Distance: X" (no unit)

Loop delay

50ms — faster refresh

100ms — slower refresh

✅ Results & Testing
The system was tested in both Tinkercad simulation and real hardware environments — both confirmed correct operation.

Serial Monitor readings — Arduino IDE 2.3.8 (COM6, 9600 baud):

Distance

Zone

Response

1

37 cm

🟢 Safe

Buzzer silent

2

11 cm

🔴 Very Close

Fast high-pitched beep

3

21 cm

🟡 Medium

Slow low-pitched beep

4

8 cm

🔴 Very Close

Fast high-pitched beep

5

10 cm

🔴 Very Close

Fast high-pitched beep

✔️ Simullide simulation also confirmed the circuit wiring is correct and sensor-to-buzzer logic operates as expected.

📁 Project Info
Field

Details

Project Title

Smart SenseStick

Assignment

#1 — Sensor-Based Smart Product Design

Student

Abdullah Saad

Reg. Number

23-CP-72

IDE

Arduino IDE 2.3.8

Simulation Tool

Tinkercad / Simullide


Built with ❤️ to make the world more accessible

Arduino · HC-SR04 · Assistive Technology

Markdown 7899 bytes 843 words 386 lines Ln 385, Col 0HTML 4517 characters 781 words 212 paragraphs
