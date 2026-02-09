# AutoPilotX-Lite 🚀  
AI Self-Healing Event-Driven Automation System (n8n)

## 📌 Overview
AutoPilotX-Lite is an AI-powered, self-healing automation system built using **n8n**.  
It detects system incidents, analyzes severity using AI, triggers remediation actions, and continuously learns from historical incidents.

## 🧠 Key Features
- Event-driven incident detection
- AI-based severity & confidence scoring
- Automated remediation workflows
- Persistent learning using n8n Data Tables
- Human-in-the-loop escalation for critical cases

## 🏗 Architecture
![Architecture](docs/architecture.png)

## 🔄 Workflow Logic
1. Trigger from health check or error webhook
2. Extract error context
3. AI decision engine classifies severity
4. Automated remediation is triggered
5. Results stored for continuous optimization

## 🛠 Tech Stack
- n8n
- OpenAI (GPT-based reasoning)
- Webhooks
- Data Tables (persistent learning)
- REST APIs

## ▶ How to Use
1. Import workflow JSON into n8n
2. Configure credentials (OpenAI, Webhooks)
3. Create required Data Tables (`incident_logs`)
4. Execute workflow from Proactive Health Check

## 📁 Repository Structure
