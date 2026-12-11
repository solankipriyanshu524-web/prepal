# PrepPal — Intelligent AI Technical Interview Platform

**An interactive, context-aware technical interview simulator that observes, evaluates, and guides candidates in real time.**

PrepPal bridges the gap between traditional coding practice platforms and real-world technical interviews by combining conversational AI, real-time code analysis, voice interaction, and system design tools within a unified interview environment.

## 🚀 Core Features

### 1. Multimodal Voice Interaction
- Real-time speech recognition using the Web Speech API.
- AI interviewer capable of delivering questions, contextual follow-ups, and verbal guidance.
- Dynamic audio waveform visualization reflecting listening, speaking, and processing states.
- Hands-free conversational interview experience.

### 2. Proactive AI Observer — Flagship Feature

Unlike conventional AI interview platforms that respond only to explicit prompts, PrepPal actively monitors candidate activity throughout the interview.

- **Real-Time Code Analysis:** Detects potential inefficient nested loops, infinite loop risks, missing pointer updates, and hardcoded return values.
- **Context-Aware Intervention:** Provides targeted feedback based on the candidate's current implementation.
- **Inactivity Detection:** Identifies prolonged inactivity and initiates Socratic guidance after 50 seconds.
- **Adaptive Difficulty:** Introduces advanced engineering constraints, including large-scale data processing, memory limitations, and distributed system challenges.
- **Interactive Observer Controls:** Configurable monitoring, contextual notifications, and quick-response actions.

### 3. Multi-Provider AI Architecture

A flexible AI integration layer supporting cloud-based and locally hosted language models.

| Provider | Purpose |
|---|---|
| Google Gemini | Cloud-based interview intelligence |
| OpenAI GPT-4o-mini | Conversational reasoning and evaluation |
| Ollama / Llama 3.2 | Local LLM inference |
| Demo Simulator | API-key-free platform exploration |

Local inference reduces dependence on external AI services and enables offline model execution when properly configured.

### 4. Integrated Coding Environment
- VS Code-powered Monaco Editor.
- JavaScript and Python syntax highlighting.
- Interactive code execution sandbox.
- Real-time console output and debugging feedback.
- Integrated AI-assisted code evaluation.

### 5. Interactive System Design Whiteboard
- Freehand drawing, geometric shapes, and connectors.
- Predefined architectural components: Client, Load Balancer, API Gateway, Redis Cache, and PostgreSQL Database.
- High-resolution PNG export.
- High-DPI canvas rendering.

### 6. Automated Interview Evaluation

Generates structured post-interview performance reports covering:
- Technical accuracy
- Code quality
- Problem-solving ability
- Communication effectiveness
- Estimated time and space complexity
- Overall performance score
- Hiring recommendation
- Personalized improvement suggestions

Interview reports can be exported in JSON format for further analysis.

## 🏗️ System Architecture

- **Interaction Layer:** Voice recognition, speech synthesis, and candidate interface.
- **Execution Layer:** Monaco Editor, code sandbox, and system design canvas.
- **Intelligence Layer:** AI provider integrations, contextual reasoning, and proactive observation.
- **Evaluation Layer:** Performance assessment, complexity estimation, and report generation.

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React 19 |
| Styling | Tailwind CSS v4 |
| Code Editor | Monaco Editor |
| Voice Processing | Web Speech API |
| Graphics | HTML5 Canvas |
| Cloud AI | Google Gemini, OpenAI |
| Local AI | Ollama, Llama 3.2 |
| Build Tool | Vite |
| Icons | Lucide |

## ⚡ Getting Started

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Open the application at `http://localhost:5173`.

Select your preferred AI provider or use Demo Mode to explore the platform without API credentials.

## 🚢 Deployment Options

- Render
- Railway
- Vercel with Render backend
- Self-hosted Docker Compose

Refer to the deployment guide for environment configuration and hosting instructions.

## 🎯 Project Objectives

- Simulate realistic technical interview environments.
- Enable proactive, context-aware AI assistance.
- Evaluate engineering reasoning beyond final code correctness.
- Reduce dependency on individual AI providers.
- Make technical interview preparation more interactive and accessible.

## 👥 Contributors

Developed through collaborative software engineering, AI integration, and technical experimentation.
