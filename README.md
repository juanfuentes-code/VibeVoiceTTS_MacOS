Aquí está el README modificado para macOS con procesador serie M:

***

# VibeVoiceTTS-macOS Apple Silicon Version🎙️
<img width="1489" height="1217" alt="Screenshot 2025-09-02 213147" src="https://github.com/user-attachments/assets/c9aed0db-8266-444d-8f20-371a870e8d50" />

**Long-form Multi-Speaker Text-to-Speech with Streaming Support**

VibeVoiceTTS is an advanced **AI-powered dialogue & podcast generator** that can create long-form, natural-sounding multi-speaker audio[1]. It features:

* 🎛️ **Configurable podcast generation** (1–4 speakers)
* 🎭 **Custom voices** via audio uploads
* ⚡ **Streaming TTS** (hear audio as it's being generated)
* 📥 **Easy model management & downloads** (via Hugging Face Hub)
* 🎨 **Beautiful Gradio UI** with light/dark mode

***

## 🚀 Features

* **Multiple speakers** — assign different voices to participants in a conversation[1].
* **Custom voice cloning** — upload short audio samples (3–30s recommended)[1].
* **Live streaming** — hear speech generation in real-time[1].
* **Complete audio export** — download finished podcasts[1].
* **Model management** — download, load, unload, or switch between models[1].
* **Attention optimization** — uses SDPA (Scaled Dot-Product Attention) optimized for Apple Silicon[2][3].
* **Example scripts** — start quickly with preloaded conversations[1].

***

## 📦 Installation

### Prerequisites

* macOS 12.3 or later
* Python 3.10, 3.11, 3.12, or 3.13 (recommended)
* Xcode Command Line Tools: `xcode-select --install`

### Install VibeVoiceTTS

Clone the repo and install dependencies:

```bash
git clone https://github.com/SUP3RMASS1VE/VibeVoiceTTS.git
cd VibeVoiceTTS

# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install UV package manager
pip install uv

# Install PyTorch for Apple Silicon (with Metal Performance Shaders support)
uv pip install torch torchvision torchaudio

# Install the project
uv pip install -e .
```

**Note for macOS users:** Flash Attention 2 is not available for Apple Silicon. The project will automatically use PyTorch's native SDPA (Scaled Dot-Product Attention), which is optimized for Metal Performance Shaders (MPS) on Apple Silicon[2][4][3].

***

## 🔧 Usage

### Run the Gradio demo

```bash
python demo/gradio_demo.py
```

This will launch a local Gradio UI in your browser[1].

### Models

You can download and use pre-trained models directly from the gradio ui:

* **VibeVoice-1.5B** (~2.7B params) — compact, fast, good for most use cases[1].
* **VibeVoice-Large** (~9.3B params) — higher quality, slower (~45 min generation)[1].

Models are automatically saved under `./models/` unless you specify a custom path[1].

***

## 🎤 Custom Voices

You can upload your own audio clips (WAV, MP3, FLAC, OGG, M4A, AAC)[1].

* **Length**: 3–30 seconds recommended
* **Content**: Clear, natural speech
* **Quality**: Minimal background noise

Custom voices are saved in the `voices/` directory and appear in the speaker dropdown menu[1].

***

## 📚 Example Scripts

Example conversations are available in `text_examples/`.
They will automatically show up in the Gradio demo[1].

***

## ⚙️ Advanced Settings

* **CFG Scale** — controls adherence to the input text[1].
* **Attention Implementation** — automatically uses SDPA (Scaled Dot-Product Attention) optimized for Apple Silicon's Metal backend[2][3].
* **Custom Model Path** — load models from any directory[1].

### Apple Silicon GPU Acceleration

To verify PyTorch can use your Mac's GPU:

```python
import torch
print(f"MPS available: {torch.backends.mps.is_available()}")
print(f"MPS built: {torch.backends.mps.is_built()}")
```

The model will automatically use the Metal Performance Shaders (MPS) backend for GPU acceleration on Apple Silicon[4][5].

***

## 🛑 Risks & Limitations

* May produce **unexpected or biased outputs**[1].
* Potential for misuse in **deepfakes or disinformation**[1].
* Generation may take time depending on model size and Mac specifications[1].
* Flash Attention 2 is not available on macOS; the project uses SDPA instead[2].

Users are responsible for ensuring safe and ethical use of generated audio[1].

***

## 🙏 Acknowledgements

This project builds upon and extends the amazing work from [microsoft/VibeVoice](https://github.com/microsoft/VibeVoice)[1].  
Huge thanks to the original authors for open-sourcing their research and tools, which made this project possible[1].

***

## 📜 License

[MIT License](LICENSE)[1]

***

## 🍎 macOS-Specific Notes

* **No CUDA support**: Apple Silicon Macs use Metal for GPU acceleration, not CUDA[4][5].
* **Flash Attention**: Not available for macOS; PyTorch's SDPA is used automatically[2].
* **Performance**: Generation times may vary depending on your Mac model (M1/M2/M3/M4)[6].
* **Python versions**: Use Python 3.10-3.13 for best compatibility with PyTorch on Apple Silicon[4][7].

---

Sources
[1] User-AT - Overview https://github.com/user-at
[2] Any wizard could make Flash Attention to work with Apple ... https://www.reddit.com/r/LocalLLaMA/comments/1fmlbox/any_wizard_could_make_flash_attention_to_work/
[3] Up to 80X Speedup in Multi-Head Attention on Apple Silicon https://blog.hippoml.com/up-to-80x-speedup-in-multi-head-attention-on-apple-silicon-46b413e61f34
[4] How to run Pytorch on Macbook pro (M1) GPU? - Stack Overflow https://stackoverflow.com/questions/68820453/how-to-run-pytorch-on-macbook-pro-m1-gpu
[5] Accelerated PyTorch training on Mac - Metal - Apple Developer https://developer.apple.com/metal/pytorch/
[6] Install PyTorch on Apple Silicon Macs (M1, M2, M3, M4 ... - YouTube https://www.youtube.com/watch?v=KTd53vSHYoA
[7] Installing PyTorch on ARM Mac(M1/M2/M3) https://heymachinelearning.hashnode.dev/installing-pytorch-on-arm-macm1m2m3
[8] Get Started - PyTorch https://pytorch.org/get-started/locally/
[9] Installation on Apple Silicon Macs - PyTorch Lightning https://pytorch-lighting.readthedocs.io/en/latest/starter/installation_mac.html
[10] PyTorch Installation fails on MacBook ARM64 [closed] - Stack Overflow https://stackoverflow.com/questions/79635282/pytorch-installation-fails-on-macbook-arm64
[11] Pytorch Not Installing on Apple ARM M1 (Using Anaconda ... - GitHub https://github.com/pytorch/pytorch/issues/96959
