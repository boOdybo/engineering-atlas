# Engineering Atlas

![Technical overview: Engineering Atlas](readme-assets/overview.svg)

**Interactive Arabic learning atlas for analog electronics, embedded systems and edge-AI foundations.**

[Explore the live Engineering Atlas →](https://boodybo.github.io/engineering-atlas/) · [Analog track](analog.html) · [Embedded track](embedded.html) · [Arabic project guide](README_AR.md)

Engineering Atlas is a self-contained, right-to-left learning website that connects circuit fundamentals to firmware and system integration. It uses annotated diagrams, worked examples, short quizzes and browser-based calculators rather than requiring specialized simulation software.

## 01 · System flow

Two topic tracks feed a shared lesson library. Browser-side interactions let the learner explore diagrams, practice idealized calculations and mark lesson progress locally.

```mermaid
flowchart LR
    A["Track or keyword search"]:::input
    B["Search index and filters"]:::logic
    C["Analog electronics"]:::logic
    D["Embedded and intelligent systems"]:::logic
    E["14 responsive lesson pages"]:::output
    F["Self-check quizzes"]:::logic
    G["Idealized calculator tools"]:::logic
    H["Local progress storage"]:::data
    I["Learning library and progress"]:::output
    A --> B
    B --> C
    B --> D
    C --> E
    D --> E
    E --> F
    E --> G
    E -->|Mark completion| H
    F --> I
    G --> I
    H --> I
    classDef input fill:#123E43,stroke:#2DD4BF,color:#E6FFFB,stroke-width:2px
    classDef logic fill:#173C62,stroke:#60A5FA,color:#EFF6FF,stroke-width:2px
    classDef data fill:#553E20,stroke:#F59E0B,color:#FFF7DB,stroke-width:2px
    classDef output fill:#184A36,stroke:#4ADE80,color:#ECFDF5,stroke-width:2px
    classDef guard fill:#334155,stroke:#94A3B8,color:#F1F5F9,stroke-width:2px
```

**Color key:** Teal = input · Blue = processing · Amber = settings/storage · Green = output · Slate = constraints

## 02 · Explore two learning tracks

| Analog and signal fundamentals | Embedded and intelligent systems |
| --- | --- |
| [Signals, time and frequency](lessons/signals.html) | [MCU architecture and boot](lessons/mcu.html) |
| [R, C and L fundamentals](lessons/components.html) | [Sleep and power budgeting](lessons/low-power.html) |
| [DC blocking and AC coupling](lessons/dc-blocking.html) | [Over-the-air firmware updates](lessons/ota.html) |
| [Frequency-domain filtering](lessons/filters.html) | [ESP32 networking](lessons/networking.html) |
| [Operational-amplifier fundamentals](lessons/amplification.html) | [Digital audio and I2S](lessons/digital-audio.html) |
| [Analog audio front end](lessons/analog-audio.html) | [Speech-to-text concepts](lessons/stt.html) |
| [ADC and sampling](lessons/adc.html) | [ESP32 and AI integration](lessons/integration.html) |

## 03 · Interactive laboratory

| Tool | What it illustrates |
| --- | --- |
| RC response | Cutoff frequency and low-/high-pass response, with a live canvas plot |
| Battery estimate | Duty-cycle average current and idealized battery runtime |
| PCM audio estimate | Uncompressed audio data rate and storage size |

These are educational idealized calculations, not calibrated measurements or engineering certification. Actual hardware behavior will depend on component tolerances, implementation, losses and operating conditions.

### Learning experience

- **14 lesson pages** with internal navigation, explanatory content and diagrams.
- Two-track library with keyword search and topic filtering.
- Short self-check quizzes with immediate feedback.
- Completion markers stored locally in the browser; no account required.
- 15 locally bundled SVG illustrations and responsive Arabic RTL layout.

## 04 · Design and implementation

```text
index.html       Library, search, track filter
analog.html      Analog learning track
embedded.html    Embedded learning track
lessons/         Individual lessons and contextual calculators
assets/
  app.js         Search, progress, quizzes, calculator interactions
  style.css      Responsive right-to-left visual system
  search.json    Lesson search index
  *.svg          Local technical illustrations
README_AR.md     Original Arabic project guide
```

The site uses HTML, CSS, vanilla JavaScript and SVG. There is no build process, backend, remote JavaScript library or runtime network service. External reference links are optional reading; they are not bundled as site assets. Clipboard access is only used when a visitor chooses to copy a lesson URL.

## 05 · Run locally

Keep the source folders together and open `index.html` in a browser. Alternatively, serve the project directory using any static HTTP server, for example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` after starting the server. The site can also be hosted as static files on GitHub Pages.

## 06 · Verification

- All 17 HTML pages and 14 search-index entries resolve their referenced local files and anchors.
- JavaScript syntax checked with Node.js.
- Tested calculator outputs for representative and changed inputs, plus invalid-input handling, using the actual script.
- Tested track filtering, text search, empty-result behavior, menu, local completion markers and quiz feedback using simulated DOM objects.
- No real hardware or sensor, microphone, cloud AI inference, user analytics or account system is included.

The lesson material is primarily Arabic; component names and established engineering terminology retain their English forms. The existing pages provide optional references to manufacturer documentation and external educational resources. Those external materials remain subject to their respective rights and terms.
