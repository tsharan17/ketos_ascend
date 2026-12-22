<div align="center">

<img src="docs/images/banner.svg" alt="Ketos ASCEND" width="100%">

# Ketos ASCEND

## ***"Fly without GPS. Dock, charge, fly again."***

**Team Ketos' entry for the ISRO Robotics Challenge 2026 (ASCEND).**<br>
An autonomous drone designed to navigate without GPS and recharge itself by docking.

[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![competition: ISRO Robotics Challenge 2026](https://img.shields.io/badge/competition-ISRO%20Robotics%20Challenge%202026-ff7a00)
![team: Ketos](https://img.shields.io/badge/team-Ketos-6f42c1)
![code: not published here](https://img.shields.io/badge/code-not%20published%20here-lightgrey)
![awards: ISRO semi-finalist](https://img.shields.io/badge/awards-ISRO%20semi-finalist-d4a017)

<table>
  <tr>
    <td align="center" width="25%"><h3>🧭 No GPS</h3><sub>Onboard perception for navigation</sub></td>
    <td align="center" width="25%"><h3>🔌 Self-charging</h3><sub>Docking-based recharging</sub></td>
    <td align="center" width="25%"><h3>📶 Gated radio</h3><sub>Hardware-gated communication</sub></td>
    <td align="center" width="25%"><h3>🤖 End to end</h3><sub>Autonomous mission execution</sub></td>
  </tr>
</table>

*Team Ketos, ISRO Robotics Challenge 2026 (ASCEND)*

</div>

---

## Contents

[Achievements](#achievements) · [About](#about) · [Status](#status) · [Team](#team) · [Licence](#licence)

## Achievements

🏁 **Semi-finalist**, ISRO URSC 2026, with T Sharan as team lead

## About

ASCEND is Team Ketos' project for the **ISRO Robotics Challenge 2026**. The team was selected for the
elimination round and reached the semi-final.

The design goals:

| Goal | What it means |
|---|---|
| 🧭 **GPS-denied navigation** | The drone finds its way using onboard perception instead of satellites |
| 🔌 **Docking-based charging** | It lands on a dock to recharge, so a mission is not limited to one battery |
| 📶 **Hardware-gated communication** | The radio link is controlled in hardware |
| 🤖 **Autonomous missions** | Take-off to docking without a pilot |

```mermaid
flowchart LR
    A([Take off]) --> B[Navigate<br/>without GPS] --> C[Carry out<br/>the mission] --> D[Return and dock] --> E[Recharge]
    E --> A
```

## Status

> [!NOTE]
> This repository currently holds only the project page and licence. **No flight code, CAD or test results are
> published here yet.** The points above describe the design, not measured performance.

## Team

**Team Ketos**, led by T Sharan.

## Licence

[MIT](LICENSE).
