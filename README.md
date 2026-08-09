# Interactive Celebration Card

A responsive, web-based interactive celebration card built with HTML5, CSS3, and JavaScript. Features an interactive digital scratch card using the HTML5 Canvas API alongside custom confetti and fireworks particle animations.

## Features

* **Interactive Scratch Card:** HTML5 Canvas implementation using `destination-out` global composite operations, with support for both mouse drag and touch gestures.
* **Auto-Reveal Threshold:** Automatically fades out the scratch layer and triggers celebration effects once 50% of the surface area is cleared.
* **Particle Animations:** Custom JavaScript animations utilizing the Web Animations API for dynamic fireworks and falling confetti upon reveal.
* **Zero External Dependencies:** Built entirely using vanilla HTML, CSS, and JavaScript.

## Tech Stack

* **HTML5:** Canvas API and DOM structuring.
* **CSS3:** Responsive layout, linear gradients, and CSS transitions.
* **JavaScript (ES6+):** Event handling (touch/mouse), canvas context manipulation, pixel data analysis via `getImageData`, and Web Animations API.

## Project Structure

```text
.
├── index.html        # Main card interface, canvas implementation, and animations script
└── README.md         # Project documentation

```

## Getting Started

### Prerequisites

A modern web browser (Google Chrome, Mozilla Firefox, Apple Safari, or Microsoft Edge).

### Installation and Execution

1. Clone or download the repository:
```bash
git clone https://github.com/your-username/interactive-celebration-card.git

```


2. Open `index.html` directly in any web browser, or serve it using a local development server (e.g., VS Code Live Server or `npx serve`).

## Customization Guide

* **Change Scratch Layer Surface:** Modify the linear gradient colors or overlay text within the `initScratchCard()` function:
```javascript
ctx.fillText('Scratch Here to Reveal! ✨', canvas.width / 2, canvas.height / 2);

```


* **Adjust Reveal Sensitivity:** Change the completion percentage threshold (currently set to `0.5` or 50%) inside `checkScratchPercentage()`:
```javascript
if (clearPixels / (pixels.length / 4) > 0.5) { ... }

```


* **Customize Particle Colors:** Update the color hex arrays inside `createMassiveConfetti()` and `createFireworks()` to match your desired visual theme.

## License

This project is open-source and available under the [MIT License](https://www.google.com/search?q=LICENSE).

---
