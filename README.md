# EchoSim — Ultrasonic Smart Navigation Emulator

> A browser-native ultrasonic navigation emulator that turns spatial sensing into immediate, accessible feedback.

[![Live Site](https://img.shields.io/badge/Live_Site-ultrasim.vercel.app-01472e)](https://ultrasim.vercel.app/)
![Status](https://img.shields.io/badge/Status-active-0d1117?style=flat-square&labelColor=0d1117)
![Stack](https://img.shields.io/badge/Stack-Vanilla_HTML%2FCSS%2FJS-0d1117?style=flat-square&labelColor=0d1117)



## Overview

EchoSim demonstrates how ultrasonic sensing can detect obstacles and translate distance into visual, audio, voice, and haptic feedback. Its dependency-free browser architecture makes the sensing model easy to inspect, run locally, and adapt for accessibility education.

## Key Capabilities

- **Deterministic sensing logic:** Ray-based obstacle detection models distance, material reflectivity, incidence angle, and specular loss.
- **Real-time feedback:** Canvas telemetry, stereo proximity pings, speech alerts, and optional soft vibration pulses respond as the simulated user moves.
- **Portable delivery:** Vanilla HTML, CSS, and JavaScript run in a modern browser without a build step or external runtime.

## Interactive Environments

- Indoor hallway navigation
- Street-crossing scenarios with moving pedestrians and vehicles
- Blindfold mode for audio-first navigation practice
- User-placed obstacles, including walls, cars, glass, fabric, curbs, overhangs, poles, and pedestrians

## Controls

| Key | Action |
|---|---|
| W / Up Arrow | Move forward |
| S / Down Arrow | Move backward |
| A | Move left |
| D | Move right |
| Q / Left Arrow | Turn left |
| E / Right Arrow | Turn right |

The simulator also provides on-screen controls for movement, scene editing, sensing range, beam spread, audio mode, and haptic feedback.

## Technology Stack

- **HTML5** — Application structure
- **CSS3** — Responsive styling and layout
- **JavaScript** — Simulation, interaction, and feedback logic
- **Canvas API** — Environment rendering and live signal visualization
- **Web Audio API** — Stereo proximity pings
- **Web Speech API** — Voice announcements
- **Vibration API** — Optional soft, distance-variable haptic pings on supported devices

## Project Structure

```text
EchoSim/
├── .github/workflows
|   ├──commitlint.yml
├── app/
│   ├── app.js
│   ├── ascii-art.jpg
│   ├── echosim.css
│   └── index.html
├── LICENSE
└── README.md
```

## Quick Start

1. Clone the repository:

   ```bash
   git clone https://github.com/sensei-oh/EchoSim.git
   ```

2. Open the project directory:

   ```bash
   cd EchoSim
   ```

3. Open `app/index.html` in a modern browser, or run the project through a local static-file server such as VS Code Live Server.

## Educational Use

EchoSim is useful for exploring ultrasonic obstacle detection, feedback design for assistive navigation, and real-time browser interactions with Canvas and Web APIs.

## Limitations

EchoSim is a software emulator, not a physical navigation aid. Its detection, material responses, audio, voice, and haptic cues are simulated for demonstration and educational use and must not replace certified mobility tools or real-world safety practices.

## Future Improvements

- Integrate physical sensors such as HC-SR04 with Arduino or ESP32 hardware.
- Add environmental mapping and additional configurable scenarios.
- Support wearable haptic hardware with directional feedback.

## Contributing

Contributions and improvements are welcome. Fork the repository, create a focused branch, and submit a pull request using Conventional Commits.

## Author

**sensei-oh**

GitHub: [@sensei-oh](https://github.com/sensei-oh)

Repository: [EchoSim](https://github.com/sensei-oh/EchoSim)

## License

This project is licensed under the [MIT License](LICENSE).
