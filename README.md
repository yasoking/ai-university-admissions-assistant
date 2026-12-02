# AI University Admissions Assistant

An AI-powered university admissions assistant designed to streamline student consultancy operations through intelligent information retrieval, automated university comparisons, and conversational AI.

## Project Overview

This system provides an internal AI assistant for admissions consultants, enabling them to retrieve accurate university information and respond to student inquiries efficiently through Telegram.

## Key Features

- AI-powered conversational assistant
- Telegram text and voice message support
- Automatic voice transcription
- University-specific program search
- Cross-university comparison
- Tuition and seat fee filtering
- Budget-based university recommendations
- Multilingual program search
- Redis-powered conversational memory
- Telegram update deduplication
- Structured data retrieval from Google Sheets
- Modular and reusable workflow architecture

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | Large language model and voice transcription |
| Redis | Conversational memory and deduplication |
| Google Sheets | University program database |
| Telegram Bot API | Messaging interface |
| JavaScript | Data processing and filtering |
| Docker | Containerized deployment |
| PostgreSQL | n8n persistence layer |

## System Architecture

The system consists of six processing layers:

1. Telegram Input
2. Update Deduplication
3. Message Processing and Normalization
4. AI Agent and Decision Making
5. Knowledge Retrieval and Memory
6. Response Generation and Delivery

### Main Workflow

![Main Workflow](screenshots/main-workflow.png.png)

### University Search Engine

![University Search](screenshots/university-search.png.png)

### Cross-University Search Engine

![Cross-University Search](screenshots/cross-university-search.png.png)

### Telegram Demonstration

![Telegram Demo](screenshots/telegram-demo.png.png)

## Repository Structure

- `workflows/` - Exported n8n workflow definitions
- `screenshots/` - System architecture and demonstration images
- `README.md` - Project documentation

## Engineering Highlights

- Modular workflow design
- Atomic Redis counter-based duplicate detection
- Context-aware conversational interactions
- Deterministic database filtering
- Structured AI tool integration
- Queue-mode deployment architecture
- Separation of AI reasoning and database retrieval

## Use Case

The assistant is designed for internal use by university admissions consultants to reduce manual research, improve response consistency, and accelerate student support.

## Installation

1. Deploy an n8n instance.
2. Configure Redis and PostgreSQL.
3. Import the workflow JSON files.
4. Configure Telegram, Gemini, Redis, and Google Sheets credentials.
5. Connect the search subworkflows to the main AI agent.
6. Configure the university database.
7. Test and publish the workflows.

## Project Status

Functional prototype with tested Telegram integration, conversational memory, university search, cross-university comparisons, and duplicate update detection.

## Author

Yaser Raslan

Mechatronics Engineer | AI Automation & Workflow Developer

GitHub: https://github.com/yasoking
