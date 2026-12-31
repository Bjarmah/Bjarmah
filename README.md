<p align="center">
  <a href="https://benedict-armah.vercel.app">
    <img src="./assets/header.svg" alt="Benedict Jason Armah — Applied AI & Computer Vision" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://benedict-armah.vercel.app"><img src="https://img.shields.io/badge/Portfolio-benedict--armah.vercel.app-D9822B?style=flat-square&labelColor=121210" alt="Portfolio" /></a>
  <a href="https://benedict-armah.vercel.app/cv/Benedict_Armah_CV_v5.1.pdf"><img src="https://img.shields.io/badge/Curriculum%20Vitae-v5.1%20PDF-F0ECE3?style=flat-square&labelColor=121210" alt="CV v5.1 PDF" /></a>
  <a href="https://orcid.org/0009-0001-2602-4188"><img src="https://img.shields.io/badge/ORCID-0009--0001--2602--4188-938E85?style=flat-square&labelColor=121210" alt="ORCID" /></a>
  <a href="https://linkedin.com/in/Bjarmah"><img src="https://img.shields.io/badge/LinkedIn-Bjarmah-938E85?style=flat-square&labelColor=121210" alt="LinkedIn" /></a>
  <a href="mailto:bjarmah1@gmail.com"><img src="https://img.shields.io/badge/Email-bjarmah1%40gmail.com-938E85?style=flat-square&labelColor=121210" alt="Email" /></a>
</p>

---

### Focus

MPhil Computer Science researcher at the **University of Cape Coast (UCC)**, Ghana (BSc Computer Science & Engineering, UMaT). I work on **robust computer vision**, **low-budget repair of AI-generated image detectors**, and **practical applied AI systems** backed by locked evaluation protocols and automated testing.

- **Research (Submitted · Deep Learning Indaba 2027 / IJCAI Special Volume):** Co-author on *Weight-Space Programming and Fine-Tuning for Low-Budget Repair of AI-Generated Image Detectors* (frozen CLIP ViT-L/14-quickgelu on TrueFake faces after social-media recompression), followed by a separate SHA-256 locked 5,000-face confirmation study with cut-off reset and a 1,000-photo unshared guard.
- **Computer Vision Craft:** Bridging classical geometry and signal processing (homography warps, from-scratch 2D-DCT JPEG codecs, Sobel/Laplacian/Canny/2D-FFT) with modern deep vision (Vision Transformers, attention rollout, neural image steganography).
- **Shipped Engineering:** Production anti-proxy campus attendance infrastructure (`Flask`, `SQLite`, 110 automated `pytest` + `Playwright` checks), ultra-lightweight local-first AI desktop tools (`Ollama` / `Gemini` fallback, Win32 UI Automation), and interactive browser CV labs.

---

### Featured Research & Shipped Work

| Project | Domain | Summary & Verified Proof | Access |
| :--- | :--- | :--- | :--- |
| **[Interactive Portfolio & CV Labs](https://github.com/Bjarmah/portfolio)** | WebGL · Live CV | Drag-to-orbit 3D CLIP latent manifold, live 3×3 Sobel/Laplacian/YCbCr/4× pixel-kernel loupe, 8×8 2D-DCT codec, homography warp, and detector-repair confirmation lab. | [Live Site](https://benedict-armah.vercel.app) · [Repo](https://github.com/Bjarmah/portfolio) |
| **Low-Budget AI-Image Detector Repair** | ML Research | Submitted to DLI 2027 (old faces, fixed cut-off: Head A `25.2% → 22.1%`, Head B `20.9% → 17.8%` via FWSP reimpl.). Separate 5,000-face confirmation with reset + 1,000-photo guard: Head A `22.4% → 13.5%` *(unplanned pick; 5/40 draws worse)*, Head B `17.4% → 13.3%` *(11/40 worse)*. | [Interactive Lab](https://benedict-armah.vercel.app/#research) |
| **[QR Attendance](https://github.com/Bjarmah/QR_Attendance)** | Full-Stack Security | Deployed campus attendance platform with 20s rotating QR tokens, Haversine geofencing, multi-store device fingerprinting, privacy-first distance storage, and **110 automated checks** (50 `pytest` + 60 multi-phone GPS `Playwright`). | [Repo](https://github.com/Bjarmah/QR_Attendance) |
| **[JPEG 2D-DCT Codec & Visualizer](https://github.com/Bjarmah/JPeg_Compression)** | Signal Processing | Zero-dependency from-scratch JPEG pipeline in Vanilla JS: `RGB → YCbCr`, `4:2:0` chroma subsampling, `8×8` 2D-DCT, Annex K.1 quantization, zig-zag RLE, and Huffman bit-packing to `.jcv` binary + Node unit tests. | [Repo](https://github.com/Bjarmah/JPeg_Compression) · [Live Lab](https://benedict-armah.vercel.app/#vision-lab) |
| **[Hand-Tracked RPS](https://github.com/Bjarmah/HandTracking_cV2) & [Classical DSP Lab](https://github.com/Bjarmah/Image_Processing)** | Real-Time + Classical CV | Two-player webcam gesture recognition via 21-point MediaPipe hand landmarks with temporal flicker smoothing, plus a 6-module spatial/frequency DSP lab (Wiener restoration, from-scratch Canny NMS+hysteresis, 2D-FFT). | [HandTracking](https://github.com/Bjarmah/HandTracking_cV2) · [DSP Lab](https://github.com/Bjarmah/Image_Processing) |
| **[Perspective Document Scanner](https://github.com/Bjarmah/document-scanner-cv)** | Classical CV | Zero-GPU OpenCV/NumPy/Streamlit pipeline with multi-cue quad scoring (auto-Canny, log-Otsu, CIELAB chroma), 4-point homography, Sauvola binarization, focus-gated live HUD, and **0.9944 IoU** on the core 7-scene benchmark (28 `pytest` + `Playwright`). | [Repo](https://github.com/Bjarmah/document-scanner-cv) · [Live Lab](https://benedict-armah.vercel.app/#vision-lab) |
| **[Vision Transformer (ViT) Reproduction](https://github.com/Bjarmah/ViT_Group4_CSC811)** | Deep Vision (Group 4) | Co-authored UCC CSC811 Group 4 study of Dosovitskiy et al. (ICLR 2021): from-scratch PyTorch `vit_lib.py` (`8.82–334.59` GFLOPs, `0.0` diff vs. `torchvision`), attention rollout, and JAX `ViT-B/32` CIFAR-10 (`97.19%` in 200 steps). | [Repo](https://github.com/Bjarmah/ViT_Group4_CSC811) · [Dossier](https://benedict-armah.vercel.app/#works) |
| **[Deep Image Steganography](https://github.com/Bjarmah/Steganography)** | Deep Vision | Two pretrained PyTorch checkpoints (v2 direct encoder–decoder & v3 Prep/Hiding/Reveal) concealing full 24-bit RGB secret images inside cover photos, with 1× raw and amplified residual inspection strips. | [Repo](https://github.com/Bjarmah/Steganography) · [Dossier](https://benedict-armah.vercel.app/#works) |
| **[downloads-organizer](https://github.com/Bjarmah/downloads-organizer) & [quill-assist](https://github.com/Bjarmah/quill-assist)** | Applied AI Systems | Hybrid heuristic/Ollama/Gemini file router (≥0.70 confidence gate, SHA-256 dedup, labeled eval, undo; 15 `pytest`) & ~2 MB idle RAM Gemini + offline Ollama academic writing assistant (13 `pytest`), plus Win32 UIA / Chrome MV3 AI bridges. | [downloads-organizer](https://github.com/Bjarmah/downloads-organizer) · [quill-assist](https://github.com/Bjarmah/quill-assist) |

---

### Current Stack

| Layer | Technologies & Practices |
| :--- | :--- |
| **Vision & Deep Learning** | `PyTorch` · `Torchvision` · `CLIP ViT-L/14` · `JAX (ViT)` · `OpenCV` · `MediaPipe` · `NumPy` · `SciPy` · `Scikit-Learn` · `2D-DCT / 2D-FFT` · `Homography` |
| **Experimental Rigor** | Locked Evaluation Protocols · Bootstrap CIs & Holm Correction · Failure-Mode Audits · Reproducible Ablation Pipelines · `Pandas` · `LaTeX` |
| **Backend, AI & Systems** | `Python` · `Java` · `TypeScript` · `Flask` · `PostgreSQL` · `SQLite` · `Ollama` · `Gemini API` · `AutoHotkey v2` · `Win32 UI Automation` · `Chrome MV3` |
| **Web, Graphics & QA** | `React` · `Vite` · `Three.js / WebGL / GLSL` · `GSAP` · `Lenis` · `HTML5 Canvas` · `Pytest` · `Playwright` · `Streamlit` · `Vercel` |

---

<p align="center">
  <sub>Cape Coast, Ghana · <a href="https://benedict-armah.vercel.app">benedict-armah.vercel.app</a> · <a href="https://orcid.org/0009-0001-2602-4188">ORCID 0009-0001-2602-4188</a> · <a href="https://benedict-armah.vercel.app/cv/Benedict_Armah_CV_v5.1.pdf">Download CV (v5.1)</a></sub>
</p>
