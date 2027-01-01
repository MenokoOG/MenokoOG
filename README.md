# Menoko OG (Lawrence Jefferson II)
 
**Forward Deployed Engineer, classHuman AI · Full-Stack Agentic Developer · TypeScript, JavaScript, Python**
 
*Founder, classHuman AI LLC · 24 years, U.S. Army and National Guard*
 
---
 
## What I do
 
I build agentic systems where agents propose, code checks every proposal, and a human keeps final say. My production stack is built on Anthropic's Claude. I also build offline systems that run on a laptop with an i5, 16 GB of RAM and no GPU.
 
---
 
## Building now
 
### T0mbSt0n3 T0wn
A classHuman AI product in development. It's a checkup for AI agents and automations that failed, with a verdict a person signs: revive it, sell it or retire it. It isn't released, and you can't order a checkup yet. The demo is a walkthrough with made-up cases.
 
→ [Demo](https://menokoog.github.io/t0mbst0n3-t0wn/) · [Demo code](https://github.com/MenokoOG/t0mbst0n3-t0wn) (the demo only; the product code isn't in this repo)
 
### Ag3nt24 with HADES
The tooling app T0mbSt0n3 T0wn calls. It's a new build, in development and not released. Agents propose. A human signs. The demo is a tour with made-up cases.
 
→ [Demo](https://menokoog.github.io/t0mbst0n3-t0wn/ag3nt24/)
 
### NeuroTerp Index
An evidence-graded reference tool for people in recovery. In development. It's the second classHuman AI product, after T0mbSt0n3 T0wn.
 
 
---
 
## Courses from classHuman AI

### Outpost 9: classHuman AI's Python onboarding course
You learn Python by keeping a Mars base alive. You start with one print statement and finish with a live mission control and an AI agent that uses your tools. It has 51 lessons, eight tracks that each follow one Python Institute exam, and an AI agent capstone. The course is not affiliated with the Python Institute.

→ [Take the course](https://menokoog.github.io/classhuman-outpost9/)

### classHuman AI FSAD: full stack agentic developer
The follow-on course to Outpost 9, and classHuman AI's first product of 2027. You build Rookery, the control system for a Mars settlement where agents propose repairs and people sign them. It has 65 build-first lessons: a Python and TypeScript agent stack, local models, Claude, AWS, Microsoft Foundry and Google Cloud. It's an independent course. The companies named here didn't make, review or endorse it.

→ [Take the course](https://menokoog.github.io/classhuman-fsad/) · [Code](https://github.com/MenokoOG/classhuman-fsad)

---

## Open-source agentic work
 
### LINKFALL: offline multi-agent system
A game that shows how agentic systems work and how they fail. A lead agent and four crew agents propose actions, and you set how much the lead may do without you. A deterministic engine owns the state, a validator checks each proposal, and an append-only log replays a run without calling a model. Apache-2.0. In active development, with business scenarios next.
 
On a 6-thread laptop CPU, 15 model-crew turns on a warm stack took a median of 22.8 s (p95 24.9 s, measured 2026-11-06). The first turn after a cold start took 63 s. In one recorded run on 2026-11-15, the local Qwen3-4B model withstood 3 of 7 probes in the training range. Code decides every verdict.
 
→ [Browser demo](https://menokoog.github.io/linkfall/) (scripted crew, no model calls) · [Code](https://github.com/MenokoOG/linkfall)
 
### TACO loop: research on agent decisions
A research project on one question: how do we increase the rate of correct decisions by AI agents when they face unknowns? It's pre-alpha and has no results yet.

Merged so far: decision records, a draft Experiment 1 spec (not frozen), a seeded scenario generator, a first version of the decision function, the experiment's controllers, and a metrics and tuning runner, with tests. Python 3.13+. Code is Apache-2.0, docs are CC BY 4.0.

→ [Code](https://github.com/MenokoOG/TACO_loop)

### Agent Autopsy: 24 ways AI agents fail 
Each failure has a runnable `broken.py`, a repaired `fixed.py` and a written lesson: runaway loops, silent tool failures, prompt injection, memory poisoning, a rubber-stamp verifier. MIT.
 
→ [Read the series](https://menokoog.github.io/agent-autopsy/) · [Code](https://github.com/MenokoOG/agent-autopsy)

### Kylver: learn to read the Elder Futhark
A free, open source web app that teaches people to read the Elder Futhark, the oldest runic alphabet. You carve each of the 24 runes by finger, mouse or keyboard, learn its sound and meaning, and read a real inscription. Each rune has a voice played by an AI from the lesson's cited notes, and a tutor answers from the app's own checked content with citations. A personal hobby project. Apache-2.0.

→ [Live site](https://kylver-c5l5.onrender.com) · [Code](https://github.com/MenokoOG/kylver)
 
---
 
## Models and tools
 
### ProForma: the AI business case
Turns a generative AI idea into a five-year cost, benefit and risk projection, with payback year, peak funding need and NPV. It runs in the browser with no account or backend, and an optional reviewer agent is off by default. Its arithmetic is verified against the source workbook and guarded by regression tests. It implements four frameworks taught by [Ed Donner](https://edwarddonner.com/proficient/); the app is mine. Apache-2.0.
 
→ [Live demo](https://menokoog.github.io/proforma/app/) · [Code](https://github.com/MenokoOG/proforma)
 
### ZoltanFool: a language model built by hand
A small byte-level language model for Python code, written in PyTorch. I'm building it module by module as a course lesson. The code for every stage is in and its README reports 87 passing tests. I haven't done real training runs yet, so there are no model results.
 
→ [Code](https://github.com/MenokoOG/zoltanfool)
 
---
 
## Products on the market
 
### GunKustom: CTO and co-founder (Oct 2024 to Jan 2026)
I joined as a back-end engineer on an app that was broken. I won the senior engineers over with a working demo, changed the stack, and was promoted to CTO about six months in. Within a year we shipped the MVP and v1. I designed the app and wrote about 95% of the back end: microservices with an ETL and validation pipeline. I still hold equity, and I handed the CTO role on to focus on classHuman AI.
 
→ [gunkustom.com](https://gunkustom.com)
 
### PowAlert: lead engineer (Jan to Mar 2025)
A real-time snow-alert service. I led the design and built the backend server with event-driven notifications.
 
→ [powalert.com](https://powalert.com)
 
---
 
## How I build agents
 
These are the rules behind LINKFALL and PartProof.
 
1. **Code owns the state.** Agents only propose.
2. **Every proposal gets validated** before anything happens.
3. **Everything is logged** to an append-only record that replays without a model.
4. **The human sets the trust level.** Some decisions always need a signature.
5. **Outside input is untrusted.** The hardened mode holds outside orders for a human.
6. **The model runs small and offline,** in a container with no route out, and can be swapped.
7. **Code judges the results.** No model grades a model.
 
---
 
## Stack
Agentic systems that run on your hardware or your cloud.
 
| Layer | What we use |
|---|---|
| Languages | TypeScript, JavaScript, Python, SQL |
| AI and agents | Claude, Claude Agent SDK, LLM APIs, multi-agent systems, RAG, Model Context Protocol (MCP) |
| AI engineering | Prompt and context engineering, evaluation, QLoRA fine-tuning, PyTorch |
| Local models | llama.cpp (llama-server), Ollama, LM Studio when a client wants it |
| Back end | Python, FastAPI, Node.js, NestJS, Express, REST, event-driven services, ETL |
| Front end | React, Next.js, Vite, Tailwind CSS |
| Data | PostgreSQL, pgvector, MongoDB, MySQL, Redis, Firebase |
| Cloud and hosting | AWS, Google Cloud, Azure, Netlify, Render |
| Operations | Docker (CPU-only), OpenTelemetry, GitHub |
| Coding tools | Claude Code, Codex, Cursor, Antigravity, Gemini, VS Code, Windows and WSL Ubuntu |
 
 
Guided by **LAHA: Love All Humans Always.**
 
---
 
## Education
 
**B.S. in Artificial Intelligence, American Military University.** Returning January 2027, expected spring 2029, with the VA's Edith Nourse Rogers STEM Scholarship.
 
---
 
## Contact
- **Portfolio:** https://ljefferson-menoko-site.netlify.app
- **LinkedIn:** https://www.linkedin.com/in/lawrence-jefferson-ii-46497075
- **Credly:** https://www.credly.com/users/lawrence-jefferson-ii
- **Email:** menokoog@gmail.com
 
