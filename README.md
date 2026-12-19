# 🎬 Video Caption Generator

Automatically transcribe and burn subtitles into videos using OpenAI Whisper — optimized for Indonesian language content. **100% free**, no API key needed.

## ✨ Features

- 🎙️ Auto-transcription using [stable-ts](https://github.com/jianfch/stable-ts) (enhanced Whisper)
- 🟡 Karaoke-style highlighting — active word turns yellow
- 📐 Dynamic subtitle sizing based on video resolution
- 🔥 Subtitles burned directly into output video via FFmpeg
- ⚡ Batch processing — drop multiple videos, get all outputs at once

## 📸 Demo

| Input | Output |
|-------|--------|
| Raw video (no subtitles) | Video with auto-generated burned-in captions |

## 🛠️ Setup

### 1. Prepare your Google Drive folder

Create the following folder structure under **MyDrive**:

```
MyDrive/
└── Whisper/
    ├── video/        ← put your input videos here
    ├── caption/      ← .ass subtitle files (auto-generated)
    └── output/       ← final videos with burned-in subtitles
```

> `caption/` and `output/` folders are created automatically when the notebook runs.

### 2. Add your videos

Place the videos you want to caption into `MyDrive/Whisper/video/`.

### 3. Open the notebook in Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

Upload `GenerateCaption.ipynb` to Google Colab.

### 4. Select a GPU runtime

`Runtime → Change runtime type → T4 GPU` → Save

### 5. Run the notebook

`Runtime → Run all` — the notebook will automatically:
- Install dependencies (`stable-ts`, `ffmpeg`)
- Mount Google Drive
- Process all videos in the `video/` folder
- Save the results to the `output/` folder

### 6. Get your results

The captioned videos are available in `MyDrive/Whisper/output/`.

> ⚠️ **When done, end your Colab session** via `Runtime → Disconnect and delete runtime` to avoid wasting free GPU quota.

## ⚙️ Configuration

At the top of the main cell, you can adjust:

```python
model = stable_whisper.load_model('medium')  # tiny / base / small / medium / large
language = 'id'                               # language code, e.g. 'en', 'id', 'ja'
```

| Model | Speed | Accuracy | VRAM |
|-------|-------|----------|------|
| `tiny` | Fastest | Low | ~1 GB |
| `base` | Fast | Medium | ~1 GB |
| `small` | Moderate | Good | ~2 GB |
| `medium` | Slow | Great | ~5 GB |
| `large` | Slowest | Best | ~10 GB |

> 💡 **100% Free** — runs on the Google Colab free tier (T4 GPU) with Google Drive storage. No payment required.

## 🧰 Tech Stack

- [OpenAI Whisper](https://github.com/openai/whisper) — speech-to-text model
- [stable-ts](https://github.com/jianfch/stable-ts) — word-level timestamp stabilization
- [FFmpeg](https://ffmpeg.org/) — video processing & subtitle burning
- Google Colab + Google Drive — cloud GPU runtime & storage

## 📄 License

MIT
