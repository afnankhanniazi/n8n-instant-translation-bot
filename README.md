# Instant Translation Bot 🌍🤖

An automated, real-time messaging pipeline built with n8n orchestration and Groq's LLM to seamlessly detect and translate multilingual Telegram messages into English.

## 📌 Project Overview

Developed as an advanced automation task, this project demonstrates the integration of instant messaging APIs with high-speed Large Language Models. The core objective is to build a low-latency data pipeline that intercepts foreign language inputs, processes them through an AI intelligence layer, and routes the transformed English text back to the user instantly. 

By utilizing **Groq** for high-speed inference and **n8n** for webhook orchestration, the architecture provides a seamless, automated user experience directly within Telegram, showcasing practical applications in data processing and AI-driven automation.

## 🏗️ Architecture & Data Pipeline

The workflow operates on a strict, event-driven four-tier architecture:

1. Input Layer (Telegram Webhook): The system continuously listens for incoming messages. Upon receiving a message, it captures the JSON payload containing the raw text, timestamp, and sender metadata.
2. Orchestration Layer (n8n): Acts as the central pipeline controller, parsing the payload and securely passing the required text variables to the external AI processing unit.
3. Intelligence Layer (Groq LLM): Utilizes an advanced open-source model running on Groq's LPU inference engine. It is strictly constrained by a prompt (`"Detect the language of the following text and translate it to English. Only return the translated English text and nothing else."`) to prevent hallucination and ensure accurate, strictly formatted data output.
4. Output Layer (Telegram API): Maps the translated string back to the original `message.chat.id` and executes a payload to deliver the translated response to the exact user instantly.

## 🚀 Prerequisites

To run or deploy this pipeline, you need the following:
* n8n Instance: Cloud or self-hosted.
* Telegram Bot Token: Generated via [@BotFather](https://t.me/BotFather) on Telegram.
* Groq API Key: Free API key from the [Groq Console](https://console.groq.com/).

## ⚙️ Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/instant-translation-bot.git](https://github.com/your-username/instant-translation-bot.git)
   cd instant-translation-bot
