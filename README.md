# Heart Dust Animation

A luminous particle animation built with HTML5 Canvas and vanilla JavaScript. Tens of thousands of glowing dust particles burst outward along curved Bézier trajectories to assemble into an organic, radiant heart shape.

## ✨ Features

- **Pure Vanilla Stack**: Single file, zero dependencies, no build tools required.
- **High Performance**: Renders 15,000–30,000+ particles smoothly using typed arrays (`Float32Array`), pre-rendered radial sprite canvases, and additive blending (`lighter`).
- **Dynamic Physics & Math**:
  - Parametric heart equation with arc-length re-parameterization for even particle distribution.
  - Gaussian dispersion to emulate realistic settled powder and ambient stray dust.
  - Quadratic Bézier arcs with breathing oscillation once assembled.
- **Responsive & DPI-Aware**: Automatically scales to viewport size and supports High-DPI / Retina screens (`devicePixelRatio`).
- **Interactive**: Minimalist replay controls and accessibility considerations (`prefers-reduced-motion`).

## 🚀 Getting Started

Simply open [`heart-dust-animation.html`](heart-dust-animation.html) directly in any modern web browser:

- **Double-click** the `heart-dust-animation.html` file, or
- **Drag and drop** it into your browser, or
- **Run a local server** (optional):
  ```bash
  # Using Python
  python3 -m http.server 8000

  # Using Node (npx)
  npx serve .
  ```
  Then navigate to `http://localhost:8000`.

## 📁 Project Structure

```text
Heart Dust Animation/
├── heart-dust-animation.html   # Main application (HTML, CSS, Canvas animation script)
└── README.md                   # Project documentation
```

## 🎨 Customization

You can easily tweak visual parameters directly inside `heart-dust-animation.html`:
- **Color Palette (`TINTS`)**: Modify the hex codes in the `TINTS` array to change the dust colors.
- **Particle Count (`particleCount()`)**: Adjust the base particle quantity (default: ~26,000).
- **Background (`--stage`, `BG`)**: Customize background stage tone.
