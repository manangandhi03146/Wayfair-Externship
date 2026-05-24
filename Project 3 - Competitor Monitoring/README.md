# Project 3: Competitor Monitoring

## Overview

A competitor-analysis workflow that compares Wayfair rug listings against Amazon and Walmart products, then generates a structured competitive intelligence report.

## Problem

Competitive analysis requires gathering data from several retailers and turning inconsistent product details into clear pricing, positioning, and supplier insights.

## Solution

The workflow parses category and retailer URLs, extracts Wayfair, Amazon, and Walmart product data, merges the results, sends the combined dataset through multiple Gemini analysis agents, and outputs a clean HTML competitor report.

## Tech Stack

- n8n
- Google Gemini
- Google Drive
- Wayfair data extraction
- Amazon/Walmart scraping
- HTML
- JavaScript

## Key Features

- Category and URL parsing
- Wayfair product extraction
- Amazon and Walmart scraping branches
- Product merging and cleaning
- AI-generated executive, pricing, comparison, and recommendation sections
- HTML report generation and Google Drive upload

## Repository Contents

- `workflow.json` — sanitized n8n workflow file
- `code-snippets.md` — extracted JavaScript logic from custom code nodes
- Workflow screenshots — visual proof of the workflow built in n8n

## Workflow Screenshots

### Workflow Data Extraction

![Workflow Data Extraction](./workflow-data-extraction.png)

### Workflow Ai Analysis

![Workflow Ai Analysis](./workflow-ai-analysis.png)

### Workflow Report Export

![Workflow Report Export](./workflow-report-export.png)

## How to Use

1. Open n8n.
2. Import `workflow.json`.
3. Reconnect required credentials such as Google Gemini, Google Drive, Hugging Face, or other APIs.
4. Update any placeholder API keys or endpoint values.
5. Run the workflow using the configured trigger.

## Skills Demonstrated

This project demonstrates AI workflow design, API integration, automation logic, prompt engineering, structured data handling, and report/output generation.
