### Hi, I'm Gnanu 👋

I build AI agents that reason, remember, and collaborate. My background spans robotics, multimodal AI, and LLM-powered systems, and I'm excited by AI that solves real problems through thoughtful engineering and intuitive interaction.

#### 🔍 Focus Areas
- LLM-Powered Applications & Agentic AI
- Multimodal AI (Vision, Speech, Language)
- Human-Robot Interaction
- Empathetic, Human-Centered AI Systems

---

#### 🚀 Featured Projects

**[Pantree](https://github.com/gnanukoth/Pantree) — AI Pantry Assistant with Adaptive, Transparent Memory**
*Built for the Persistent Context Sprint Hackathon (MongoDB .Local Build Fest)*
- Built an agent that takes real action on live state — adding expiring/used-up items to a grocery list and logging discarded food — driven by an adaptive ranking score (expiry, preference match, waste history, usage) recomputed over live MongoDB Atlas data, not static rules
- Implemented standing and time-bound preference memory (e.g., a temporary "no sugar" constraint) injected into every conversation turn as a hard filter, keeping agent responses consistent without repeated prompting
- Built an explainable-AI layer surfacing plain-language reasoning behind every suggestion, using Claude for structured fact extraction and MongoDB Atlas Automated Embeddings for preference matching

**JournY — Empathetic AI Journaling Companion** *(in progress)*
- Building an agent-driven conversational system with LLM-based reasoning and multi-turn planning, applied to guided journaling and personal support
- Implementing memory and context tracking to maintain coherent, personalized state across multiple sessions
- Orchestrating a real-time multimodal voice pipeline (speech-to-text → LLM → text-to-speech) for natural spoken interaction


#### 🤝 Collaborative Projects

**[Unawkward](https://github.com/SubramanianKrish/unawkward) — AI Conversation Companion**
Collaborative project for real-time conversation support using Whisper, GPT-4, and ElevenLabs TTS.

*My Contributions:*
- **Backend pipeline** (Node.js + TypeScript + Express) — Wired the API surface (`/api/transcribe`, `/api/analyze`, `/api/tts`, `/api/omi`): Whisper transcription, a second-stage GPT "Unawkward" awkwardness/social analysis using pause/filler scores and speaker turns, ElevenLabs TTS, optional OMI auto-processing via `omiWatcher`, and static serving of the web app
- **Product behavior** — Implemented the two-stage flow described in the README: audio in → transcribe → multi-signal awkwardness reasoning → short rescue suggestions, with hooks for speaker labeling (including which side is the user/OMI wearer)
- **Web client** — Shipped the vanilla JS/HTML/CSS frontend under `public/` (recording UX, status/visual feedback, and integration with the backend APIs)
