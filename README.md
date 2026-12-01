# AI Email Assistant (n8n)

**Skillinf Internship: AI Automation with n8n, Week 2**
**Author:** Vetrivel Balakrishnan

An n8n workflow that automatically reads incoming Gmail messages, classifies them with AI, writes a polite reply, and saves that reply as a **Gmail draft** for human review.

---

## Overview

Replying to emails is repetitive. This workflow handles the first pass:

1. Detects a new email in Gmail.
2. Uses an AI model to classify it (Important, Inquiry, or Spam).
3. Generates a professional reply for emails that need one.
4. Creates a draft in Gmail. Nothing is sent automatically, so you can review each reply before sending.

## Workflow Architecture

```
Gmail Trigger → Text Classifier → Basic LLM Chain → Create a draft (Gmail)
                      │                  │
                Groq Chat Model    Groq Chat Model
                (classification)     (reply writing)
```

| Node | Purpose |
|------|---------|
| **Gmail Trigger** | Starts the workflow when a new email arrives. |
| **Text Classifier** | Sorts each email into a category using AI. |
| **Groq Chat Model** | The language model powering classification. |
| **Basic LLM Chain** | Writes a short, polite reply to the email. |
| **Groq Chat Model (second)** | The language model powering reply generation. |
| **Gmail: Create a draft** | Saves the AI reply as a draft addressed to the sender. |

## Categories

| Category | Description | Action |
|----------|-------------|--------|
| **Important** | Urgent or work-related emails that need a response | Reply drafted |
| **Inquiry** | Questions, greetings, or requests for information | Reply drafted |
| **Spam** | Ads, promotions, newsletters, or irrelevant emails | Ignored |

## Prerequisites

- An [n8n](https://n8n.io) account (Cloud or self-hosted)
- A Google account with Gmail (connected through OAuth in n8n)
- A [Groq](https://console.groq.com) API key (free tier is enough). OpenAI or Google Gemini can be used instead.

## Setup

1. **Import the workflow.** In n8n, create a new workflow, open the **⋯** menu, choose **Import from file**, and select the exported JSON file.
2. **Connect Gmail.** Open **Gmail Trigger** and **Create a draft**, then select or create a Google credential and sign in.
3. **Connect the AI model.** Open each **Groq Chat Model** node and add your Groq API key under Credentials.
4. **Check the key fields:**
   - Text Classifier, *Text to Classify*: `{{ $json.snippet }}`
   - Basic LLM Chain, *Prompt* (Expression mode):
     ```
     You are a professional email assistant. Write a polite, short reply to this email.

     Subject: {{ $('Gmail Trigger').item.json.Subject }}
     Email: {{ $('Gmail Trigger').item.json.snippet }}

     Write only the email body. Do not include a subject line.
     Sign off as Vetrivel B.
     ```
   - Create a draft, *Subject*: `Re: {{ $('Gmail Trigger').item.json.Subject }}`
   - Create a draft, *Message*: `{{ $json.text }}`
   - Create a draft, *To Email*: `{{ $('Gmail Trigger').item.json.From }}`
5. **Make sure the classifier branches are connected.** Connect **Important** and **Inquiry** to the Basic LLM Chain. Leave **Spam** unconnected.

## Usage

1. Send a test email to the connected Gmail account from another address.
2. Open **Gmail Trigger** and click **Fetch Test Event**.
3. Click **Execute workflow**.
4. Confirm that every node on the path shows a green tick.
5. Open Gmail → **Drafts** and review the AI-written reply.
6. To run it automatically, switch the workflow to **Active** or **Publish** it.

## Example

**Incoming email**
> Subject: Hello reg
> Body: How are you?

**Generated draft** (saved in Gmail Drafts)
> Subject: Re: Hello reg
> Hi, I'm doing well, thank you! I hope you're doing great too.
> Best regards,
> Vetrivel B.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| "Node was not executed" | The email was classified into a branch that isn't connected. Check the Text Classifier output and connect that category to Basic LLM Chain. |
| "Text to Classify is required" | Enter `{{ $json.snippet }}` in Expression mode. |
| No output from Text Classifier | Add more categories (Inquiry, Spam) or enable the *Other* branch option. |
| Reply contains a "Subject:" line | Add "Write only the email body" to the prompt. |
| Gmail authentication error | Re-create the Google credential and sign in again. |

## Tech Stack

- n8n (workflow automation)
- Groq Chat Model (LLM)
- Gmail API (trigger and drafts)

## Learning Outcomes

- Triggering workflows from Gmail
- Classifying text with AI
- Prompt design for email replies
- Passing data between nodes with expressions
- Automating draft creation for human review

## License

Created for educational purposes as part of the Skillinf virtual internship.
