<div align="center">

# 🦞 OpenClaw

### Self-Hosted AI Assistant Framework

Run a private AI assistant on your own machine and connect it to messaging platforms like WhatsApp, Telegram, Discord, Slack, and more.

[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Node](https://img.shields.io/badge/node-%3E%3D22-green)](https://nodejs.org)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey)]()
[![Status](https://img.shields.io/badge/status-active-success)]()

</div>

---

# Overview

**OpenClaw** is a **self-hosted AI assistant framework** that lets you run a customizable AI agent locally and interact with it through messaging platforms and a web dashboard.

It acts as a **central AI hub** where you can connect multiple AI providers, messaging channels, and automation tools while keeping control over your data.

OpenClaw was originally developed under earlier project names **Clawdbot** and **Moltbot**, and has evolved into a modular system focused on:

- privacy
- extensibility
- local control
- messaging integrations

Instead of interacting with AI only through websites, OpenClaw allows you to **bring AI directly into your communication workflows**.

---

# Table of Contents

- Overview
- Key Features
- Architecture
- Requirements
- Quick Start
- Installation
- Configuration
- Messaging Channels
- AI Providers
- Skills & Extensions
- Dashboard
- Development
- Troubleshooting
- Security Best Practices
- Use Cases
- Contributing
- License

---

# Key Features

## Self-Hosted Architecture

OpenClaw runs on your local machine or private server, meaning:

- you control API keys
- logs stay local
- integrations remain private
- you choose which AI providers to use

This design allows individuals and teams to run AI assistants **without relying on centralized hosted bots**.

---

## Model Flexibility

OpenClaw supports multiple AI providers and can be configured to route requests to different models depending on the task.

Supported providers include:

- OpenAI models
- Anthropic Claude models
- Google Gemini
- local LLMs (via tools like Ollama)

This allows you to mix **fast models for quick replies** and **larger models for reasoning tasks**.

---

## Multi-Platform Messaging

OpenClaw can connect to several messaging platforms so your AI assistant is available wherever you communicate.

Supported platforms include:

- WhatsApp
- Telegram
- Discord
- Slack
- Matrix
- Signal
- iMessage (macOS)

Once connected, you can send messages to your assistant directly from those platforms.

---

## Skills and Extensions

OpenClaw uses a modular **skills system** that allows developers to add new capabilities.

Examples of skills include:

- web search
- weather
- file organization
- coding utilities
- calendar integration
- task automation

Skills can be installed from a registry or created manually.

---

## Persistent Memory

The assistant can store context and conversation history locally.

This allows it to:

- remember preferences
- track tasks
- maintain long-term context
- improve interaction continuity

---

## Web Dashboard

OpenClaw provides a built-in dashboard for monitoring and managing your assistant.

Features include:

- viewing logs
- managing integrations
- installing skills
- editing configuration
- monitoring usage

The dashboard runs locally in your browser.

---

# Architecture

OpenClaw follows a modular architecture.

Core components include:

**Core Engine**

Handles message routing, AI interactions, and plugin execution.

**Channel Connectors**

Adapters for messaging platforms such as Telegram or Discord.

**Skill System**

Plugin framework that adds functionality.

**AI Provider Layer**

Connects to different language model providers.

**Dashboard**

Web interface for monitoring and configuration.

This architecture allows developers to extend OpenClaw without modifying the core system.

---

# Requirements

Minimum system requirements:

Operating Systems

- macOS 10.15+
- Windows 10 / 11
- Linux (Ubuntu, Debian, Fedora, Arch)

Software

- Node.js 22 or newer

Check installed version:

```bash
node --version
````

You may also need:

* an API key from an AI provider
* internet connection (unless using local models)

---

# Quick Start

The fastest way to install OpenClaw is using the automated installer.

macOS / Linux

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Windows (PowerShell)

```powershell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

After installation, run the onboarding wizard.

```bash
openclaw onboard
```

The wizard will guide you through:

* naming your assistant
* selecting AI providers
* adding API keys
* enabling messaging platforms

---

# Launch the Dashboard

Start the local dashboard.

```bash
openclaw dashboard
```

Default address:

```
http://127.0.0.1:18789
```

The dashboard provides access to configuration tools and system monitoring.

---

# Installation (Manual)

If you prefer manual installation:

Install via npm:

```bash
npm install -g openclaw
```

Verify installation:

```bash
openclaw --version
```

---

# Configuration

Configuration files are stored locally.

macOS / Linux

```
~/.openclaw/
```

Windows

```
C:\Users\<username>\.openclaw\
```

Important files:

```
openclaw.json
workspace/SOUL.md
```

`openclaw.json`

Main configuration file containing provider settings, integrations, and system options.

`SOUL.md`

Defines the assistant's personality and behavioral rules.

Edit configuration using:

```bash
openclaw config edit
```

---

# Messaging Channels

OpenClaw supports several messaging integrations.

Example: connecting WhatsApp.

```bash
openclaw channels login whatsapp
```

A QR code will appear in the terminal.
Scan it with your phone to authenticate.

Other channels follow similar setup steps.

Detailed instructions are available in the official documentation.

---

# AI Providers

OpenClaw can connect to multiple AI providers.

Example configuration includes:

* OpenAI
* Anthropic
* Google
* local models

You can configure different providers for:

* chat
* summarization
* automation tasks
* background analysis

---

# Skills and Extensions

Skills extend the capabilities of OpenClaw.

Install a skill:

```bash
openclaw skills install <skill-name>
```

List installed skills:

```bash
openclaw skills list
```

Developers can create custom skills using the plugin system.

---

# Development

If you want to contribute or modify the project.

Clone the repository:

```bash
git clone https://github.com/openclaw/openclaw.git
```

Install dependencies:

```bash
npm install
```

Run development mode:

```bash
npm run dev
```

---

# Troubleshooting

Common issues and fixes.

Command not found

Restart the terminal or ensure OpenClaw is in your PATH.

Dashboard not opening

Check if the port is already in use.

AI not responding

Verify:

* API keys
* internet connection
* provider configuration

View logs:

```bash
openclaw logs
```

---

# Security Best Practices

Recommended practices when running OpenClaw.

* Keep the dashboard on **localhost**
* Avoid exposing ports publicly
* Rotate API keys periodically
* Install skills only from trusted sources
* Keep dependencies updated

---

# Use Cases

OpenClaw can be used for many workflows.

Examples include:

Personal AI assistant
Developer coding helper
Research assistant
Messaging automation
Customer support bots
Knowledge management tools

---

# Contributing

Contributions are welcome.

Ways to contribute include:

* improving documentation
* reporting bugs
* building new skills
* improving integrations

Please open issues or pull requests on GitHub.

---

# License

OpenClaw is released under the **MIT License**.

See the LICENSE file in the repository for full details.

---

<div align="center">

Made with ❤️ by the OpenClaw community

</div>
