# Hi, I'm Xavier 👋

Engineering student who likes building robots, figuring out why they fail, and fixing them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-xphillips-blue)](https://linkedin.com/in/xphillips)

---

## About

- Bachelor of Engineering (Honours), **Monash University**, intending to specialise in Mechanical Engineering
- Arm subteam at **Monash Nova Rover**, developing a cable-driven wrist for the rover's arm
- 2025 School Dux, Viewbank College (98.95 ATAR)
- Selected for **VCE Top Designs 2026** (Melbourne Museum): AutoBerryPicker was one of ten Systems Engineering projects chosen statewide
- Interested in robotics, mechatronics and aerospace. Currently learning more about computer vision, embedded systems and control
- Tutor VCE Maths Methods & Physics outside of engineering
- Outside engineering, I enjoy flying gliders and learning more about aviation

---

## Featured Projects

### [stepper-blinds-driver](https://github.com/xavier-phillips/stepper-blinds-driver)
<img src="https://github.com/xavier-phillips/stepper-blinds-driver/raw/main/docs/hero-internals.jpg" width="400" alt="stepper-blinds-driver with the lid removed, showing the sprocket and custom PCB">

A NEMA 17 retrofit driver for beaded-chain roller blinds, designed to run under 40dB, where commercial geared blind motors run above 50dB.

- Custom two-layer PCB designed in KiCad (my first from scratch), integrating the ESP32-C6, TMC2209, MP1584EN and screw terminals
- When the first board destroyed its ESP32-C6, measuring it with a multimeter showed the 5V and 3.3V rails missing, which traced back to a mirrored footprint. Fixed in the next revision
- Direct-drive NEMA 17 with the TMC2209 in StealthChop2, avoiding the gearbox noise of commercial blind motors
- Basic serial CLI in C++ for manual control, using [FastAccelStepper](https://github.com/gin66/FastAccelStepper)
- `C++` `ESP32` `KiCad` `Onshape`

### [AutoBerryPicker](https://github.com/xavier-phillips/AutoBerryPicker)
<img src="https://github.com/xavier-phillips/AutoBerryPicker/raw/main/images/final-assembly.jpg" width="400" alt="Completed AutoBerryPicker device">

An autonomous 3DOF robotic arm that uses vision to detect and pick strawberries. Built as my VCE Systems Engineering Unit 3 & 4 folio project and selected for Top Designs 2026.

- Python + OpenCV colour detection with 0% false positives in recognition testing
- PD control to track targets and centre the arm on them in 3D space
- Arduino + L298N driving a 12V linear actuator and MG996R servos, Onshape CAD, FDM 3D printing
- 15-week development log and ten diagnostic tests against the design brief
- `Python` `OpenCV` `Arduino` `Onshape`

### [exoARM](https://github.com/xavier-phillips/exoARM)
<img src="https://github.com/xavier-phillips/exoARM/raw/main/images/hero-final-device.jpg" width="400" alt="Completed exoARM device">

A first-class-lever elbow exoskeleton that amplifies lifting, pushing and pulling force to reduce workplace injury. Built as my VCE Systems Engineering Unit 1 & 2 folio project.

- 535N calculated maximum force, 60° range of motion, 125ms measured input latency against a 500ms target
- Arduino + L298N motor control
- Water-jet cut 8mm aluminium chassis designed in Inventor
- `C++` `Arduino` `Inventor CAD`

---

*More detailed documentation, testing results and development logs are available in each project's README.*
