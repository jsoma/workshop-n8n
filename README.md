# No-Code Agentic AI Pipelines with n8n

**NICAR 2026 | Jonathan Soma | [js4571@columbia.edu](mailto:js4571@columbia.edu)**

---

[Slides here](https://raw.githubusercontent.com/jsoma/workshop-n8n/main/n8n-pipelines.pdf)

## What is n8n?

n8n is a visual workflow automation tool. You drag "nodes" onto a canvas, connect them together, and hit run. Think of it like a flowchart that actually does things: fetching data, sending emails, talking to AI, posting to Slack.

There are many tools like this (Zapier, Make, Google Opal, ActivePieces, Flowise), but n8n is free to self-host, open source, and has 400+ integrations.

You can use n8n at [https://n8n.io](https://n8n.io) or self-host it. There are tiny little bonuses that (shockingly) might actually make it worth paying seven bucks a month for.

---

## Five Big ideas

### 1. Triggers: What starts your workflow?

Every workflow begins with a trigger -- the event that kicks things off.

| Trigger type | Example |
|---|---|
| **Manual** | You click a button |
| **Schedule** | Every Monday at 7am |
| **App event** | A Slack message arrives, a Google Doc is edited, an email shows up |
| **Webhook** | A URL is visited (e.g., a new story is pushed to your CMS) |

### 2. Nodes: The building blocks

Nodes are the steps in your workflow. Each one does one thing:

- **Trigger nodes** start the workflow
- **Action nodes** do something (send an email, post to Slack, query an AI)
- **Data nodes** fetch, filter, or transform information

You connect nodes by dragging lines between them. Data flows from left to right, one node's output becoming the next node's input.

For example, you might have a node that scrapes a YouTube video from your local city council, another node that transcribes it, another node that summarizes, and a final node that emails that summary to you.

### 3. Credentials and API keys

To connect n8n to an outside service (Gmail, Perplexity, OpenAI, Slack), you need to prove you're you. This is done with **API keys** -- think of them as a username and password for computer-to-computer interaction.

You'll usually:
1. Sign up for the service
2. Find the API key in your account settings
3. Paste it into n8n's credential manager

n8n stores them so even if you have twenty workflows you only need to set up your API key once.

### 4. AI nodes: The basics

When you add an AI node (OpenAI, Perplexity, Anthropic, etc.), you're doing the same thing as visiting your favorite chatbot and typing a question -- except now it's automated and connected to everything else.

Key settings you'll encounter:

- **Model name:** There are *many* versions of tools like ChatGPT. `gpt-5-nano` is fast and cheap, while `gpt-5.2` is more expensive but more... intelligent
- **Prompt** or **Text**: What you're asking the AI to do. This is where the craft is. Be specific.
- **Temperature**: How "creative" vs. deterministic the response is. 0 = very consistent, 1 = more varied. For journalism tasks, keep it low (0-0.3).
- **Structured output**: Instead of getting a blob of text back, you can ask for specific fields (headline, summary, key_names, etc.). This is critical for pipelines where the next step needs to use specific pieces of the AI's response.

You'll also see **JSON** show up a lot. That just means "data structured in a certain way."

### 5. Workflows vs. agents

**Workflow (pipeline):** A fixed sequence of steps. "Do A, then B, then C." Predictable, easy to debug. Great for: daily news digests, monitoring RSS feeds, sending scheduled summaries.

**Agent:** An AI that decides its own steps. You give it tools (web search, database lookup, etc.) and a goal, and it figures out what to do. More flexible, harder to debug. Useful for: processing tips where each tip might need different handling.

Workflows/pipelines are easier to reason through and debug, but agents are easier to build – you just give the agent a bunch of tools and it figures out the flow. n8n has a nice AI-powered builder that can handle most of the assembly for you, so it isn't always necessary to think too hard about architectural decisions.

---

## Your First Workflow: A Weekly Beat Briefing

This is what we build in the session. The flow looks like:

```
[Schedule: Monday 7am] → [Perplexity: Research my beat] → [OpenAI: Write the briefing] → [Gmail: Send it to me]
```

Four nodes, where each node's output feeds into the next.

---

## A fancy prompt

When a new YouTube video is uploaded by an specific account, have the video transcribed, summarized, and have a yes/no flag on whether certain topics were covered (crime, schools, environment, data centers, spending/budget/taxes). Surface "newsworthy" timestamps and include secondary relevant resources for recent news on similar topics.

--

## Practical Tips

- **Start simple.** Get a two- or three-node workflow running before you try anything ambitious with a thousand branches. Even just one trigger right into an action.
- **Test node by node.** Click "Execute step" on each node individually to see what data comes out before connecting the next one.
- **Use n8n's AI builder.** There's a panel on the right side that lets you describe what you want in plain English and it builds the workflow for you. I love it. *I love it.*
- **Drag and drop your data.** Between each node, data *in theory* moves as JSON. I say "in theory" because I'm a software eveloper and am incapable of understanding how it actually works. Dragging data from the left-hand side into your prompt, etc, is a great route instead of typing it.
- **Expect friction.** If you're stuck, it's probably the tool's fault, not yours! Sometimes actual code is genuinely easier than clicking through menus.
- **You don't need AI.** Automating a pipeline does *not* require AI. Getting a Slack message when a new school board meeting is uploaded to YouTube? That's just a workflow, no AI involved.

---

## Journalism Use Cases

| Use case | How it works |
|---|---|
| **Beat briefing** | Schedule + AI research + AI summary + email/Slack |
| **Tip processing** | Webhook/form submission + AI classification + routing to the right reporter |
| **Story alerts** | Schedule + RSS/web scrape + filter for keywords + Slack notification |
| **Source monitoring** | Schedule + check government website + compare to last check + alert on changes |
| **Meeting summarizer** | Webhook when recording uploaded + transcription + AI summary + email |
| **Translation pipeline** | Incoming document + AI translation + formatted output |

---

## Key Vocabulary

| Term | What it means |
|---|---|
| **Workflow** | A series of connected steps that automate a process |
| **Node** | A single step in a workflow |
| **Trigger** | The event that starts a workflow |
| **Credential** | Your stored login/API key for a service |
| **API** | Two computers talking to each other |
| **API key** | Your "password" for a computer-to-computer connection |
| **Webhook** | A URL that triggers an action when visited |
| **Pipeline** | Another word for workflow, emphasizes data flowing through steps |
| **Agent** | An AI that picks its own next steps instead of following a fixed path |
| **Structured output** | AI responses formatted as specific fields, not freeform text |
| **Temperature** | Controls randomness of AI output (lower = more consistent) |
| **Prompt** | The instructions you give to an AI model |

---

## Keep Learning

There are six million videos on YouTube about n8n (many by hucksters and hustler), but I find these ones pretty good:

1. **Master 80% of n8n by Learning Just These 17 Nodes** -- Best for understanding node categories systematically. Watching the same data flow through different node types is more instructive than seeing 50 different workflows.
   [https://www.youtube.com/watch?v=tf1mnCVWJkQ](https://www.youtube.com/watch?v=tf1mnCVWJkQ)

2. **Master 80% of n8n in 36 minutes** -- Covers flows, switches, custom APIs, and building agents with tools and memory. Fast-paced and covers a lot of ground.
   [https://www.youtube.com/watch?v=e3OV3LnrS7o](https://www.youtube.com/watch?v=e3OV3LnrS7o)

3. **n8n Quick Start Tutorial** -- A simple first flow, but gets into JavaScript parts that you can safely ignore as a beginner.
   [https://www.youtube.com/watch?v=4cQWJViybAQ](https://www.youtube.com/watch?v=4cQWJViybAQ)

**Documentation:**

- n8n Quick Start: [https://docs.n8n.io/try-it-out/quickstart/](https://docs.n8n.io/try-it-out/quickstart/)
- n8n Beginner Course: [https://docs.n8n.io/courses/level-one/](https://docs.n8n.io/courses/level-one/)
- Build an AI Workflow Tutorial: [https://docs.n8n.io/advanced-ai/intro-tutorial/](https://docs.n8n.io/advanced-ai/intro-tutorial/)
- Community Workflow Templates: [https://n8n.io/workflows/](https://n8n.io/workflows/) (8500+ templates to browse and remix)

# Another tool???

[Google Opal](https://opal.google/) is free, and completely out of this world. It's much more about vibes than n8n so it can be hit-or-miss, but it's worth a shot. Instead of feeding your prompt to n8n, feed it right to Opal.

You can give it the same prompt as n8n, [it confidently makes absolute garbage](https://opal.google/edit/1k6P7domgII6AZ6edCprG34Bn9v0dh25e). Beautiful but completely nonfunctional, inspiring for what *could be* possible though.