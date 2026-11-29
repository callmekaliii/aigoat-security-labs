# AIGoat Study Notes & Setup Guide

This repository contains local setup instructions, study notes, and practical examples centered around **[AIGoat](https://github.com/AISecurityConsortium/AIGoat)** and the **OWASP Top 10 for Large Language Model (LLM) Applications**.

> **Attribution & Disclaimer:** Almost all of the core explanations, lab scenarios, and baseline examples in this repository come directly from the official [AIGoat project by AI Security Consortium](https://github.com/AISecurityConsortium/AIGoat). My contributions are limited to organizing personal study notes and adding custom attack/test cases under sections labeled **`OTHER EXAMPLES`**.

---

## About AIGoat

### What is AIGoat?

**AIGoat** is an open-source, intentionally vulnerable AI security playground designed for hands-on LLM red teaming and defensive testing. Inspired by classic vulnerable web applications like OWASP Juice Shop or WebGoat, it provides a safe, realistic environment to practice exploiting and defending real AI-powered workflows—without needing cloud accounts or paid API keys.

<img src='./Photos/Windows/3.home_page.PNG'>

### How It Works

AIGoat runs **100% locally** by combining a web-based frontend, a Python backend, and a local LLM inference engine powered by **Ollama**:

1. **Local LLM Execution:** Ollama serves open-weight models locally on your machine (`http://127.0.0.1:11434`), keeping all prompts, payloads, and responses private.
2. **Vulnerable AI Application:** The AIGoat backend and frontend (`http://localhost:3000`) simulate realistic AI features (such as chatbots, RAG pipelines, and tool-using agents) containing intentional security flaws.
3. **Interactive Labs & Defense Levels:** Learners execute real exploits against the application, complete auto-graded Capture-the-Flag (CTF) style challenges, and toggle between progressive defense levels (such as guardrails and policy controls) to observe how mitigations stop or fail against different payloads.

---

## Repository Contents

- **`aigoat_setup_guide.md`:** Step-by-step instructions for deploying AIGoat and its dependencies (`Python 3.11`, `Node.js`, and `Ollama`) on Linux and Windows (WSL).
- **`OWASP_Top_10_for_LLM/`:** Contains all OWASP Top 10 for LLM Applications content from the AIGoat labs along with extra examples (`OTHER EXAMPLES` sections featuring custom prompts, edge cases, and experimental payloads written during my own testing):
  - **LLM01:** Prompt Injection (direct, indirect, encoding, and jailbreak techniques)
  - **LLM02:** Sensitive Information Disclosure
  - **LLM03:** Supply Chain Vulnerabilities
  - **LLM04:** Data and Model Poisoning
  - **LLM05:** Improper Output Handling
  - **LLM06:** Excessive Agency
  - **LLM07:** System Prompt Leakage
  - **LLM08:** Vector and Embedding Weaknesses (RAG security)
  - **LLM09:** Misinformation
  - **LLM10:** Unbounded Consumption

---

## Setup Guide

> **Note:** On Linux, this guide uses `pyenv` and `fnm`. On Windows (WSL), it uses the `deadsnakes` PPA and NodeSource (`20.x`).
>
> **Hardware Requirements:** Be sure to review the hardware requirements in the [official AIGoat repository](https://github.com/AISecurityConsortium/AIGoat) before installing, as running short on system resources (RAM/VRAM/CPU) will limit your interactions and model performance.

1. Open [`aigoat_setup_guide.md`](./aigoat_setup_guide.md) for full installation details.

---

## Getting Started in AIGoat (Labs vs. Challenges)

Once you have installed and started AIGoat, you can choose between **Labs** and **Challenges**:

1. **Labs (Foundations):** Includes the same OWASP Top 10 for LLM content documented in this repository along with additional examples. In the Labs section, you will also find dedicated modules for **Model Context Protocol (MCP)** and **Agents** so you can practice securing and testing agentic workflows.

<img src='./Photos/Windows/4.home_labs.PNG'>

<img src='./Photos/Windows/5.labs_LLM_2026.PNG'>

2. **Challenges (Hands-On Practice):** Once you have learned the foundations in the Labs, head over to **Challenges** to test your skills and gain hands-on red-teaming experience.

<img src='./Photos/Windows/6.home_challenges.PNG'>
