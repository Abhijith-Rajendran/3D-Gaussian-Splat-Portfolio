# Interactive 3D Gaussian Splatting from Video 🎥✨

This repository contains a full end-to-end pipeline for generating and rendering interactive 3D environments using **3D Gaussian Splatting**. The project takes a standard 2D video, calculates 3D spatial geometry, trains a neural radiance field-based splatting model, and renders the result in real-time inside a web browser.

## 🌟 Live Demo
**[Click here to explore the 3D environment directly in your browser!](https://github.com/Abhijith-Rajendran/3D-Gaussian-Splat-Portfolio.git)**

---

## 🏗️ Project Pipeline

This project was built in three distinct phases:

### 1. Data Processing & Spatial Tracking (COLMAP)
* **Input:** A standard 1080p video pan of a scene.
* **Processing:** Extracted individual frames and utilized **COLMAP** to perform feature extraction and sequential feature matching.
* **Output:** A dense sparse point cloud and precise 3D camera poses for every frame.

### 2. Model Training (Nerfstudio & PyTorch)
* Trained a `splatfacto` 3D Gaussian Splatting model using **Nerfstudio** in a headless cloud GPU environment (Google Colab).
* Configured custom memory limits (`MAX_JOBS=1`, single-threaded data loading) and bypassed distributed shared-memory limits to ensure stable C++ CUDA compilation and training.
* Compressed the final trained model weights into a lightweight `.ply` format suitable for web delivery.

### 3. WebGL Rendering (Three.js)
* Built a custom, lightweight HTML/JS frontend to render the `.ply` file in real-time.
* Utilized the `@mkkellogg/gaussian-splats-3d` WebGL engine (built on **Three.js**) to compute the heavy rasterization and alpha-blending required to display millions of Gaussians at 60 FPS in a standard web browser.

---

## 💻 How to Run Locally

If you want to run this project on your own machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
   cd YOUR_REPO_NAME
