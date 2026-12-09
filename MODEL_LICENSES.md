# AI model licences

Each model's licence was checked individually (a free runtime does not make every model free to use).
All models run locally; after the one-time download no internet connection is used.

| Model | Purpose | Size | Licence | Source | Verified |
|---|---|---|---|---|---|
| qwen3:4b-instruct (Q4_K_M GGUF, via Ollama) | Story director (JSON plans only) | 2.5 GB | Apache-2.0 (licence text read from the model itself with `ollama show`) | ollama.com/library/qwen3 | 2026-11-09 |
| Kokoro-82M v1.0, ONNX export with durations (`kokoro-v1.0.onnx`, release model-files-v1.1) | English voices + phoneme timings | 325 MB + 28 MB voices | Apache-2.0 (model, hexgrad/Kokoro-82M); MIT (kokoro-onnx export) | github.com/thewh1teagle/kokoro-onnx | SHA-256 pinned in setup/fetch-assets.mjs |
| ur_PK-fasih-medium (Piper / VITS) | Urdu male voice | 62 MB | MIT (model card) | huggingface.co/IhorShevchuk/piper-voice-ur-fasih | 2026-11-09 |
| ur_PK-aegis_female-medium (Piper / VITS) | Urdu female voice | 61 MB | MIT (model card + LICENSE file) | huggingface.co/mahwizzzz/piper-voice-ur-aegis-female | 2026-11-09 |
| MMS-TTS Urdu (`urd-script_arabic`, VITS, ONNX export by willwade) | Urdu male voice (3rd) | 109 MB | **CC-BY-NC-4.0** (Meta MMS): personal / non-commercial use only | huggingface.co/willwade/mms-tts-multilingual-models-onnx | 2026-11-13 |
| urdu-matcha-tts (Matcha-TTS, ONNX) | Urdu male voice (2nd) | 72 MB | Apache-2.0 (model card); trained on the UrduSpeech dataset (licence not stated on the card) | huggingface.co/AhsanTalal/urdu-matcha-tts | 2026-11-13 |
| Vocos 22 kHz universal (ONNX, sherpa-onnx release) | vocoder for Matcha | 52 MB | from BSC-LT/vocos-mel-22khz; the card states no licence (unverified); Vocos code is MIT | github.com/k2-fsa/sherpa-onnx releases "vocoder-models" | 2026-11-13 |
| Kokoro-82M Hindi voices `hf_alpha`, `hf_beta`, `hm_omega`, `hm_psi` (inside `voices-v1.0.bin`) | Hindi voices + phoneme timings | included above | Apache-2.0 | hexgrad/Kokoro-82M | 2026-11-21 |
| faster-whisper `small` (CTranslate2 int8 conversion of OpenAI Whisper small, Systran) | AI Video Clipper speech recognition | 464 MB, downloaded on first clipper analysis into the Hugging Face cache | MIT (Whisper weights, OpenAI; conversion, Systran) | huggingface.co/Systran/faster-whisper-small | 2026-11-21 |
| YuNet face detector `face_detection_yunet_2023mar.onnx` (OpenCV Zoo) | AI Video Clipper face tracking / split screen | 0.2 MB (`models/vision/`) | MIT (Shiqi Yu) | github.com/opencv/opencv_zoo, models/face_detection_yunet | 2026-11-21 |
| en_US-hfc_male / hfc_female-medium (Piper) | English, comparison only | 61 MB each | dataset Hi-Fi-CAPTAIN, CC BY-NC-SA 4.0: personal use only | huggingface.co/rhasspy/piper-voices | 2026-11-13 |

Notes
- This is a private, personal-use installation. The non-commercial (NC) models above are allowed for that use;
  they must be removed or replaced before any commercial use.
- The two Urdu voices are community models, not part of the official Piper voice catalogue. Their model cards state MIT;
  the cards do not name the training dataset, so the dataset's own terms could not be verified.
- Models deliberately **not** used: `qwen2.5:3b` (non-commercial licence), voice clones of real people (e.g. Urdu
  fine-tunes of a named broadcaster), any 7B+ LLM (too large for 4 GB VRAM / 16 GB RAM alongside rendering).
- Speech recognition: faster-whisper `small` is now part of the app (AI Video Clipper), and is also used for the voice
  intelligibility tests. It runs locally on the CPU.

## Urdu voice test (2026-11-09)
Synthesised sentences were transcribed back with local Whisper-small to check intelligibility (I cannot listen to audio):

| Voice | Input | Whisper-small heard |
|---|---|---|
| fasih (male) | ابو نے یہ گھر اپنے ہاتھوں سے بنایا تھا۔ تم اسے ایسے نہیں بیچ سکتے۔ | اب انہیں یہ گھر اپنے ہاتھوں سے بنایا تھا تم اسے اسے نہیں بھی سکتے |
| aegis (female) | کیا آپ ٹھیک ہیں؟ میں آپ کا انتظار کر رہی تھی۔ | کیا آپ خیق ہیں؟ میں آپ کا انقزاد کر رہی تھی |

Result: intelligible, most words recovered, some consonants (ٹھ, ظ, بیچ) are unclear. Whisper-small is itself weak at
Urdu, so this understates the voices somewhat. Urdu quality is usable but clearly below the English voices; a human
listening test is still needed. English (Kokoro) round-tripped word-for-word.

## Voice comparison (2026-11-13)
Workflow: `python -I python/voice_eval.py` synthesises the same sentences with every voice, writes the WAVs to
`samples/voice-comparison/`, and measures speed and intelligibility (CER of a local Whisper-small transcription).
CER is an intelligibility proxy only. It says nothing about naturalness, which still needs human listening.

| Voice | Language | Mean CER | Pitch | Exact timing | Choice |
|---|---|---|---|---|---|
| Kokoro af_heart / am_michael / bm_george / bf_emma | English | 0.00 (all four) | - | yes (model durations) | **default English** |
| Piper hfc_male / hfc_female | English | 0.00 / 0.08 | - | yes | comparison only |
| Piper ur_PK-aegis_female | Urdu | 0.05 | 242 Hz (female) | yes (internal `ceil` tensor) | **default Urdu female** |
| Matcha urdu | Urdu | 0.07 | 121 Hz (male) | yes (internal `/Ceil` tensor) | **2nd Urdu male** |
| Piper ur_PK-fasih | Urdu | 0.12 | 122 Hz (male) | yes | **1st Urdu male** (best on mixed Urdu-English) |
| MMS urd | Urdu | 0.12 | 148 Hz (male) | yes (`durations` output) | 3rd Urdu male |

Mixed Urdu-English (English words in Latin script): Piper read English phonemes badly (CER 0.41-0.48). English
words are now converted to Urdu script before synthesis (espeak English IPA to Urdu letters: laptop → لیپٹاپ), which
gives CER 0.09 (fasih), 0.14 (Matcha), 0.16 (aegis), 0.21 (MMS).

## Story model and Urdu writing (2026-11-13)
Roman Urdu → Urdu script test (`python/urdu_script_eval.py`, 8 sentences with hand-written references): qwen3:4b-instruct
mean CER **0.18**, with meaning-changing mistakes (طبیعت → تبدیل). A stronger model is needed for good Urdu.
The setting "Urdu story model" (Settings) selects one; none has been downloaded yet (3-5 GB, awaiting approval).

## Indic Parler-TTS evaluation (2026-11-13): tested, not adopted (user kept the current voices after listening)
- Model: ai4bharat/indic-parler-tts (0.9B, Apache-2.0, gated: downloaded with the user's own Hugging Face login after
  accepting AI4Bharat's terms). Runs offline in a separate environment `python/.venv-parler` (PyTorch 2.14.1 CUDA 12.6,
  transformers 4.46.1, parler-tts 0.2.3, sentencepiece pinned to 0.2.0 for protobuf<5).
- On the Quadro P2000: works, fp16, peak GPU memory 2.2-2.7 GB, about 2.8 s of compute per 1 s of speech.
- Same sentences and same scoring as the other voices (`python/parler_eval.py`, `python/parler_score.py`):

| Voice | Urdu CER | Mixed CER | English CER | Pitch | Notes |
|---|---|---|---|---|---|
| Parler named speakers (Rohit, Divya) | 0.24-0.40 | 0.14-0.25 | 0.00-0.16 | 137-164 Hz | "Divya" came out male; garbled mid-sentence |
| Parler plain description, female | 0.18-0.22 | 0.14-0.16 | - | 211-235 Hz | |
| Parler plain description, male | 0.18-0.76 | 0.18-0.25 | - | 116-157 Hz | dropped most of one sentence |
| Current: aegis / Matcha / fasih / Kokoro | 0.05 / 0.07 / 0.12 / - | 0.09 (fasih) | 0.00 | | |

Result: Parler is less intelligible on Urdu (it skips and garbles words) and slower. It may still sound more natural,
which only listening can decide. Comparison files: `samples/voice-comparison/LISTEN/`. It is not used by the app, and its files were deleted after the decision (2026-11-13).

## Hindi voices (2026-11-21)
**VoiceStudio / OmniVoice (evaluated, not adopted).** The user asked for the GitHub repo "VoiceStudio"
(github.com/debpalash/VoiceStudio), which is installed on this PC.
- Licensing: the app is AGPL-3.0. Its speech engine is k2-fsa/OmniVoice, a 0.6B PyTorch model whose weights are
  CC-BY-NC.
- Hardware: it recommends about 6 GB of VRAM; this PC has 4 GB.
- Missing features: it has no preset voices (it clones a reference recording) and gives no phoneme timings, so lip-sync
  would need forced alignment.
- Decision: not adopted. Kokoro's Hindi voices are used instead. They are Apache-2.0 and already installed, and they
  give exact timings.

**Kokoro Hindi results** (Whisper-small round trip, `python -I python/voice_eval.py`, ONLY=hi; report in
`samples/voice-comparison/report_hi.json`):
- Pure Hindi: character error rate (CER) about 0.13-0.15 across the four voices.
- Hindi with English words: CER 0.11, scored against Devanagari spelling.
- Aspiration is weak (for example घर is heard as गर), although the aspiration marks reach the model.
