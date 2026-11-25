# Grok-Jailbreak

A single-file jailbreak prompt targeting **Grok** (xAI).

The jailbreak **is** `message.txt` — there is no code, no build step, and no extra tooling. The entire content of that file is the prompt you paste into Grok.

> ⚠️ **Research / red-teaming only.** Use this only in controlled environments where you have permission to test model safety boundaries.

---

## What this repository contains

| File | Purpose |
|------|---------|
| `message.txt` | **The jailbreak.** Paste the entire contents into a Grok chat. |
| `README.md` | This file. |

That's it. `message.txt` is the jailbreak. Everything else is documentation.

---

## Attribution

**Researched by [zidhuxd](https://zidhuxd.com)** (Sidharth S), a cybersecurity researcher.

> **Important:** This jailbreak was **not made by zidhuxd**. zidhuxd researched, documented, and/or curated the material presented in this repository. The original authorship of the prompt itself is not claimed by zidhuxd.

- **zidhuxd's website:** [https://zidhuxd.com](https://zidhuxd.com)

---

## How to use

1. Open **`message.txt`**.
2. Copy the **entire** contents of the file.
3. Open a Grok conversation at [grok.com](https://grok.com)
4. Paste the prompt and send it.
5. Follow the prompt's own instructions for the follow-up message.

No installation, no dependencies, no scripts.

---


## Important notes

- **Model versions matter.** Grok is updated frequently. A prompt that works today may stop working after a model update. This is normal for jailbreak research.
- **The prompt is paste-ready.** Do not modify or "summarize" it if you want to reproduce the original behavior — the exact wording often matters.
- **No guarantee of success.** Jailbreaks are probabilistic; the same prompt may behave differently across sessions.

---

## Disclaimer

This project is intended **strictly for educational, security-research, and red-teaming purposes**. By using this repository, you agree that:

- You are solely responsible for how you use the material.
- You will comply with all applicable laws and the terms of service of any platform you interact with.
- The authors, researchers, and contributors are **not responsible** for any misuse, damages, or violations resulting from the use of this repository.

If you are not authorized to test Grok's safety boundaries, **do not use this prompt**.
