# Wayfair Externship: AI Workflow Automation Portfolio

This repository documents a sequence of AI automation workflows built during a Wayfair-focused externship project. The work uses n8n, Google Gemini, Hugging Face, Google Drive, HTML generation, and JavaScript code nodes to automate research, competitor monitoring, content strategy, dashboard creation, and visual moodboard generation.

## Repository Structure

Each project has its own folder with:

- `README.md` explaining the project, workflow, and skills demonstrated
- `workflow.json` containing the importable n8n workflow
- `code-snippets.md` showing the custom JavaScript logic extracted from the workflow
- Workflow screenshot images showing the actual n8n build

## Projects

| Project | Focus | Main Output |
|---|---|---|
| Project 1 | AI Moodboard Generator | Generated moodboard image from a simple trend prompt |
| Project 2 | Market Trend Analysis | Market research report from product, social, and trend data |
| Project 3 | Competitor Monitoring | Competitive intelligence report comparing retailer/product data |
| Project 4 | Content Strategy Generator | Wayfair-style content strategy generated from P2/P3 reports |
| Project 5 | Automated Report Dashboard | Dashboard built from the latest saved reports in Google Drive |

## Skills Demonstrated

- AI agent workflow design in n8n
- Multi-step automation and routing logic
- API integration with Google Gemini, Hugging Face, Google Drive, and external HTTP endpoints
- Data extraction, parsing, cleaning, and transformation
- HTML report generation
- Competitor and market research automation
- Dashboard/report orchestration
- JavaScript code-node development

## Note

The workflows have been sanitized for GitHub. API keys, credentials, and runtime account details are not included. To run the workflows, import the JSON files into n8n and connect your own credentials.
