# Email Support Agent

Systems that read your incoming support emails, sort them by what matters, draft the replies, and hold the risky ones for a person to approve. A support team can clear its inbox without losing control of refunds and complaints.

## What it does

The agent reads each incoming email as it arrives. It sorts the email into Billing, Technical, Complaint or General. It drafts a reply in plain words.

Billing messages and complaints wait for a person to approve the reply before it goes out. Known technical problems get a clear reply. Unknown technical problems go to a developer on Telegram with a short factual summary. Every email, reply and decision is logged in a sheet, so nothing is lost.

## How it is built

It runs on n8n. An AI Agent reads the email subject and body. It uses the Groq chat model openai/gpt-oss-120b. A structured output parser forces the answer into a fixed shape: category, sub category, draft reply and technical summary. The agent follows set rules for each category, so a refund is never treated like a general question. A person stays in charge of the risky replies, and the AI never sends a billing reply on its own.

## Demo

Walkthrough video, 2 minutes 23 seconds:
https://drive.google.com/file/d/1vHcYoYZgVT6-e5DTL10jYxb9bo3jDXqo/view?usp=sharing

Working demo page:
https://www.faruqautomate.com.ng/workflows/email-support-agent-workflow

## Setup

1. Import email-support-agent.json into n8n.
2. Create these credentials in n8n and connect them to the matching nodes: Groq, Gmail, Google Sheets, Telegram.
3. Replace the placeholders in the workflow: YOUR_APPROVAL_EMAIL with the email that approves replies, YOUR_SHEET_DOCUMENT_ID with your Google Sheet, YOUR_TELEGRAM_CHAT_ID with your Telegram chat.
4. In Gmail, label the inbox you want the agent to read with a Support label, and set that label in the fetchEmail node.
5. Leave the workflow inactive until you have tested it. Send yourself a test email in each category, check the draft, click Approve once, and check the sheet and the inbox before you turn it on.

## Files

email-support-agent.json is the full workflow. screenshots/email-support-agent-workflow.png shows the workflow in the n8n editor.
