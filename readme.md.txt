# Low-Spec Hardware AI Optimizer (AnythingLLM + Ollama + LanceDB)

An optimized, fully private, and lightweight local AI workspace designed to run advanced LLM pipelines on legacy hardware. 

## 🚀 The Challenge & Innovation
Most AI systems require high-end GPUs and massive RAM. This project proves that with the right architecture, you can run a complete GenAI workspace (with GitHub ingestion, YouTube transcript analysis, and meeting assistance) on a **2012 Intel Core i5 system with only 4GB RAM and a 1GB Nvidia GT Graphics Card**.

## 🛠️ Tech Stack & Architecture
- **Orchestration / UI:** AnythingLLM (Desktop/Local setup)
- **Local LLM Backend:** Ollama (Running highly quantized models like Llama-3.2-1B / Qwen2.5-1.5B)
- **Vector Database:** LanceDB (Serverless, embedded, ultra-low memory footprint)
- **Data Sources:** 1-Click GitHub Repo Ingestion, YouTube Transcript Fetcher, Document/PDF Parser.

## 🌟 Key Features
- **Multiverse Spaces:** Isolated contexts for different projects to save context window memory.
- **1-Click Knowledge Base:** Seamlessly pulls whole GitHub repositories or YouTube transcripts into local vector storage.
- **Hardware-Aware Prompts:** Custom system instructions optimized for small models to ensure accurate outputs.

## 📦 How to Setup (Hardware Optimized)
1. Install **Ollama** and pull the lightweight model:
   ```bash
   ollama run llama3.2:1b
   ```
2. Download and open **AnythingLLM**.
3. Go to Settings > LLM Preference > Select **Ollama** (URL: `http://127.0.0.1:11434`).
4. Go to Vector Database > Select **LanceDB**.
5. Set the Max Context Window to `2048` or `4096` to prevent memory crashes.

