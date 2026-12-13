Hi, I'm Rama Charan

Engineer at Kuku, Bengaluru. I work on the AI voice pipeline there, adding APIs, fixing what breaks, and lately the voice regeneration API.

What I care about most right now is inference: getting models to run fast, cheap and reliably once they leave the notebook.

KV caches, batching, quantization, serving.

Most of what I've built so far has been about making models fit somewhere they weren't meant to fit, and I'm going deeper into that on purpose.

Making models fit

FlowOSS, dictation that never leaves your machine · Rust · Tauri · sherpa-onnx
A desktop dictation app that strips silence with Silero VAD, transcribes on-device with an INT8 Parakeet model and types the text into whatever window has focus. No server, no cloud. Modular Rust workspace, packaged for Windows and Ubuntu/GNOME.

SDXL on a 16 GB T4 · PyTorch · Diffusers · LoRA · bitsandbytes
Fine-tuned SDXL into a Naruto style at 1024×1024 on a card that shouldn't handle it. Precomputed VAE latents and CLIP embeddings, 8-bit AdamW, gradient checkpointing, mixed precision. The result is a 93 MB LoRA, 1.8% of the 2.57B model, trained in about 2.75 hours.

Local LLMs with llama.cpp on a 24 GB M4 Mac, which is how I got hooked on the serving side in the first place.

Making models behave

Evaluating a voice agent, not just demoing it · LiveKit · τ-bench Retail · Deepgram
I built a retail voice agent on the official τ-bench environment and left its tool layer alone, so any change in behaviour was mine to explain. Froze a baseline, found three failures that kept repeating, and tested one general prompt fix against the whole regression suite instead of patching tasks.

It went from 375 to 199 words on long tasks, still got a multi-item order right to the cent ($107.09), and stopped reading personal details aloud in all 8 scenarios.

It didn't get smarter. It got quieter and safer, and that was the point.

Before Kuku

Pratilipi · AI/ML Engineer Intern · Feb, Jun 2026
Redesigned Setu, an LLM pipeline adapting stories across 12 Indian languages, and built the seven-part benchmark we judged it with: 58% fewer defects at ~$0.27 a chapter. Shipped an author-abandonment classifier on AWS (90.5% on Hindi, held up on Kannada with zero Kannada training data, ~6,000 reviews a day). Cut translation time from 43 to 20 minutes, mostly by finding one bad async database session.

AI4Bharat, IIT Madras · Full Stack AI Intern · Oct 2025, Feb 2026
Moved 10 apps off a shared database onto tenant isolation on GCP, and shipped a multi-model text-to-speech workflow end to end.

Older things

- KhetAI (github.com/Epik-Whale463/Capital-One_KhetAI): farming assistant routing across six live tools, tested with 10 farmers near my college.

- SpeechT5 Telugu TTS (huggingface.co/Epikwhale/speecht5_finetuned_telugu_charan): 8,576 samples, 600+ downloads. Loss-only eval, and the model card says so.

Tools

Python · Rust · TypeScript · FastAPI · PyTorch · Hugging Face · Diffusers · LoRA · bitsandbytes · llama.cpp · sherpa-onnx · LiveKit · AWS · GCP · Docker · PostgreSQL

B.Tech AI & ML, VVIT, 2026 (8.5 CGPA) · AWS Certified AI Practitioner · NPCI Bharat AI Quest 2025 finalist · ISRO BAH 2025 top 140

Working on inference, voice or evals? I'd love to talk: rama.charan.official@gmail.com

for it to really say inference, you need one inference project in there.

a small vLLM benchmark with real tokens/sec and latency numbers is the first thing a voicy-type reader would look for

before you post, two lines need your call: is the voice regeneration bit ok to say publicly, and is flowoss done or still in progress?
