One Piece — Gear 5 Hover Reveal

«An interactive HTML5 Canvas experiment where moving the cursor across Monkey D. Luffy reveals Gear 5 (Nika) Luffy through a glowing comet trail animation. Built using vanilla JavaScript with no frameworks or build tools.»

"HTML5" (https://img.shields.io/badge/HTML5-Canvas-orange)

"JavaScript" (https://img.shields.io/badge/JavaScript-ES6-yellow)

"Responsive" (https://img.shields.io/badge/Responsive-Yes-brightgreen)

"License" (https://img.shields.io/badge/License-MIT-blue)

---

🌐 Live Demo

Demo: https://krishna-sahu0-0.github.io/One-Piece/

Repository: https://github.com/Krishna-Sahu0-0/One-Piece.git

---

assets/
├── preview.png
└── demo.gif


✨ Features

- Interactive cursor-driven reveal effect using HTML5 Canvas.
- Smooth comet trail generated from a lerped (interpolated) cursor.
- Offscreen canvas masking using "globalCompositeOperation = "source-in"".
- Dynamic white-gold "awakening" glow rendered with radial gradients.
- Dark overlay for improved visual contrast and cinematic appearance.
- Responsive image scaling with "cover"-style rendering.
- High-DPI (Retina) display support using device pixel ratio scaling.
- Touch interaction support for mobile and tablet devices.
- No frameworks, dependencies, or build tools required.
- Self-contained frontend project with a lightweight architecture.

---

🚀 Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- HTML5 Canvas API
- requestAnimationFrame
- Offscreen Canvas Rendering

---

📂 Project Structure

one-piece-gear5-hover-reveal/
│
├── index.html
├── README.md
├── LICENSE
├── images/
│   ├── luffy-base.jpg
│   └── luffy-gear5.jpg
│
└── assets/
    ├── preview.png
    └── demo.gif

---

⚙️ Getting Started

Clone the repository:

git clone https://github.com/Krishna-Sahu0-0/One-Piece.git

Navigate into the project:

cd one-piece-gear5-hover-reveal

Open "index.html" in any modern web browser.

No installation, package manager, or development server is required.

---

🖱️ How It Works

The animation is built entirely with the HTML5 Canvas API.

1. The Gear 5 image is rendered as the background layer.
2. A smoothed cursor position is calculated using linear interpolation (LERP).
3. Cursor positions are stored in a fixed-length trail buffer.
4. Each trail point is rendered as a gradually shrinking circle on an offscreen canvas.
5. The Base Luffy image is composited onto the trail mask using "source-in".
6. The masked canvas is drawn over the background.
7. A glowing radial gradient is rendered at the cursor head to create the "awakening" effect.
8. The animation updates continuously using "requestAnimationFrame" for smooth 60 FPS rendering.

---

🛠️ Customization

The animation behavior can be adjusted by modifying a few constants.

Parameter| Purpose
"TRAIL_LENGTH"| Controls the length of the comet trail.
"HEAD_RADIUS"| Sets the reveal radius around the cursor.
Cursor smoothing factor| Controls cursor lag and animation smoothness.
"OVERLAY"| Adjusts scene darkness.
Glow gradient| Changes the color and intensity of the awakening effect.

Example:

const OVERLAY = "rgba(0,0,0,0.55)";

For a snappier trail:

smooth.x += (mouse.x - smooth.x) * 0.22;
smooth.y += (mouse.y - smooth.y) * 0.22;

---

🎨 Replacing the Images

Replace the image sources with your own artwork.

const bottom = new Image();
const top = new Image();

bottom.src = "./images/luffy-gear5.jpg";
top.src = "./images/luffy-base.jpg";

Ensure both images finish loading before starting the render loop.

let loaded = 0;

const onLoad = () => {
    if (++loaded === 2) draw();
};

bottom.onload = onLoad;
top.onload = onLoad;

---

📱 Browser Support

Tested on the latest versions of:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari

Requires support for:

- HTML5 Canvas
- requestAnimationFrame
- Canvas 2D API

---

💡 Learning Highlights

This project demonstrates practical frontend graphics programming concepts, including:

- Canvas rendering
- Animation loops
- Cursor interpolation (LERP)
- Masking with compositing operations
- Offscreen rendering
- Radial gradients
- Responsive canvas rendering
- Device Pixel Ratio scaling
- Interactive UI effects
- Performance-conscious animation

---

🚀 Future Improvements

- Adjustable animation settings panel.
- Multiple reveal effects.
- Animated particle system.
- Audio interaction.
- Keyboard controls.
- Fullscreen mode.
- Theme customization.
- Image upload support.
- Progressive Web App (PWA) version.

---

⚠️ Disclaimer

One Piece, Monkey D. Luffy, Gear 5, and related characters are the intellectual property of Eiichiro Oda, Shueisha, and Toei Animation.

This project is a non-commercial fan-made technical demonstration intended solely to showcase HTML5 Canvas programming techniques. Replace the included artwork with assets you own or are licensed to use before publishing commercial work.

---

📄 License

This project's source code is available under the MIT License.

Artwork, logos, and character images are not included under the project license and remain the property of their respective copyright holders.

---

👨‍💻 Author

Krishna

- GitHub: https://github.com/YOUR_USERNAME
- LinkedIn: https://linkedin.com/in/YOUR_LINKEDIN

---

If you found this project interesting, consider giving it a ⭐ on GitHub.