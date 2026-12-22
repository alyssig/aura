# AURA

**Campus escort & conversational robotics**

AURA is an independent robotics project by [Alyssia (Gabrielle) Gaston](https://alyssia-gaston.netlify.app/), a Computer Science student at the University of South Carolina. The concept is designed to accompany students between campus destinations and support polite, two-way AI voice conversation.

## Project presentation

[View AURA — Campus Escort Robotics: Project Overview (PDF)](https://alyssia-gaston.netlify.app/assets/aura-project-overview.pdf)

A 12-slide overview of the CAD assembly, proposed hardware and software architecture, interaction design, and development plan. The supporting concept animation illustrates planned behavior.

[Download the PowerPoint with embedded concept animation](https://alyssia-gaston.netlify.app/assets/aura-project-overview.pptx)

## Intended experience

A student requests an escort to a campus destination. AURA would travel alongside them at a suitable pace, account for accessibility needs, and offer conversation during the journey.

### Planned capabilities

- App-based requests with a selected campus destination.
- Polite, two-way AI voice conversation, with the option to travel quietly.
- Autonomous navigation and route selection informed by accessibility needs.
- Detection of approaching vehicles, pedestrians, and obstacles.
- Movement adapted to the student's pace.
- Clear recording disclosures and defined privacy and retention controls.
- A physical emergency contact button, subject to an approved campus integration.

These are development goals, not demonstrated capabilities. Vehicle detection alone would not establish safe road-crossing behavior. No university endorsement, deployment, or physical protection capability is claimed.

## Current status

**CAD and concept development.** Current work covers CAD assembly and arm/gripper design using a downloaded reference quadruped platform. There is no physical AURA prototype yet.

This repository contains project documentation and two Autodesk Fusion screenshots of the current local CAD assembly, including the arm/gripper and proposed computing, sensing, and audio hardware. The CAD source files are not included here. Navigation, speech interaction, the request app, and emergency integration have not been implemented or validated.

## Computing and sensing plan

The local reference CAD includes a Raspberry Pi 4 board model and a Pi camera model. The updated assembly adds provisional computer, sensor, microphone, and speaker envelopes and housings. These represent CAD packaging studies, not selected electronics or a validated AI system.

The intended system still needs:

| Function | Hardware and integration to define |
| --- | --- |
| Onboard computing | Compute board selection, mounting, cooling, and power budget |
| Conversation | Microphones, speaker, speech recognition, dialogue software, and speech output |
| Navigation and awareness | Camera coverage, additional distance/obstacle sensing, localization, and vehicle/pedestrian detection |
| Motion control | Motor controllers, feedback, and independent stop behavior |
| Power and connectivity | Battery, power distribution, wiring, and wireless communications |

The conversation system should be separated from motion and stopping decisions. Internet-dependent conversation must not be required for the robot to stop.

## CAD assembly views

### Integrated CAD assembly

![AURA campus escort robot CAD assembly with arm, gripper, front sensor pod and rear electronics enclosure](assets/aura-cad-assembly.png)

Three-quarter view of AURA’s campus escort robot CAD study, showing the arm and gripper, front sensor pod, and proposed computing and audio enclosure. Assembly uses a reference quadruped platform; hardware and autonomous functions remain unvalidated.

### Side profile & component layout

![Side profile of AURA showing the arm configuration and proposed computing, sensing and audio modules](assets/aura-cad-side-profile.png)

Side view showing the arm configuration and the arrangement of proposed computing, sensing, and audio modules on the reference quadruped platform. CAD design study; functional testing remains future work.

### Design provenance

The quadruped platform is downloaded reference geometry, not an original quadruped design by the project author. The screenshots document the arm/gripper and proposed electronics layout assembled around that reference. Original source and redistribution permissions still need to be confirmed before publishing reference CAD source files.

## Development priorities

- Define the electronics layout and sensor coverage without obstructing the arm or legs.
- Select computing, audio, sensing, and power hardware against measured requirements.
- Prototype speech interaction separately from robot motion.
- Evaluate navigation, obstacle detection, and stopping in simulation and controlled tests.
- Define consent, recording, and emergency communication behavior.
- Publish reproducible demonstrations and test results as functionality becomes available.

[Portfolio](https://alyssia-gaston.netlify.app/) · [GitHub](https://github.com/alyssig)
