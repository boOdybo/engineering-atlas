# Engineering Atlas

**Interactive Arabic learning atlas for analog electronics, embedded systems and edge-AI foundations.**

[Explore the live Engineering Atlas →](https://boodybo.github.io/engineering-atlas/) · [Analog track](analog.html) · [Embedded track](embedded.html) · [Arabic project guide](README_AR.md)

Engineering Atlas is a self-contained, right-to-left learning website that connects circuit fundamentals to firmware and system integration. It uses annotated diagrams, worked examples, short quizzes and browser-based calculators rather than requiring specialized simulation software.

## Explore two learning tracks

| Analog and signal fundamentals | Embedded and intelligent systems |
| --- | --- |
| [Signals, time and frequency](lessons/signals.html) | [MCU architecture and boot](lessons/mcu.html) |
| [R, C and L fundamentals](lessons/components.html) | [Sleep and power budgeting](lessons/low-power.html) |
| [DC blocking and AC coupling](lessons/dc-blocking.html) | [Over-the-air firmware updates](lessons/ota.html) |
| [Frequency-domain filtering](lessons/filters.html) | [ESP32 networking](lessons/networking.html) |
| [Operational-amplifier fundamentals](lessons/amplification.html) | [Digital audio and I2S](lessons/digital-audio.html) |
| [Analog audio front end](lessons/analog-audio.html) | [Speech-to-text concepts](lessons/stt.html) |
| [ADC and sampling](lessons/adc.html) | [ESP32 and AI integration](lessons/integration.html) |

## Interactive laboratory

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

## Design and implementation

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

## Run locally

Keep the source folders together and open `index.html` in a browser. Alternatively, serve the project directory using any static HTTP server, for example:

```bash
python -m http.server 8000
```

Open `http://localhost:8000` after starting the server. The site can also be hosted as static files on GitHub Pages.

## Verification

- All 17 HTML pages and 14 search-index entries resolve their referenced local files and anchors.
- JavaScript syntax checked with Node.js.
- Tested calculator outputs for representative and changed inputs, plus invalid-input handling, using the actual script.
- Tested track filtering, text search, empty-result behavior, menu, local completion markers and quiz feedback using simulated DOM objects.
- No real hardware or sensor, microphone, cloud AI inference, user analytics or account system is included.

The lesson material is primarily Arabic; component names and established engineering terminology retain their English forms. The existing pages provide optional references to manufacturer documentation and external educational resources. Those external materials remain subject to their respective rights and terms.
