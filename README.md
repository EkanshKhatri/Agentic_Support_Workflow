# Agentic Customer Support System

## Overview
This project is an automated, AI-driven customer support pipeline built to reduce operational costs and prevent support team burnout. It uses a multi-agent architecture to handle incoming support queries, resolve basic issues instantly, and intelligently escalate complex or frustrated tickets to human agents.

## Architecture & Workflow
The orchestration layer is built in **n8n**, utilizing **Groq's LLaMA** models for AI processing.

1. **Intake Classifier Agent:** Analyzes the incoming webhook payload, categorizing the issue (FAQ, Technical Issue, Complaint, General) and scoring the customer sentiment.
2. **FAQ Responder Agent:** If the query is an FAQ or General inquiry, this agent instantly drafts and sends a resolution based on the company knowledge base.
3. **Escalation Handler (HITL):** If the sentiment is Negative or the category is a Technical Issue, the automated response is halted. The AI generates a context summary and routes the ticket to a human support channel via **Slack**.
4. **Data Pipeline:** Every interaction, sentiment score, and routing decision is securely logged into a Google Sheets database.

## Analytics Dashboard
The backend pipeline connects to a live **Google Looker Studio** dashboard, providing stakeholders with real-time visibility into:
* Customer sentiment trends
* Ticket volume by category
* AI resolution rates vs. Human escalation frequency

## Tech Stack
* **Orchestration:** n8n
* **AI Models:** Groq (LLaMA)
* **Database:** Google Sheets
* **Analytics/BI:** Google Looker Studio
* **Alerting:** Slack API

## Files Included
* `Agentic_Support_Workflow.json`: The complete export of the n8n architecture.
* Included screenshots showcasing the n8n canvas and the deployed analytics dashboard.