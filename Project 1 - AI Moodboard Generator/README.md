# Project 1: AI Moodboard Generator

## Overview

An n8n workflow that turns a simple design trend idea into a polished image-generation prompt, sends it to Hugging Face FLUX, and returns a generated moodboard image.

## Problem

Design and marketing teams need a fast way to convert trend ideas into visual inspiration boards without manually writing detailed prompts or managing image-generation API calls.

## Solution

The workflow uses Google Gemini to expand a simple trend input into a detailed moodboard prompt, cleans the prompt for API compatibility, sends it to Hugging Face, and renames the generated image output.

## Tech Stack

- n8n
- Google Gemini
- Hugging Face Inference API
- FLUX.1-schnell
- JavaScript

## Key Features

- Chat-triggered workflow input
- Gemini-powered prompt engineering
- Prompt cleaning and formatting with JavaScript
- Hugging Face FLUX image-generation API integration
- Automatic output file renaming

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
