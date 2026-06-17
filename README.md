# RikuProject

A Python client for interacting with the riku.ai webhook API.

## What it does
This project provides a simple script to send a prompt to the riku.ai webhook endpoint. It allows users to programmatically trigger AI prompt executions and receive the generated output from the Riku platform.

## Stack
| Component | Detail |
|---|---|
| Language | Python 3.9 |
| Key libraries | requests |
| Port / endpoint | https://prompts.riku.ai/webhook/run |

## Quick Start
```bash
# Install dependencies
pip install -r requirements.txt

# Run the script
python main.py
```

## Environment Variables (if any)
| Variable | Default | Description |
|---|---|---|
| None | | |

## API / Usage (if applicable)
The script sends a POST request to the Riku API with the following structure:
```json
{
  "Name": "YOUR_NAME",
  "Secret": "YOUR_SECRET",
  "Prompt ID": "PROMPT_ID",
  "Input 1": "PROMPT_TEXT",
  "n": 4
}
```
