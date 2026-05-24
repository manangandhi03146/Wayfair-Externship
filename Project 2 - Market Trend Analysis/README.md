# Project 2: Market Trend Analysis

## Overview

An automated market-research workflow that collects product, social, and market signals for home goods categories, identifies trends, generates report sections, creates an HTML report, and uploads it to Google Drive.

## Problem

Market trend research can be slow and fragmented because insights are spread across product listings, social platforms, blogs, and external market data sources.

## Solution

The workflow routes user input by category, scrapes Amazon products, collects social and market signals, uses Gemini agents to judge products and identify trends, generates visual prompts and written report sections, assembles an HTML report, and stores the output in a structured Google Drive folder.

## Tech Stack

- n8n
- Google Gemini
- Google Drive
- HTTP APIs
- HTML
- JavaScript

## Key Features

- Category validation and routing
- Amazon collection and direct product scraping
- Instagram, Pinterest, blog, and market-data collection
- AI product categorization and trend identification
- Image prompt generation and report writing
- HTML report generation and Google Drive upload

## Repository Contents

- `workflow.json` — sanitized n8n workflow file
- `code-snippets.md` — extracted JavaScript logic from custom code nodes
- Workflow screenshots — visual proof of the workflow built in n8n

## Workflow Screenshots

### Workflow Stage 1 2

![Workflow Stage 1 2](./workflow-stage-1-2.png)

### Workflow Stage 3 4

![Workflow Stage 3 4](./workflow-stage-3-4.png)

### Workflow Report Generators

![Workflow Report Generators](./workflow-report-generators.png)

### Workflow Report Export

![Workflow Report Export](./workflow-report-export.png)

### Workflow Drive Upload

![Workflow Drive Upload](./workflow-drive-upload.png)

## How to Use

1. Open n8n.
2. Import `workflow.json`.
3. Reconnect required credentials such as Google Gemini, Google Drive, Hugging Face, or other APIs.
4. Update any placeholder API keys or endpoint values.
5. Run the workflow using the configured trigger.

## Skills Demonstrated

This project demonstrates AI workflow design, API integration, automation logic, prompt engineering, structured data handling, and report/output generation.
