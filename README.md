# Ishi_linkedin-post-with-feedback

An n8n workflow that reads AI news daily, writes a LinkedIn post in your personal voice, emails it to you for review, and only publishes after you approve — with a feedback loop if you want changes.

> Built under the guidance and mentorship of [Dr. Kanad Basu](https://www.marshall.usc.edu/personnel/kanad-basu), USC Marshall School of Business

---

## What It Does

1. Pulls the latest articles from MIT Technology Review's RSS feed
2. An LLM picks the most technically relevant AI/GenAI article for an audience of practitioners
3. Scrapes the full article content
4. Writes a LinkedIn post from that article
5. Rewrites it to match **your** writing style (you define this once, it stays)
6. Emails you a draft with an approval form
7. If you approve → posts directly to LinkedIn
8. If you request changes → LLM applies your edits and loops back for re-approval

You stay in control. Nothing gets published without your explicit sign-off.

---

## Architecture

```
[ Manual / Scheduled Trigger ]
        │
        ▼
[ Writing Style ] ──► [ RSS Feed ] ──► [ Filter Fields ] ──► [ Aggregate ]
                                                                    │
                                                                    ▼
                                                        [ LLM: Pick best article ]
                                                        (gpt-4o-mini)
                                                                    │
                                                                    ▼
                                                            [ Split Out ]
                                                                    │
                                                                    ▼
                                                        [ HTTP: Fetch article ]
                                                                    │
                                                                    ▼
                                                        [ HTML: Extract content ]
                                                                    │
                                                                    ▼
                                                        [ LLM: Write post ]
                                                        (gpt-4o-mini)
                                                                    │
                                                                    ▼
                                                        [ LLM: Match your style ]
                                                        (gpt-4o)
                                                                    │
                                                                    ▼
                                                        [ Gmail: Send for approval ]
                                                                    │
                                              ┌─────────────────────┴──────────────────────┐
                                          Approved                                    Changes requested
                                              │                                             │
                                              ▼                                             ▼
                                     [ Post to LinkedIn ]                     [ LLM: Apply feedback ]
                                                                              (gpt-4o)
                                                                                            │
                                                                                            ▼
                                                                              [ Back to approval email ]
```

---

## Key Design: Human-in-the-Loop

The approval step is not optional. Before anything goes live, Gmail sends you a form with:

- A dropdown: **Approve** or **Request changes**
- A text area for change requests

If you approve, it posts immediately. If you request changes, GPT-4o applies them and the updated post comes back to your inbox for another round. The loop continues until you approve.

---

## Setup

### Prerequisites

- n8n (self-hosted or cloud)
- OpenAI API key
- Gmail account connected via OAuth2
- LinkedIn account connected via OAuth2

### Step 1 — Import the workflow

Copy `workflow.json` and import it into n8n via **Workflows → Import from file**.

### Step 2 — Set your writing style

Open the `Writing style` node. Replace the example text in the `your_style` field with a post you've written before that represents how you sound on LinkedIn. One good example is enough — the more authentic, the better.

### Step 3 — Add credentials

In n8n Credentials, set up:

- **OpenAI** — used by GPT-4o-mini (article selection, first draft) and GPT-4o (style rewrite, edits)
- **Gmail OAuth2** — for sending approval emails
- **LinkedIn OAuth2** — for posting

Assign each credential to the respective node.

### Step 4 — Set your email address

In the `Gmail` node, replace the `sendTo` field with your email:

```
sendTo: your_email@example.com
```

### Step 5 — Set your LinkedIn person ID

In the `LinkedIn` node, update the `person` field with your LinkedIn URN. You can find this in the LinkedIn API dashboard or by using the `/me` endpoint after OAuth authorization.

### Step 6 — Schedule it (optional)

The workflow currently uses a manual trigger. To run it daily, replace the `When clicking 'Test workflow'` node with a **Schedule Trigger** node set to your preferred time.

---

## Customization

**Change the news source** — the RSS feed points to MIT Technology Review. Swap the URL in the `RSS Read` node for any RSS feed you prefer (e.g. The Verge AI, Wired, arXiv, your own curated feed).

**Change the topic focus** — the article selection prompt in `Basic LLM Chain` has a detailed list of preferred topics and topics to avoid. Edit this to match your niche — it works for any domain, not just AI.

**Change the LLM** — GPT-4o-mini handles bulk tasks (article selection, first draft) and GPT-4o handles quality-sensitive ones (style matching, feedback application). You can swap either for Claude, Mistral, or any model with an n8n LangChain node.

**Multiple feedback rounds** — the edit loop already supports this. Each time you request changes, the revised post comes back to your inbox. There is no limit on rounds.

---

## Files in This Repo

```
├── workflow.json       # n8n workflow export (credentials redacted)
├── screenshot.png      # n8n canvas overview
└── README.md
```

### `.env.example`

```
OPENAI_API_KEY=
GMAIL_OAUTH_CLIENT_ID=
GMAIL_OAUTH_CLIENT_SECRET=
LINKEDIN_OAUTH_CLIENT_ID=
LINKEDIN_OAUTH_CLIENT_SECRET=
APPROVAL_EMAIL=your_email@example.com
```

> **Note:** The `workflow.json` contains no real credentials. All OAuth IDs and API keys have been replaced. Add your own after importing.

---

## Limitations

- The workflow reads only the most recent RSS batch each run — it does not track which articles have already been used, so the same article could be selected twice if run on the same day
- Style matching quality depends heavily on how representative your example post is — one strong example works better than a mediocre one

---

## License

MIT — use freely, modify, redistribute. Credit appreciated but not required.
