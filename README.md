# 🚀 AI-Generated Content Creator for Social Media

A Generative AI application that creates platform-optimized social media content using LLaMA 3 Large Language Model.


## 📌 Problem Statement
Creating engaging social media content daily is time-consuming. This tool automates content generation for 5 platforms in seconds using AI.


## 🧠 AI Model Used
- **Model:** LLaMA 3 (70B) — Transformer-based Large Language Model by Meta AI
- **API:** Groq (free tier)
- **Concepts:** Text Generation, Prompt Engineering, Role-based System Prompts


## ✨ Features
- ✅ Generate captions, hashtags, full content packs, and ad copy
- ✅ Supports Instagram, Twitter/X, LinkedIn, YouTube, Facebook
- ✅ 7 tone options (Casual, Professional, Humorous, Inspirational, etc.)
- ✅ Content Idea Generator — 5 ideas for any niche
- ✅ Content Improver — paste existing content and AI enhances it
- ✅ Copy-to-clipboard for all outputs


## 🛠️ Tech Stack
| Component | Technology |
| Language | Python 3 |
| LLM | LLaMA 3 via Groq API |
| GUI | Gradio |
| Environment | Google Colab |


## 🚀 How to Use

### Step 1 — Get Free API Key
1. Go to [console.groq.com](https://console.groq.com)
2. Sign up → API Keys → Create API Key
3. Copy the key

### Step 2 — Open in Google Colab
1. Download `AI_Social_Media_Content_Creator.ipynb`
2. Go to [colab.research.google.com](https://colab.research.google.com)
3. Click File → Upload Notebook → upload the file

### Step 3 — Add API Key
Find this line in the notebook and paste your key:
```python
GROQ_API_KEY = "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"
```

### Step 4 — Run the App
1. Click **Runtime → Run All**
2. Scroll to the last cell
3. Click the public Gradio link that appears
4. Start generating content! 🎉



## 🔄 System Architecture

User Input (Topic + Platform + Tone)
        ↓
Dynamic Prompt Engineering (Python)
        ↓
Groq API → LLaMA 3 Model (AI Inference)
        ↓
Generated Content
        ↓
Gradio GUI → Displayed to User




## 👥 Team Members


| Saptaparna Dey | Project Lead, GUI development & Backend | (GF202564101)
| Jibran Ramjan Bhagatwale | Testing & Documentation | (GF202569602)
| Prabhat Sharma | Presentation | (GF202567809)
| Rishabh Raj | Presentation |(GF202565820)
