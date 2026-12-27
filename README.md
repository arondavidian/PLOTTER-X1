# PLOTTER X1
### Custom A4 Desktop Pen Plotter

![PLOTTER X1](Images/Project/plotter-x1-overview.jpg)

**PLOTTER X1** is a custom-designed A4 desktop pen plotter developed as a personal engineering project.

The project focuses on mechanical design, 3D printing, linear motion systems and motion control. Its goal is to create a compact and modular machine capable of producing precise drawings on A4 paper.

This repository documents the design process, mechanical components, prototypes and development progress.

---

## Project Specifications

| Feature | Specification |
|---|---|
| Working area | A4 — 210 × 297 mm |
| Motion system | Cartesian X/Y |
| Linear guides | MGN12H linear rails |
| Stepper motors | NEMA 17 |
| Transmission | GT2 timing belts |
| Pen diameter | 8 mm |
| Pen lifting distance | 5 mm |
| Pen lift actuator | MG90S micro servo — planned |
| Manufacturing | FDM 3D printing |

## Mechanical Design

The machine is being developed using individually designed mechanical components.

### 1. Pen-Lifting Mechanism

![Pen mechanism](Images/Pen-Mechanism/pen-mechanism.jpg)

A custom pen holder and lifting assembly designed around two vertical rectangular guide rods.

The design includes a moving pen holder, an 8 mm pen opening and a rack-and-pinion lifting concept. It is intended to provide a 5 mm vertical pen movement, controlled by an MG90S micro servo.

**Development status:** Mechanical design in progress. Final actuator integration and motion testing are still required.

### 2. X/Y Linear Rail Connector

![Rail connector](Images/Rail-Connector/rail-connector.jpg)

A custom mechanical connector designed for the machine's linear rail structure.

The component provides dedicated mounting points and a compact connection between mechanical elements. It is designed around the MGN12H linear rail system.

**Development status:** CAD design created. Final fit must be checked against the actual rails and carriages.

### 3. Inverted NEMA 17 Motor Mount

![Motor mount](Images/Motor-Mount/motor-mount.jpg)

A custom mounting bracket designed to hold a NEMA 17 stepper motor in an inverted position.

The motor body sits above the bracket, with its shaft pointing downward. The bracket is designed to wrap around the ends of the two X-axis rails, with a central motor mounting area.

**Development status:** Updated CAD design. Physical fit and alignment with the motor, rails and pulley still need to be verified.

### 4. Y-Axis GT2 Belt Support

![GT2 belt support](Images/Belt-System/belt-system.jpg)

A custom belt-retention component designed for the Y-axis transmission system.

It uses a screw-based clamping arrangement to hold the GT2 timing belt in position and transfer motion to the Y-axis assembly.

**Development status:** CAD design created. Final belt alignment and tension need to be checked during assembly.

---

## Project Gallery

Additional images showing CAD models, individual components, prototypes and assembly progress will be added as development continues.

## 3D Models and Downloads

The 3D models and printable files are not hosted in this GitHub repository.

They will be made available separately through my Cults3D profile.

**Cults3D profile:**: https://cults3d.com/en/users/AronDa/3d-models

Please check the Cults3D page for model availability, file formats and download conditions.

---

## Tools and Technologies

- 3D CAD modelling
- FDM 3D printing
- MGN12H linear motion systems
- NEMA 17 stepper motors
- GT2 belt transmission
- Mechanical prototyping
- Electronics and motion control

## Development Status

**PLOTTER X1 is currently under development.**

The mechanical design is being developed progressively. Component integration, electronics and motion testing will be documented as the project advances.

## Project Updates

This repository will be updated with:

- New mechanical designs
- CAD renders and photographs
- Assembly progress
- Technical specifications
- Improvements and design revisions

---

## About This Project

PLOTTER X1 is an independent engineering project exploring mechanical design, prototyping and desktop automation.

The purpose of this repository is to document the development process and share the progress of the machine.

**Follow the project to see how PLOTTER X1 evolves.**
