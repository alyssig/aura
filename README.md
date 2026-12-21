# AURA

**Campus escort & conversational robotics**

AURA is an independent robotics project by [Alyssia (Gabrielle) Gaston](https://alyssia-gaston.netlify.app/), a Computer Science student at the University of South Carolina. The concept is designed to accompany students between campus destinations and support polite, two-way AI voice conversation.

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

This repository currently contains project documentation and two reference quadruped renders. The updated arm/gripper assembly is being developed separately and is not included here. Navigation, speech interaction, the request app, and emergency integration have not been implemented or validated.

## Computing and sensing plan

The local reference CAD includes a Raspberry Pi 4 board model and a Pi camera model. Their presence represents component geometry, not working electronics or a validated AI system.

The intended system still needs:

| Function | Hardware and integration to define |
| --- | --- |
| Onboard computing | Compute board selection, mounting, cooling, and power budget |
| Conversation | Microphones, speaker, speech recognition, dialogue software, and speech output |
| Navigation and awareness | Camera coverage, additional distance/obstacle sensing, localization, and vehicle/pedestrian detection |
| Motion control | Motor controllers, feedback, and independent stop behavior |
| Power and connectivity | Battery, power distribution, wiring, and wireless communications |

The conversation system should be separated from motion and stopping decisions. Internet-dependent conversation must not be required for the robot to stop.

## Reference CAD renders

The quadruped platform shown below is downloaded reference geometry used for design exploration; it is not an original quadruped design by the project author. The original source and redistribution permissions still need to be confirmed before publishing additional reference CAD files.

![Angled render of the reference quadruped platform](aura-side.jpg)

![Top render of the reference quadruped platform](aura-top.jpg)

These images show the reference platform, not the updated arm/gripper assembly or a functioning campus escort robot.

## Development priorities

- Define the electronics layout and sensor coverage without obstructing the arm or legs.
- Select computing, audio, sensing, and power hardware against measured requirements.
- Prototype speech interaction separately from robot motion.
- Evaluate navigation, obstacle detection, and stopping in simulation and controlled tests.
- Define consent, recording, and emergency communication behavior.
- Publish reproducible demonstrations and test results as functionality becomes available.

[Portfolio](https://alyssia-gaston.netlify.app/) · [GitHub](https://github.com/alyssig)
