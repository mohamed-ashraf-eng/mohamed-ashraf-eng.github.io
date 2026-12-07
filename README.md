# Mohamed Ashraf Ramadan — Portfolio

A responsive, accessible personal engineering portfolio built with plain HTML, CSS, and JavaScript.

## Portfolio sections

- Introduction and professional links
- Featured engineering projects, led by PrecisionDrive
- Technical skills grouped by practical area
- Technical experience and student activities
- ITI Mahara-Tech course certificates
- Academic education
- About and contact information

## Featured project: PrecisionDrive

ESP32-based DC motor speed control prototype featuring Open-Loop fixed-PWM operation and Closed-Loop PI speed regulation with encoder feedback. The project uses ESP-IDF, FreeRTOS, LEDC PWM, a BTS7960 motor driver, and a local Wi-Fi browser dashboard.

The portfolio links to the project repository, report, presentation, hardware photo, dashboard photo, and functional architecture image.

## Main files

```text
/
├── index.html
├── styles.css
├── script.js
├── README.md
├── DEPLOYMENT_GUIDE_AR.md
└── assets/                         # Existing repository assets; keep this folder
    ├── favicon.svg
    ├── documents/
    │   └── Mohamed_Ashraf_Ramadan_Embedded_Systems_CV.pdf
    └── projects/
        ├── ev-control-cover.svg
        ├── timer-led-cover.svg
        └── atmega32-clock-cover.png
```

## Preview locally

Open `index.html` in a browser, or use VS Code Live Server for a local preview.

## Publish

This is a static GitHub Pages site. Upload the updated root files to the existing repository's `main` branch. Follow [`DEPLOYMENT_GUIDE_AR.md`](DEPLOYMENT_GUIDE_AR.md) for the Arabic step-by-step instructions.

**Important:** Do not delete the existing `assets/` folder. The website uses the existing CV, favicon, and project cover images from that folder.

## Content accuracy

- PrecisionDrive is described as an educational prototype, not an industrial safety system.
- Encoder acquisition is described as Encoder A rising-edge counting (x1), not x4 quadrature decoding.
- AIoT is presented as an area of interest, not as a claim of completed AI model development.
- Skill descriptions avoid percentage ratings and distinguish practical project use from foundational knowledge.
