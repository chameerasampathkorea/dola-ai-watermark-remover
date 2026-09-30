# ✦ Dola AI Watermark Remover Online (Client-Side)

[![Live Demo](https://img.shields.io/badge/Live_Tool-DigVibes-c7fb69?style=for-the-badge)](https://digvibes.com/dola-ai-watermark-remover/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Zero Server Uploads](https://img.shields.io/badge/Privacy-100%25_On--Device-brightgreen?style=for-the-badge)](#privacy-architecture)

A high-performance, private, client-side web application designed to detect, preview, and cleanly remove visible **Dola AI watermarks** from both videos and still images directly inside the browser.

---

## 🌐 Live Application

You can use the production version here:  
👉 **[DigVibes Dola AI Watermark Remover](https://digvibes.com/dola-ai-watermark-remover/)**

---

## ⚡ Key Highlights

- **100% Local Processing:** Files are loaded into browser memory via HTML5 Canvas and Blob URLs. Nothing is uploaded to remote servers.
- **Video & Image Support:** Compatible with MP4, WebM, and browser-playable MOV clips (up to 3 minutes), plus PNG, JPG, and WebP images.
- **Synchronous Real-Time Re-encoding:** Video playback is frame-captured at 30 FPS using `captureStream()` with original audio channels routed through the **Web Audio API**.
- **Three Removal Modes:**
  1. **Soft Fill:** Boundary-interpolated weighted reconstruction for static/smooth surfaces.
  2. **Gaussian Blur Patch:** Obscures watermarks over complex textures.
  3. **Bottom Crop:** Dimension-level cropping to eliminate edge overlays without inpainting artifacts.
- **Zero Dependencies:** Pure vanilla JavaScript, modern CSS3, and standard Web APIs.

---

## 🛠️ Architecture & Under the Hood

### 1. Deterministic Boundary Pixel Interpolation
For the soft-fill method, pixels inside the user-selected bounding rectangle are calculated using inverse distance weighting of surrounding clean border pixels:

```javascript
// Boundary interpolation algorithm
const tx = (x + 1) / (rect.w + 1);
const ty = (y + 1) / (rect.h + 1);
const wx = 1 / Math.max(0.01, Math.min(tx, 1 - tx));
const wy = 1 / Math.max(0.01, Math.min(ty, 1 - ty));

// Color calculation based on perimeter gradients
dst[i + c] = ((src[li + c] * (1 - tx) + src[ri + c] * tx) * wx + 
              (src[ti + c] * (1 - ty) + src[bi + c] * ty) * wy) / (wx + wy);
