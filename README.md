# AutomateYT - YouTube Content Creation Automation Suite

A comprehensive toolkit for automating YouTube video production workflows, including intelligent video editing, 3D transitions, AI-powered thumbnail generation, and content research.

## 🎯 Features

### 1. **Smart Video Editing** (AI-Powered Silence Removal)
- **Neural Voice Activity Detection** using Silero VAD - more accurate than FFmpeg
- Automatic "cut cut" phrase detection to remove mistakes
- Professional audio enhancement (EQ, compression, -16 LUFS normalization)
- LUT-based color grading support
- Hardware-accelerated encoding
- **Parallel processing** for 5-10x faster performance

### 2. **3D Transition Effects**
- Create "swivel teaser" intros with 3D rotation effects
- Fast-forward content previews at customizable speeds
- Built with Remotion (React-based video rendering)
- Seamless video compositing

### 3. **AI Thumbnail Recreation**
- Face-swap thumbnails using Google Gemini
- Intelligent face pose matching
- Iterative editing with natural language prompts
- Batch generation with variations

### 4. **Cross-Niche Content Research**
- Scrape YouTube for high-performing outlier videos
- Identify transferable content patterns across niches
- Claude AI-powered pattern analysis
- TubeLab API integration for reliable data

---

## 📋 Requirements

### System Requirements
- **Ubuntu/Linux** (recommended) or macOS
- **Python 3.10+**
- **Node.js 18+** (for Remotion effects)
- **FFmpeg 4.4+** with hardware encoding support

### Python Dependencies
```txt
torch>=2.0.0
torchaudio>=2.0.0
anthropic
python-dotenv
gspread
google-auth-oauthlib
google-auth
yt-dlp
youtube-transcript-api
```

### Node.js Dependencies
```json
@remotion/cli
@remotion/renderer
remotion
react
react-dom
typescript
```

---

## 🚀 Installation (Ubuntu Server)

### 1. Install System Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install FFmpeg
sudo apt install ffmpeg -y

# Verify FFmpeg installation
ffmpeg -version

# Install Node.js 18+ (if not installed)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install nodejs -y

# Verify Node.js installation
node --version
npm --version

# Install Python 3.10+ (if not already installed)
sudo apt install python3 python3-pip python3-venv -y
```

### 2. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/automateyt.git
cd automateyt
```

### 3. Set Up Python Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Install Python dependencies
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu
pip install anthropic python-dotenv gspread google-auth-oauthlib google-auth yt-dlp youtube-transcript-api
```

### 4. Set Up Remotion (for 3D transitions)

```bash
cd execution/video_effects
npm install
cd ../..
```

### 5. Configure Environment Variables

Create a `.env` file in the project root:

```bash
# API Keys
ANTHROPIC_API_KEY=your_anthropic_api_key_here
TUBELAB_API_KEY=your_tubelab_api_key_here  # Optional, for content research

# Google API credentials (optional, for thumbnail/sheets features)
GOOGLE_CREDENTIALS_PATH=path/to/credentials.json
```

---

## 📖 Usage Examples

### Video Editing (Remove Silences)

```bash
# Basic: Remove silences from talking-head video
python3 execution/jump_cut_vad_parallel.py input.mp4 output.mp4

# With audio enhancement
python3 execution/jump_cut_vad_parallel.py input.mp4 output.mp4 --enhance-audio

# Detect "cut cut" restart phrases to remove mistakes
python3 execution/jump_cut_vad_parallel.py input.mp4 output.mp4 \
    --enhance-audio \
    --detect-restarts

# With color grading (requires .cube LUT file)
python3 execution/jump_cut_vad_parallel.py input.mp4 output.mp4 \
    --enhance-audio \
    --apply-lut .tmp/cinematic.cube
```

### Complete Video Workflow (Edit + Add Intro Teaser)

```bash
# Step 1: Remove silences and enhance audio
python3 execution/jump_cut_vad_parallel.py raw_video.mp4 .tmp/edited.mp4 --enhance-audio

# Step 2: Add 3D swivel teaser at 3 seconds
python3 execution/insert_3d_transition.py .tmp/edited.mp4 final_output.mp4

# Or as one-liner:
python3 execution/jump_cut_vad_parallel.py raw.mp4 .tmp/edited.mp4 --enhance-audio && \
python3 execution/insert_3d_transition.py .tmp/edited.mp4 final.mp4
```

### 3D Transition Effects

```bash
# Create 5-second swivel teaser transition
python3 execution/pan_3d_transition.py input.mp4 output.mp4 \
    --output-duration 5 \
    --bg-image background.png

# Custom 3D parameters
python3 execution/pan_3d_transition.py input.mp4 output.mp4 \
    --swivel-start 5 --swivel-end -5 \
    --speed 60
```

### Thumbnail Recreation

```bash
# From YouTube video
python3 execution/recreate_thumbnails.py --youtube "https://youtube.com/watch?v=VIDEO_ID"

# From local image
python3 execution/recreate_thumbnails.py --source "thumbnail.jpg"

# Edit existing thumbnail
python3 execution/recreate_thumbnails.py --edit "output.png" \
    --prompt "Change background to blue, make text bolder"
```

### Content Research (Cross-Niche Outliers)

```bash
# Using TubeLab API (recommended)
python3 execution/scrape_cross_niche_tubelab.py

# Custom search terms
python3 execution/scrape_cross_niche_tubelab.py --terms "business strategy" "productivity"

# Multiple queries
python3 execution/scrape_cross_niche_tubelab.py --queries 3 --terms "entrepreneur"
```

---

## 📂 Project Structure

```
automateyt/
├── directives/              # Documentation for each feature
│   ├── smart_video_edit.md
│   ├── jump_cut_vad.md
│   ├── pan_3d_transition.md
│   ├── recreate_thumbnails.md
│   └── cross_niche_outliers.md
├── execution/               # Main scripts
│   ├── jump_cut_vad_parallel.py      # Fast silence removal (recommended)
│   ├── jump_cut_vad.py               # Single-threaded version
│   ├── insert_3d_transition.py       # Add swivel teaser intros
│   ├── pan_3d_transition.py          # 3D transition renderer
│   ├── recreate_thumbnails.py        # AI thumbnail generation
│   ├── analyze_face_directions.py    # Face pose analysis
│   ├── scrape_cross_niche_tubelab.py # Content research (TubeLab)
│   ├── scrape_cross_niche_outliers.py # Content research (yt-dlp)
│   └── video_effects/                # Remotion 3D effects
│       ├── package.json
│       └── src/
└── .tmp/                    # Temporary files directory (create manually)
```

---

## 🎬 Quick Test

Test the video editor with a sample video:

```bash
# Create temp directory
mkdir -p .tmp

# Download a sample video (or use your own)
# Replace with your video file path
python3 execution/jump_cut_vad_parallel.py your_video.mp4 .tmp/output.mp4 --enhance-audio

# Check the output
ls -lh .tmp/output.mp4
```

---

## ⚙️ Configuration

### Audio Enhancement Settings
Default settings in `jump_cut_vad.py`:
- Highpass filter: 80Hz (removes rumble)
- Lowpass filter: 12kHz (removes harsh highs)
- Presence boost: +2dB at 3kHz
- Compression: 3:1 ratio, -20dB threshold
- Loudness: -16 LUFS (YouTube standard)

### VAD Parameters
- **Min silence duration**: 0.5s (gaps smaller than this are kept)
- **Padding**: 100ms (audio padding around speech)
- **Min speech duration**: 0.25s (segments shorter than this are removed)

Adjust via CLI arguments: `--min-silence`, `--padding`, `--min-speech`

---

## 🔧 Troubleshooting

### FFmpeg not found
```bash
sudo apt install ffmpeg
```

### PyTorch installation issues
```bash
# For CPU-only (Ubuntu server without GPU)
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cpu

# For GPU (if you have CUDA)
pip install torch torchaudio --index-url https://download.pytorch.org/whl/cu118
```

### Remotion installation fails
```bash
cd execution/video_effects
rm -rf node_modules package-lock.json
npm install
```

### Permission denied errors
```bash
chmod +x execution/*.py
```

---

## 📝 Notes

- **Hardware encoding**: Scripts auto-detect hardware encoders (VideoToolbox on macOS, NVENC on Linux with NVIDIA GPU). Falls back to software encoding if unavailable.
- **Parallel processing**: Always use `jump_cut_vad_parallel.py` for 5-10x speed improvement.
- **Temp files**: Create `.tmp/` directory for intermediate files - it's gitignored.
- **API costs**: TubeLab costs 5 credits per query. Anthropic Claude API charges per token.

---

## 🤝 Contributing

Feel free to submit issues and enhancement requests!

---

## 📄 License

MIT License - See LICENSE file for details

---

## 🔗 Resources

- [Silero VAD](https://github.com/snakers4/silero-vad) - Voice Activity Detection
- [Remotion](https://www.remotion.dev/) - React-based video rendering
- [FFmpeg](https://ffmpeg.org/) - Video processing
- [TubeLab](https://tubelab.com/) - YouTube analytics API

---

**Created for automating YouTube content production workflows.**
