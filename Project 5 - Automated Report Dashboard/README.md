# Project 5: Automated Report Dashboard

## Overview

A Google Drive automation workflow that finds the latest P2 and P3 reports, merges them, parses the content, builds a dashboard-style HTML report, and prepares it for download.

## Problem

When reports are created repeatedly across categories and dates, organizing the latest outputs and turning them into a single dashboard can become repetitive and error-prone.

## Solution

The workflow searches Google Drive for the Wayfair reports folder, identifies category and date folders, downloads the latest P2 and P3 files, merges and parses them, builds dashboard HTML, and prepares the result for download.

## Tech Stack

- n8n
- Google Drive API
- HTML
- JavaScript
- Automation workflows

## Key Features

- Manual trigger for report generation
- Google Drive folder discovery
- Latest-date folder detection
- P2/P3 report downloading and binary handling
- Report parsing and dashboard HTML assembly
- Prepared downloadable dashboard output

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
