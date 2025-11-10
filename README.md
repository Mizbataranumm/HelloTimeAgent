# 🕒 HelloTimeAgent (Java + Google ADK)

**HelloTimeAgent** is an AI-powered Java project built using **Google's Agent Development Kit (ADK)** and the **Gemini API**.

It can understand natural language questions like "What's the time in Bangalore?" and respond with the **real-time current time** for any city.

---

## 🚀 Features

- 🤖 Uses Google **Gemini model** via ADK
- 🗣️ Understands natural-language questions
- 🕓 Displays real-time time based on the city
- 💻 Built entirely in **Java 17** with **Maven**
- 🔑 Secure API key management via `.env` or `env.bat`
- ⚙️ Command-line interface (CLI) for chatting with the agent

---

## 🏗️ Project Structure

```
my_agent
│   pom.xml
│   env.bat
│
└───src
    └───main
        └───java
            └───com
                └───example
                    └───agent
                            HelloTimeAgent.java
                            AgentCliRunner.java
```

---

## 🧰 Technologies Used

| Component | Purpose |
|-----------|---------|
| **Java 17** | Core programming language |
| **Maven** | Dependency and build management |
| **Google ADK** | Agent framework |
| **Gemini API** | AI model for natural language understanding |
| **ZonedDateTime** | Java API for handling real-time zones |

---

## 🧠 How It Works

1. The **Gemini model** understands your question (e.g., "What's the time in London?").
2. It calls your **custom Java function** `getCurrentTime()`.
3. That function uses Java's `ZoneId` and `ZonedDateTime` to find the real local time.
4. The response is displayed in the terminal.

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Mizbataranumm/HelloTimeAgent.git
cd HelloTimeAgent
```

### 2️⃣ Add Your Gemini API Key

Create or edit a file named `env.bat` inside your project folder and add your API key:

```bat
@echo off
set GOOGLE_GENAI_USE_VERTEXAI=FALSE
set GOOGLE_API_KEY=YOUR_API_KEY_HERE
```

⚠️ **Important:** Never commit your actual API key to GitHub! Keep `env.bat` in your `.gitignore` file.

### 3️⃣ Run the Agent (Command Line)

To run your AI agent from the terminal:

```bash
call env.bat
mvn compile exec:java -Dexec.mainClass="com.example.agent.AgentCliRunner"
```

You can now chat with your AI agent! 💬

```
You > What's the time in Bangalore?
Agent > The time in Bangalore is 10:30am.
```

---

## 👩‍💻 Author

**Mizba Taranum**

🎓 B.Tech in Computer Science & Engineering  
🏫 PESITM, Shivamogga  
🌍 Project: AI Time Agent using Google ADK + Gemini

⭐ If you like this project, give it a star on GitHub! ⭐
