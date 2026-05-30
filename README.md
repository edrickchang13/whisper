# whisper_transcribe

Single-file [OpenAI Whisper](https://github.com/openai/whisper) speech-to-text. The whole pipeline — audio loading, the model, the tokenizer, decoding, and the weight loader — is packed into one runnable module, `whisper_transcribe.py`. Point it at an audio file and it downloads the requested Whisper weights on first use and prints the transcript.

## Requirements

- **Python 3.11–3.13** (PyTorch has no wheels for 3.14 yet)
- Python packages in [`requirements.txt`](requirements.txt): `torch`, `numpy`, `tiktoken`, `tqdm`
- **ffmpeg** on your `PATH` — used to decode/resample audio to 16 kHz mono
  - macOS: `brew install ffmpeg` · Debian/Ubuntu: `sudo apt install ffmpeg`

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Usage

```bash
python whisper_transcribe.py AUDIO.wav --model tiny.en
```

| flag | meaning |
| --- | --- |
| `--model` | model name: `tiny(.en)`, `base(.en)`, `small(.en)`, `medium(.en)`, `large-v3`, `turbo`, … (default `base`) |
| `--language` | language code, e.g. `en`; omit to auto-detect |
| `--task` | `transcribe` (default) or `translate` (→ English) |
| `--device` | torch device (default: cuda if available, else cpu) |
| `--fp16` | fp16 inference (auto-disabled on CPU) |
| `--verbose` | print per-segment progress while decoding |

Model weights are downloaded once and cached under `~/.cache/whisper`.

## Notes

Tested with torch 2.12.0, numpy 2.4.6, tiktoken 0.13.0, tqdm 4.67.3 on macOS (Apple Silicon, CPU).
