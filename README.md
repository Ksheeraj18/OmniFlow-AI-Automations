# OmniFlow: AI Workflow Automation Systems

This repository contains the exported Node JSON workflows for **OmniFlow**, an automated AI-driven background system utilizing [n8n](https://n8n.io/) to connect disjointed APIs, aggregate data, and automatically pass it through AI reasoning.

## Workflow 1: LinkedIn Content Automation
*File: `linkedin_automation.json`*

This workflow acts as a completely autonomous social media manager. It triggers daily to read pending content ideas from a Google Sheet, generates a professional LinkedIn post using the **Groq API** (running LLaMA-3), and automatically crafts a custom image text prompt. 

It then reaches out to **Stability AI** to generate a high-quality relevant image, synthesizes an audio voiceover using **VoiceRSS**, and compiles all the media into a final generated video using **Creatomate**. Once rendered, the system downloads the final video and automatically emails it, updating the tracking Google Sheet upon completion.

![LinkedIn Workflow](./linkedin_workflow.png)

## Workflow 2: Autonomous Blog Publisher
*File: `blog_automation.json`*

This workflow simplifies the blogging pipeline. Triggered on a schedule, it retrieves pending blog topics from a Google Sheet. It then queries the **Groq API** twice:
1. To write the long-form blog post in properly formatted HTML.
2. To generate a catchy, click-optimized email subject line.

The system independently emails the drafted blog content and subject line, updates the Google Sheet status to "Published", and proactively prompts Groq to generate a brand new topic idea, injecting it back into the spreadsheet queue as "Pending" for the next cycle.

![Blog Workflow](./blog_workflow.png)

---
### Setup Instructions
To import these workflows into your own n8n instance:
1. Open your n8n dashboard.
2. Click **Add Workflow**.
3. Use the **Import from File** option (or copy-paste the JSON code directly into the visual canvas).
4. Re-configure the credential nodes (Google Sheets, Groq, Stability AI, Gmail, etc.) using your own API keys.
