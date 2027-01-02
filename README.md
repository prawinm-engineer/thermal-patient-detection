# Thermal Patient Presence Detection

**Bed-exit alerts without conventional video monitoring**  

*Biomedical Engineering · Patient monitoring · Nurse-call integration*

<p align="center">
  <img src="docs/prototype.webp" width="650" alt="Breadboard prototype in front of a laptop displaying the thermal map and presence indicator">
  <br>
  <em>Bench prototype showing the thermal map and live presence indicator.</em>
</p>

## Dashboard preview

[Download the ZIP](https://github.com/prawinm-engineer/thermal-patient-monitoring/archive/refs/heads/main.zip), extract it and open **demo.html**. The prototype’s original thermal display and colour palettes run on a loop of simulated readings. Device settings, live communication, recording and model controls are excluded. No real alerts are sent.

## When does an empty bed need attention?

An empty bed at the start of a shift and an empty bed moments after a patient gets up can look exactly the same. The difference is **what happened before the bed became empty**.

This project explores how a bedside thermal sensor could recognise that change and notify a nurse through the ward’s existing nurse-call system.

## The idea

Instead of recording conventional video, the system looks for changes in the pattern of warmth across the bed. It tracks occupancy over time so that a sustained departure can be distinguished from a brief movement.

```mermaid
flowchart TD
    A[Observe the thermal pattern] --> B{Bed previously occupied?}
    B -->|No| C[Continue monitoring]
    B -->|Yes| D{Sustained departure?}
    D -->|No| C
    D -->|Yes| E[Request a staff check]
    E --> F[Nurse-call system]
```

## A bedside example

| What happens | Intended response |
| --- | --- |
| A bed is waiting for a patient | Remain quiet |
| The patient turns or changes position | Continue monitoring |
| The patient leaves the bed and remains away | Request a staff check through the nurse-call system |

## Design priorities

- **Patient dignity** — Monitor occupancy without recording recognisable video of the room.
- **Meaningful alerts** — Use the sequence of events to decide when a change deserves attention.
- **Familiar workflow** — Route the notification through the call system staff already use.

A bed-exit notification gives staff a reason to check on the patient. It cannot establish whether a fall occurred or why the patient left.

---

**[Prawin M](https://github.com/prawinm-engineer)** · Project developer and maintainer  
Biomedical Engineering · PSG College of Technology
