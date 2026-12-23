### Hi, I'm Ermyas Misiker

Software engineering student at Addis Ababa University and self-taught programmer (coding since age 15, daily Arch Linux user).  
I build **Python** backends, **PostgreSQL** systems, offline speech/ML apps, and reverse-engineering tools.

---

### Selected Projects

- **[Polaris](https://usepolarisai.com)** — Persistent AI mentor & goal-realization platform (`Python`, `FastAPI`, `PostgreSQL 16`, `pgvector`, `TypeScript`, `React`). Builds an evidence-backed user model, syncs planned sessions to Google Calendar, monitors Telegram/RSS/web sources for opportunities, and runs a PostgreSQL job queue (`FOR UPDATE SKIP LOCKED`, `lease_token` fencing, 33 Alembic migrations, RLS, 250+ backend / 180+ frontend tests).
- **[LISAN](https://github.com/ermizamr/LISAN)** ([Live](https://lisan.ermizamr.tech) · [Telegram Bot](https://t.me/lisanaietbot)) — Offline-first voice-to-voice translation for 4 Horn of Africa languages + English (`Python`, `C++ FFI`, `ONNX Runtime`, `SQLite`, `Flutter`). Runs on-device VITS MMS-TTS + INT8 NLLB-200 at ~114 MB PSS via `mallopt(M_PURGE, 0)`, `<1 ms` SQLite translation memory, live Supabase telemetry, and 373K+ validated pairs.
- **[Weg](https://weg.ermizamr.tech)** — Bot-free live internal audio subtitles & structured notes for Amharic + English (`Android Kotlin`, `Chrome MV3`, `FastAPI`, `Hohe ASR`, `Gemini Flash`). Features a draggable Android floating subtitle HUD and a FIFO sequential 5s audio chunk queue with Google Meet DOM speaker attribution.
- **[ProspectPilot](https://github.com/ermizamr/ProspectPilot)** — Bounded Python ReAct research agent for developer-tool prospecting (`Python`, `httpx`, `Pydantic v2`, `GitHub REST API`, `mypy`, `73 pytest tests`, CI) pairing LLM evidence gathering with a deterministic scoring engine.
- **Ethiopia USB Worm Analysis & Removal Tool** — Reverse-engineered an active Windows USB worm (PE `LegalCopyright` signature, dual-process watchdog, `+16` ASCII `VolumeSerial` kill-switch) and built a zero-dependency native Win32 GUI + CLI removal and 4-layer immunization tool in pure `Go`.

---

### Core Stack

`Python` · `PostgreSQL` · `TypeScript` · `Linux (Arch)` · `Git` · `FastAPI` · `SQLAlchemy` · `Go` · `C++ (FFI)` · `Docker`

**Links:** [ermizamr.tech](https://ermizamr.tech) · [LinkedIn](https://linkedin.com/in/ermiyas-misiker) · [ermizamr197@gmail.com](mailto:ermizamr197@gmail.com)
