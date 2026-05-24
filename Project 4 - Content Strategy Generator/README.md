# Project 4: Content Strategy Generator

## Overview

A workflow that accepts uploaded Project 2 and Project 3 HTML reports, extracts their content, and generates a Wayfair-style content strategy report.

## Problem

Market and competitor research is only useful if it can be converted into practical marketing ideas, content pillars, and campaign recommendations.

## Solution

The workflow uses an upload form to collect P2 and P3 reports, extracts and cleans their text, prompts Gemini to create a structured content strategy, parses the output, builds an HTML deliverable, and prepares it for download and preview.

## Tech Stack

- n8n
- Google Gemini
- HTML
- JavaScript
- File upload workflow

## Key Features

- HTML report upload form
- File extraction and content cleaning
- Gemini-based content strategy generation
- Structured JSON parsing
- HTML report builder
- Download and preview output

## Repository Contents

- `workflow.json` — sanitized n8n workflow file
- `code-snippets.md` — extracted JavaScript logic from custom code nodes
- Workflow screenshots — visual proof of the workflow built in n8n

## Workflow Screenshots

### Workflow

![Workflow](./workflow.png)

## How to Use

1. Open n8n.
2. Import `workflow.json`.
3. Reconnect required credentials such as Google Gemini, Google Drive, Hugging Face, or other APIs.
4. Update any placeholder API keys or endpoint values.
5. Run the workflow using the configured trigger.

## Skills Demonstrated

This project demonstrates AI workflow design, API integration, automation logic, prompt engineering, structured data handling, and report/output generation.
