# ✨ Kandinsky-ImageSR-2.0 (×1 Enhance & ×2 / ×4 AI Image Upscaler) in Google Colab

This repository provides a ready-to-use Google Colab notebook for running **Kandinsky-ImageSR-2.0** (`kandinskylab/Kandinsky-ImageSR-2.0`). Enhance sharpness and fine detail at original resolution (`×1`) or upscale photos `×2` and `×4` using 1024-px tiled blending—complete with adjustable creativity controls (`0–8`), automatic CPU offloading for 15 GB T4 GPUs, side-by-side 100% zoom comparisons against a Bicubic baseline, and instant PNG download.

**🎥 Watch the Tutorial:** [How to Use](https://www.youtube.com/watch?v=sQ3Z7cbABVc)

**🚀 Run in Colab:** [Open Google Colab Notebook](https://colab.research.google.com/drive/1WDzjUOqY8JZAbStQFiYfCLRDMoD3mVzr?usp=sharing)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/salman02-12/Kandinsky-ImageSR-2.0-in-Google-Colab/blob/main/Kandinsky_ImageSR_2_0_CoinNoin.ipynb)
[![Get Pro](https://img.shields.io/badge/Get%20Pro-PayPal-blue?logo=paypal)](https://www.paypal.com/ncp/payment/LM5S35Z397Y6G)

---
<img src="./thumbnail.png" width="100%" />

## ✨ Features Supported in this Notebook

This notebook packages the complete Kandinsky-ImageSR-2.0 workflow into 3 simple cells:

1. **⚙️ Install Dependencies**: Installs the official `kandinsky-image-sr` runtime wheel (`v1.1.1` with baked visual modulation support) along with `accelerate`, `pillow`, and `matplotlib`.
2. **🧠 Smart Model Loader & T4 VRAM Protection**:
   * Automatically downloads and loads `kandinskylab/Kandinsky-ImageSR-2.0` (~8.1 GB).
   * Supports `bfloat16` and `float16` precision modes.
   * **Automatic CPU Offload (`auto`):** Detects GPUs with ≤16.5 GB VRAM (such as the free Google Colab T4) and enables `enable_model_cpu_offload()` automatically to prevent Out of Memory (OOM) errors during `×2` and `×4` upscaling.
3. **🖼️ Enhance (×1) & Upscale (×2 / ×4) Image**:
   * **Three Scale Modes (`UPSCALE_FACTOR`):** Choose `1` to sharpen and enhance details at the original size, or `2` / `4` to upscale with 1024-px tiled blending.
   * **Creativity Slider (`0–8`):** Use lower values (`0–3`) to preserve faces and small text faithfully, keep `4` for balanced results, or push higher (`5–8`) to synthesize richer surface textures.
   * **Broad Image Support:** Upload `.png`, `.jpg`, `.jpeg`, or `.webp` files—RGBA and palette images are automatically converted to clean RGB so uploads never fail.
   * **Visual Quality Comparisons:** Displays both a full-frame Original vs. Upscaled preview and an optional center 100% crop (up to `512×512`) comparing Kandinsky-ImageSR-2.0 directly against a Bicubic baseline.
   * **Fast PNG Export & Auto-Download:** Saves outputs directly to `/content/kandinsky_imagesr_outputs` and automatically downloads the finished image to your device.

## 🛠️ How to Use

1. Click the **Open in Colab** badge above.
2. Go to **Runtime > Change runtime type** in the top menu and ensure **T4 GPU** is selected.
3. Run **Cell 1 (Install Dependencies)** to install the `kandinsky-image-sr` runtime and helper libraries.
4. Go to **Cell 2 (Download & Load Kandinsky-ImageSR-2.0)**:
   * Keep `CPU_OFFLOAD` set to `auto` on a free Colab T4 GPU to prevent memory errors.
   * Select `bfloat16` or `float16` under `PRECISION` and click **Play** (downloads ~8.1 GB on the first run).
5. Go to **Cell 3 (Enhance or Upscale Image)**:
   * Choose your `UPSCALE_FACTOR` (`1` for same-size enhancement, `2` for 2× upscale, or `4` for 4× upscale).
   * Set `CREATIVITY` (`0–3` for faithful text/faces, `4` default, `5–8` for richer textures).
   * Keep `SHOW_ZOOM_COMPARISON` and `AUTO_DOWNLOAD_OUTPUT` checked if you want the 100% detail crop preview and automatic file download.
   * Click **Play**, upload your image when prompted, and wait for your enhanced or upscaled PNG to display and download automatically!

## 🤝 Credits

* **Notebook Creator:** [@CoinNoin](https://www.youtube.com/@CoinNoin)
* **Base Model:** [kandinskylab / Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)
* **Runtime Wheel:** [kandinskylab / Kandinsky-ImageSR-2.0-GGUF](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF)
