# Saber-Translator for macOS (Apple Silicon)

This is the macOS version of Saber-Translator, optimized for Apple Silicon (M1/M2/M3/M4) with Metal Performance Shaders (MPS) GPU acceleration.

## What's Changed for macOS

### GPU Acceleration
- ✅ **Apple Silicon MPS Support**: Replaced CUDA with Apple's Metal Performance Shaders for GPU acceleration
- ✅ **YOLOv5**: Now uses MPS for bubble detection
- ✅ **MangaOCR**: Now uses MPS for Japanese text recognition
- ✅ **LAMA**: Now uses MPS for text inpainting
- ✅ **PaddleOCR**: Optimized for CPU (PaddlePaddle GPU support is limited on macOS)

### Dependencies
- ✅ Removed Windows-specific packages:
  - `pywin32-ctypes`
  - `win32_setctime`
  - `pyreadline3`
- ✅ Updated PyTorch to use MPS backend (version 2.6.0+)
- ✅ All other dependencies remain compatible with macOS

### Code Changes
- Updated device detection in all AI model interfaces to support MPS
- Removed Windows-specific threading optimizations
- Added proper MPS memory management

## System Requirements

### Hardware
- **Apple Silicon Mac** (M1, M2, M3, or M4)
- **Memory**: 8GB RAM minimum, 16GB+ recommended
- **Storage**: ~10GB free space for models and dependencies

### Software
- **macOS**: 12.0 (Monterey) or later
- **Python**: 3.9 - 3.11 (3.10 recommended)
- **Homebrew**: For installing system dependencies

## Installation

### 1. Install System Dependencies

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python (if not already installed)
brew install python@3.10

# Install other dependencies
brew install poppler  # For PDF processing
```

### 2. Clone the Repository

```bash
git clone https://github.com/Chivier/Saber-Translator.git
cd Saber-Translator
```

### 3. Create Virtual Environment

```bash
# Create virtual environment
python3.10 -m venv venv

# Activate virtual environment
source venv/bin/activate
```

### 4. Install Python Dependencies

```bash
# Install macOS-specific requirements
pip install -r requirements-macos.txt

# Note: This may take 10-15 minutes depending on your internet connection
```

### 5. Download Required Models

Download the required AI models:

1. **YOLOv5 Weights** (for bubble detection)
   - Place in: `weights/best.pt`

2. **LAMA Model** (for text inpainting)
   - Download: https://huggingface.co/anyisalin/big-lama/resolve/main/big-lama.safetensors
   - Place in: `sd-webui-cleaner/models/big-lama.safetensors`

3. **MangaOCR** (auto-downloads on first use)
   - Will be cached in: `manga_ocr_model/`

4. **PaddleOCR Models** (auto-downloads on first use)
   - Will be cached in: `models/paddle_ocr/`

## Running the Application

```bash
# Activate virtual environment (if not already activated)
source venv/bin/activate

# Run the application
python app.py
```

The application will:
1. Start the Flask server on http://127.0.0.1:5000
2. Automatically open your default browser
3. Load AI models (first run may take 2-3 minutes)

## Performance Notes

### MPS GPU Acceleration
- MPS provides excellent performance on Apple Silicon
- First inference may be slower due to model compilation
- Subsequent inferences will be much faster

### Model Performance Comparison
| Model | Device | Typical Speed |
|-------|--------|---------------|
| YOLOv5 | MPS | ~50-100ms per image |
| MangaOCR | MPS | ~200-400ms per bubble |
| LAMA | MPS | ~1-2s per inpainting |
| PaddleOCR | CPU | ~300-500ms per bubble |

### Memory Usage
- Expect ~4-6GB RAM usage during operation
- MPS uses shared memory with system RAM
- Close other applications if experiencing slowdowns

## Troubleshooting

### MPS Not Available
If you see "未检测到GPU，将使用CPU运行" (No GPU detected, using CPU):

```bash
# Check PyTorch MPS availability
python -c "import torch; print('MPS available:', torch.backends.mps.is_available())"
```

If MPS is not available:
- Ensure you're on macOS 12.0+
- Ensure you have an Apple Silicon Mac (not Intel)
- Try updating PyTorch: `pip install --upgrade torch torchvision torchaudio`

### Installation Issues

**Problem**: pip install fails with "Building wheel for X failed"
```bash
# Solution: Install Xcode Command Line Tools
xcode-select --install
```

**Problem**: "ImportError: No module named X"
```bash
# Solution: Reinstall dependencies
pip install -r requirements-macos.txt --force-reinstall
```

**Problem**: Application crashes with "killed: 9"
```bash
# Solution: Not enough memory, close other applications
# Or reduce batch processing size in settings
```

### Performance Issues

**Application running slowly?**
1. Check Activity Monitor for other heavy processes
2. Ensure you're plugged into power (not on battery)
3. Check that MPS is being used (look for "使用GPU加速" in logs)
4. Reduce image resolution in settings if processing large files

**First translation is very slow?**
- This is normal! Models need to compile for MPS
- Subsequent translations will be much faster

## Development

### Running Tests
```bash
# Run interface tests
python -m src.interfaces.yolo_interface
python -m src.interfaces.manga_ocr_interface
python -m src.interfaces.lama_interface
```

### Checking GPU Usage
```bash
# Monitor GPU usage while app is running
sudo powermetrics --samplers gpu_power -i 1000
```

## Known Limitations

1. **PaddleOCR**: CPU-only (PaddlePaddle's MPS support is experimental)
2. **Memory**: MPS uses shared memory, may be slower with many concurrent operations
3. **Model Compatibility**: Some older models may not support MPS

## Compatibility with Windows Version

This macOS version is fully compatible with the Windows version:
- Same API endpoints
- Same file formats
- Same configuration files
- Sessions can be transferred between platforms

## Contributing

If you find issues specific to macOS or have improvements:
1. Check existing issues on GitHub
2. Create detailed bug report with:
   - macOS version
   - Chip type (M1/M2/M3/M4)
   - Python version
   - Full error logs

## License

Same as the original Saber-Translator project.

## Credits

- Original Saber-Translator by [Chivier](https://github.com/Chivier)
- macOS adaptation: Apple Silicon MPS integration
- PyTorch MPS backend by Apple and PyTorch community

## Additional Resources

- [Original README](README.md) - Full documentation in Chinese
- [PyTorch MPS Documentation](https://pytorch.org/docs/stable/notes/mps.html)
- [Apple Silicon ML Performance Guide](https://developer.apple.com/metal/pytorch/)

---

**Note**: This is a community-maintained macOS version. For the official Windows version, see the main branch.
