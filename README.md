# PostGenerator

A multi-agent n8n workflow that turns a topic into a ready-to-send newsletter. An orchestrator agent coordinates a research agent and a writer agent, and the final newsletter is delivered by email.



<img width="1804" height="895" alt="Topic to Post - Simple Multi-Agent Orchestrator" src="https://github.com/user-attachments/assets/d4229932-234e-45cb-99b3-04d217666526" />


## What it does
- Takes a topic from a simple web form (`index.html`) via webhook, or from the n8n chat trigger
- **Orchestrator Agent** coordinates the two sub-agents and decides the order of calls
- **Research Agent** gathers facts on the topic from Wikipedia
- **Writer Agent** turns the research into a structured newsletter draft
- Sends the final newsletter through Gmail

## How it works
Webhook / Chat Trigger → Orchestrator Agent → Research Agent (Wikipedia) → Writer Agent (Gmail)

The sub-agents are exposed to the orchestrator as tools. Each has its own prompt and model, so research and writing can be improved independently.

## Tech stack
- n8n (workflow orchestration, multi-agent setup)
- OpenAI Chat Models (orchestrator, research, and writer agents)
- Wikipedia tool (research source)
- Gmail (newsletter delivery)
- HTML/JS (simple frontend form)

## Setup
1. Import `workflow.json` into n8n (Workflows → Import from file).
2. Add your own credentials for OpenAI and Gmail.
3. In the Gmail node, set the recipient email.
4. Activate the workflow and copy the **Production webhook URL** from the Webhook node.
5. In `index.html`, replace `PUT_YOUR_N8N_WEBHOOK_URL_HERE` with that URL.
6. Open `index.html` in your browser, enter a topic, and submit.

To test without the form, use **Open chat** in n8n and type a topic, e.g. `UPI in India`.

## Troubleshooting
- **CORS error in the browser:** in the Webhook node, set **Allowed Origins** to allow your page.
- **Nothing happens:** check the workflow is activated and you're using the production URL, not the test URL.

## Example output
Add a screenshot of a sample newsletter email here.

## Future improvements
- Replace Wikipedia with a web search API for fresher sources
- Add an editor or fact-check agent before sending
- Add memory so the newsletter style stays consistent across runs
