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

- **Circuit schematic:** [Add image or link, e.g. `img/schematic.png`.]
- **PCB design:** [Add board layout, fabrication files, or a link to them.]
- **PCB fabrication and assembly notes:** Etching by hand on one layer copper board with heat to attach photo paper.
- **Enclosure/mechanical design:** [Add drawing, dimensions, or CAD files.]
- **Design files:** [List filenames and explain which tool or version was used.]

## 5. Bill of Materials (BOM)

| Identifier | Component and specification | Quantity | Source / datasheet | Cost |
| :---: | :--- | :---: | :--- | :---: |
| U1 | ATtiny13A Microcontroller | 1 | [[Link]](https://cdn-reichelt.de/documents/datenblatt/A200/DS_ATTINY13A.pdf) | 35 Baht |
| U2 | HC-SR04 Ultrasonic Sensor | 1 | [Link] | 85 Baht |
| [M1] | Micro Servo Motor  | 1 | [Link] | 45 Baht |
| LED1 | 5V LED Strip | [#] | [Link] | 35 Baht |
| SW1 | Push Button Switch | [#] | [Link] | 10 Baht |
| PCB1 | PCB Board | [#] | [Link] | 50 Baht |
**Estimated total cost:** 260 Baht

## 6. Engineering Calculations

> Show your assumptions, equations, units, and component datasheet limits. Include only calculations relevant to your design.

- **Power supply/current budget:** [Show the expected current draw and verify that the supply and wiring are suitable.]
- **Sensor range or timing:** [Show how you selected detection distance, delay, or sampling interval.]
- **Actuator requirements:** [Explain how you checked that the motor/servo can move the lid and handle its load.]
- **Other calculations:** [Add calculations relevant to your design.]

## 7. Construction & Implementation

- **Build steps:**
  1. Wire all parts correctly
  2. Test for errors
  3. place in Trashcan
  4. Secure components in place
- **Controller/code:** [Describe the software, libraries, and how to upload or run it. Link code files in this repository.]
- **Construction photographs:**
  - PCB: [Add image/link]
  - Wiring: [Add image/link]
  - Enclosure and mechanism: [Add image/link]
  - Finished project: [Add image/link]
- **Build issues and changes:** [Describe what changed from the original design and why.]

## 8. Test Evidence & Measurements

> Record actual results. State the test setup and conditions so someone else can repeat each test.

| Test | Setup / conditions | Expected result | Actual result | Pass / fail |
| :--- | :--- | :--- | :--- | :--- |
| [Detection test] | [Distance, lighting, etc.] | [Expected behavior] | [Observed behavior] | [Pass/fail] |
| [Lid opening test] | [Load or conditions] | [Expected behavior] | [Observed behavior] | [Pass/fail] |
| [Lid closing test] | [Delay or conditions] | [Expected behavior] | [Observed behavior] | [Pass/fail] |
| [Power/runtime test] | [Supply and duration] | [Expected behavior] | [Observed behavior] | [Pass/fail] |

- **Test photos/video:** [Add links.]
- **Known limitations:** [What does not work yet, or under what conditions is performance limited?]

## 9. Fault Log & Diagnostics

| Symptom / fault | Diagnostic evidence | Cause | Correction | Retest result |
| :--- | :--- | :--- | :--- | :--- |
| [What happened?] | [Measurements or observations] | [Cause, if known] | [What you changed] | [Result] |

## 10. Operating Instructions & Maintenance

- **Startup:** Hit the Switch button to turn on.
- **Normal operation:** servo arm push 
- **Shutdown:** [Explain how to turn it off safely.]
- **Maintenance:** [Cleaning, battery replacement, inspection, or other upkeep.]
- **Limitations and warnings:** [State operating limits and anything users should avoid.]

## 11. Individual Contributions

- **Warankron Raktapongpaisal:** Designed PCB, PCB assembly, testing, documenting
- **Wuttiworakij Tubtim:** Designed Schematic, PCB etching, testing, documenting


---

**Before submitting:** Replace all bracketed prompts, verify measurements and units, check that image links work, and make sure the report describes what you actually built and tested.
