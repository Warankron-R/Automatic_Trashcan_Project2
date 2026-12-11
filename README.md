# Project 2: Automatic Trash Can

## 1. Summary

- **Team members:**
  - Warankron Raktapongpaisal 6809098660080
  - Wuttiworakij Tubtim 6809098660136
- **Project summary:** Its made to open trashcans
- **Problem addressed:** Hands are full and can't open trashcan

## 2. Safety & Risk Management

- **Power source and operating voltage:**  5V Batteries
- **Safety precautions:** The copper wire is out in the open, so watch out for short circuit when handling.
- **Identified risks and mitigations:**
  | Risk | Possible consequence | Prevention or mitigation |
  | :--- | :--- | :--- |
  | Short Circuit | Broken copper paths | handle with care and coat the surface if possible |
  | micro servo breaks | Lid doesn't open | place correctly and don't over-voltage |
- **Stop conditions:** Sparks or too hot

## 3. System Design

- **How it works:** When The sensor detects an object in front of it, the servo will activate and push up a made shift lid, which in turn has a rubber band to bring the lid back down to the original position.
- **Diagram:** Detects Object --> Servo activates --> Move lid up --> Back down with rubber band.
- **Main components:**
  | Component | Purpose | Model / rating |
  | :--- | :--- | :--- |
  | Controller | Regulates The Voltage |  ATtiny13A Microcontroller |
  | Sensor | Detects Object In Front Of It | HC-SR04 Ultrasonic Sensor |
  | Servo | Pushing The Lid Up | Micro Servo Motor |
  | Power Source | Powers The System | 5V Batteries |

## 4. Schematics, PCB, SPICE

- **Circuit schematic:** <img width="820" height="716" alt="Screenshot 2026-12-10 160720" src="https://github.com/user-attachments/assets/8186d393-bd2f-4570-a395-164855de6d19" />

- **PCB design:** <img width="577" height="792" alt="PCB_Design" src="https://github.com/user-attachments/assets/96debb8b-c732-4b2a-b429-47cb10bf1404" />

- **PCB fabrication and assembly notes:** <img width="1477" height="1108" alt="image" src="https://github.com/user-attachments/assets/d5e06a78-b8c2-440c-a3c2-439053df1877" />

Etching by hand on one layer copper board with heat to attach photo paper.
- **Enclosure/mechanical design:** <img width="857" height="807" alt="image" src="https://github.com/user-attachments/assets/6aaa0bde-8843-4635-9d29-606484757772" />

- **Design files:** "C:\Users\HP\Downloads\Project2 Trash.kicad_sch" and "C:\Users\HP\Desktop\Project2_Trash.kicad_pcb"

## 5. Bill of Materials (BOM)

| Identifier | Component and specification | Quantity | Source / datasheet | Cost |
| :---: | :--- | :---: | :--- | :---: |
| U1 | ATtiny13A Microcontroller | 1 | [[Link]](https://cdn-reichelt.de/documents/datenblatt/A200/DS_ATTINY13A.pdf) | 35 Baht |
| U2 | HC-SR04 Ultrasonic Sensor | 1 | [[[Link]]](https://www.handsontec.com/dataspecs/HC-SR04-Ultrasonic.pdf)| 85 Baht |
| [M1] | Micro Servo Motor  | 1 | [[Link]](https://handsontec.com/dataspecs/motor_fan/SG90-Servo.pdf) | 45 Baht |
| LED1 | 5V LED Strip | 1 | [[Link]](https://www.handsontec.com/dataspecs/WS2812%20LED%20Strip.pdf) | 35 Baht |
| SW1 | Push Button Switch | 1 | [[Link]](https://components101.com/switches/push-button) | 10 Baht |
| PCB1 | PCB Board | 1 | 50mm x 69mm One layer | 50 Baht |
**Estimated total cost:** 260 Baht

## 6. Engineering Calculations

> Show your assumptions, equations, units, and component datasheet limits. Include only calculations relevant to your design.

- **Power supply/current budget:** The system operates using a 5V DC battery supply.

The main components are:

* ATtiny13A Microcontroller
* HC-SR04 Ultrasonic Sensor
* Micro Servo Motor

The total current consumption is calculated using:

I_total = I_controller + I_sensor + I_servo

The power consumption is calculated using:

P = V × I

Where:

* P = Power (W)
* V = Supply voltage (V)
* I = Current (A)

The power supply must provide sufficient current for all components, especially the servo motor during operation.
- **Sensor range or timing:** The HC-SR04 ultrasonic sensor detects objects by sending ultrasonic waves and measuring the echo return time.

The distance is calculated using:

Distance (cm) = (Time × 0.0343) / 2

Where:

* Time = Echo travel time (µs)
* 0.0343 = Speed of sound (cm/µs)
* 2 = Divided by 2 because the sound travels to the object and returns.

When an object is detected within the selected detection range, the ATtiny13A activates the servo motor.
- **Actuator requirements:** The micro servo pushes the trash can lid upward.

The required torque is calculated using:

T = F × r

T = m × g × r

Where:

* T = Torque (N·m)
* F = Force (N)
* m = Lid mass (kg)
* g = Gravitational acceleration (9.81 m/s²)
* r = Distance from the hinge (m)

The servo must provide enough torque to lift the lid. A rubber band helps return the lid to its original closed position.
- **Other calculations:** The circuit uses a 5V DC operating voltage. All components share a common ground (GND) to ensure stable signal communication.

The PCB traces and wires must be able to handle the current required by the connected components to reduce the risk of overheating and electrical damage

## 7. Construction & Implementation

- **Build steps:**
  1. Wire all parts correctly
  2. Test for errors
  3. place in Trashcan
  4. Secure components in place
- **Construction photographs:**
  - PCB: <img width="1108" height="1477" alt="31569" src="https://github.com/user-attachments/assets/70e3e86d-60dd-4dc9-a951-dbb03180829e" />

  - Wiring: <img width="1477" height="1108" alt="image" src="https://github.com/user-attachments/assets/b06b465d-f7c2-4a84-9721-ac11b8147189" />

  - Enclosure and mechanism: <img width="1108" height="1477" alt="image" src="https://github.com/user-attachments/assets/0cc9cc0d-f4c5-411e-9614-4983d5bcbf33" />

  - Finished project: <img width="1108" height="1477" alt="image" src="https://github.com/user-attachments/assets/e2deaa7c-20ef-4eb8-9774-2b4416df39db" />


- **Build issues and changes:** Changed switch button to switch since its easier to build around

## 8. Test Evidence & Measurements

> Record actual results. State the test setup and conditions so someone else can repeat each test.

| Test | Setup / conditions | Expected result | Actual result | Pass / fail |
| :--- | :--- | :--- | :--- | :--- |
| Detection test | Place a hand in front of the HC-SC04 sensor | sensor detects the hand | Sensor detects objects in front of the trash can | Pass |
| Lid opening test | Place a hand within the detection range | servo activates and pushes the lid upward | The servo moves and opens the lid | Pass |
| Lid closing test | allow the opening mechanism to complete its operation | The rubber band returns the lid to its original position | The lid returns to the closed position using the rubber band | Pass |
| Power/runtime test | connect the 5v battery supply |The electronic components operate correctly | The system operates using the 5V power supply | Pass |

- **Known limitations:**
    * Detection depends on the distance and position of the user’s hand.
    * The servo has limited torque and may struggle with a heavy lid.
    * The rubber band may lose tension after repeated use.
    * The system requires a stable 5V power supply for reliable operation.

## 9. Fault Log & Diagnostics

| Symptom / fault | Diagnostic evidence | Cause | Correction | Retest result |
| :--- | :--- | :--- | :--- | :--- |
| Push button installation was difficult | The original button was difficult to fit into the enclosure | The button placement made construction more complicated | Changed the push button to a switch because it was easier to install | Passed |

## 10. Operating Instructions & Maintenance

- **Startup:** Hit the Switch button to turn on.
- **Normal operation:** servo arm push 
- **Shutdown:** Hit the off switch
- **Maintenance:** Replace battery when LED is off when switched on
- **Limitations and warnings:** Can only open and close not much else

## 11. Individual Contributions

- **Warankron Raktapongpaisal:** Designed PCB, PCB assembly, testing, documenting
- **Wuttiworakij Tubtim:** Designed Schematic, PCB etching, testing, documenting

## 12. Codes on VScode

### PlatformIO Configuration

```ini
platform = espressif32
board = esp32doit-devkit-v1
framework = arduino
monitor_speed = 115200
lib_deps =
    madhephaestus/ESP32Servo
```
## ESP32 Source Code
```cpp
#include <Arduino.h>
#include <ESP32Servo.h>

// Pin definitions
const int TRIG_PIN = 5;
const int ECHO_PIN = 18;
const int SERVO_PIN = 13;

// Distance threshold in centimeters
const int DISTANCE_THRESHOLD = 15;

// Timing constants in milliseconds
const unsigned long RETURN_DELAY_MS = 1000; // Wait 1 second before returning to 0 degrees
const unsigned long PING_INTERVAL_MS = 100;

Servo myServo;
bool isOpen = false;
unsigned long lastInRangeTime = 0;

float getDistanceCM() {
  // Ensure the trigger pin is LOW
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);

  // Send a 10-microsecond HIGH pulse to trigger a measurement
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  // Read the echo pulse duration (30 ms timeout is approximately 500 cm)
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);

  // Calculate distance: (duration * speed of sound, 0.0343 cm/us) / 2
  return (duration * 0.0343f) / 2.0f;
}

void setup() {
  Serial.begin(115200);

  // Configure the ultrasonic sensor pins
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  // Allow ESP32Servo to allocate timers
  ESP32PWM::allocateTimer(0);
  ESP32PWM::allocateTimer(1);
  ESP32PWM::allocateTimer(2);
  ESP32PWM::allocateTimer(3);

  // Configure a standard 50 Hz signal and SG90 pulse widths (500-2400 us)
  myServo.setPeriodHertz(50);
  myServo.attach(SERVO_PIN, 500, 2400);

  // Start at 0 degrees
  myServo.write(0);
  delay(500);
}

void loop() {
  float d1 = getDistanceCM();
  delay(30);
  float d2 = getDistanceCM();
  unsigned long now = millis();

  bool validHit = (d1 > 2.0f && d1 <= DISTANCE_THRESHOLD) &&
                  (d2 > 2.0f && d2 <= DISTANCE_THRESHOLD);

  Serial.print("Distance: ");
  Serial.print(d2);
  Serial.println(" cm");

  if (validHit) {
    lastInRangeTime = now;
    if (!isOpen) {
      myServo.write(90); // Move to 90 degrees
      isOpen = true;
    }
  } else if (isOpen && (now - lastInRangeTime >= RETURN_DELAY_MS)) {
    myServo.write(0); // Return to 0 degrees after 1 second out of range
    isOpen = false;
  }

  delay(PING_INTERVAL_MS);
}
```
 
  ---

