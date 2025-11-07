# N8n_Agentic_Ai
AI Agents in n8n are autonomous workflows powered by AI that can make decisions, interact with apps, and execute tasks without constant human input
# 🤖 Multi-Agentic Automation System using n8n

An **AI-powered multi-agent automation system** built with **n8n**, designed to handle end-to-end content creation and SEO workflows.
This project combines multiple agentic flows for **YouTube SEO**, **video creation and upload**, **LinkedIn post automation**, and **website SEO optimization**, reducing manual work and boosting digital productivity.

---

## 🚀 Overview

Managing SEO, social media content, and publishing across platforms is time-consuming.
This project leverages **n8n**’s no-code/low-code automation combined with **AI and APIs** to create **autonomous digital marketing agents** that:

* Optimize YouTube video metadata for SEO
* Generate and upload videos automatically
* Create LinkedIn posts and publish them directly
* Analyze and improve web content SEO

---

## 🧠 Features

✅ **YouTube SEO Optimizer** – Generates keyword-rich titles, descriptions, and tags
✅ **YouTube Video Generator** – Creates videos using AI-generated scripts and uploads via API
✅ **LinkedIn Auto Publisher** – Generates post content using AI and publishes it with an image or link
✅ **Website SEO Analyzer** – Scrapes and audits web content, then optimizes metadata and keywords
✅ **Agent Collaboration** – Each agent communicates with others to share context and improve results
✅ **Fully Automated Pipelines** – Once triggered, runs full digital marketing cycles autonomously

---

## 🧩 Architecture

**Platform:** n8n (self-hosted or cloud)
**Agents:**

* **Agent 1:** YouTube SEO Optimizer
* **Agent 2:** YouTube Video Creator & Uploader
* **Agent 3:** LinkedIn Post Generator & Publisher
* **Agent 4:** Web SEO Analyzer

Each agent uses **API integrations**, **LLM prompts**, and **custom function nodes** to execute tasks.

---

## ⚙️ Technologies Used

| Component       | Technology                                     |
| --------------- | ---------------------------------------------- |
| Workflow Engine | n8n                                            |
| AI/LLM          | OpenAI / Gemini / Ollama API                   |
| Video Creation  | Pictory / Synthesia / FFmpeg                   |
| YouTube API     | YouTube Data API v3                            |
| LinkedIn API    | LinkedIn Marketing Developer API               |
| Web SEO         | Google SERP API, BeautifulSoup, Python scripts |
| Database        | PostgreSQL / n8n internal DB                   |
| Deployment      | Docker / n8n Cloud / Localhost                 |

---

## 🧠 Example Workflow

### 🔹 YouTube SEO Optimization Flow

1. Input a topic or YouTube link
2. Fetch metadata and analyze keywords
3. Regenerate SEO-optimized title, tags, and description using AI
4. Update the YouTube video metadata via API

### 🔹 LinkedIn Post Automation

1. Trigger runs daily or on YouTube upload
2. AI generates post text summarizing the new video or content
3. Uploads post directly to LinkedIn with relevant hashtags and image

### 🔹 Web SEO Optimization

1. Fetch website URL content
2. Analyze keyword density, readability, and meta tags
3. Suggest improvements or auto-update using API

---

## 🧰 Setup Instructions

1. **Install n8n**

   ```bash
   npm install n8n -g
   n8n start
   ```

2. **Import Workflows**

   * Upload the provided `.json` workflow files into n8n Editor UI.
   * Configure your API keys for YouTube, LinkedIn, and AI models.

3. **Configure Environment Variables**

   ```
   OPENAI_API_KEY=<your-key>
   YOUTUBE_API_KEY=<your-key>
   LINKEDIN_ACCESS_TOKEN=<your-token>
   ```

4. **Run Agents**

   * Trigger manually or schedule with Cron nodes.

---

## 📈 Use Case

* Content creators automating their full YouTube–LinkedIn pipeline
* Agencies optimizing client SEO with minimal human input
* Businesses improving website SEO dynamically

---

## 💡 Future Enhancements

* Integrate Google Analytics for performance tracking
* Add X (Twitter) post automation
* Include AI thumbnail generation for YouTube
* Voice-over generation using TTS models

---
