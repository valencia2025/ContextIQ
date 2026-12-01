# ContextIQ

ContextIQ is a prototype developed for Brampton AI Innovator Challenge 3B. Users submit a question or topic, optionally with public source URLs, and the system produces a short video draft for a coordinator to review. Job Site Scout addresses Brampton-area crews, and Starter addresses prospective owner-operators considering their first dump truck.

No content is published automatically. Each draft remains in a local review record until a person approves, edits, or rejects it.

## Live First-Time Buyer Demo

The submission form accepts a question or topic and optional public source URLs. Without URLs, the application generates a deterministic demo review that requires no API key. With URLs, it sends 1 to 8 buyer questions and 1 to 5 public HTML article links to the live Starter path. The backend retrieves those pages at submission time, extracts short passages relevant to the questions, and asks the configured model to draft an answer, a video script, a caption, and a storyboard. The review screen displays supporting evidence beside each claim and provides a copyable Higgsfield video prompt for each draft.

To enable linked-source generation, add `OPENAI_API_KEY` to the backend `.env` file and restart the server. The key is never sent to the browser. A ChatGPT subscription does not include API access, so a separate API account is required.

For a reliable presentation, use the question "What should I check before becoming an Ontario owner-operator?" with the Ontario CVOR URL defined in `config/sources.json`. If the live page cannot be retrieved, the application states that it is using the preloaded snapshot for that known URL. Other pages must be public, readable HTML. Some sites block automated access or depend on browser-only JavaScript; in those cases, the application reports an error rather than presenting content it did not read. Forum questions are pasted in by the team rather than scraped. URLs supplied for answers are not automatically treated as credible.

The workflow graphic illustrates research and content orchestration. This prototype does not render video or publish to social platforms.

## Hosting the Interactive Demo

GitHub Pages serves static files only. The review queue, sample submissions, editing, and source intake all depend on the Node API, so the application must be hosted as a web service. To host the working demo, connect the GitHub repository to a Render Web Service using the included `render.yaml` Blueprint. Render builds the Vite frontend and runs the Node server at a single public URL. If Render will deploy `main`, merge the latest `live-starter-demo` branch into `main` first.

In the Render dashboard, select **New > Blueprint**, connect the repository, and choose the branch containing `render.yaml`. Review the Free plan before creating the service. The Blueprint sets Node 22.16, builds with `npm ci && npm run build`, and starts with `npm start`. The server binds to `0.0.0.0` (supplied through `HOST` in `render.yaml`), and Render provides the `PORT` value.

This configuration intentionally omits an API key. The no-key demo functions as delivered. To enable linked-source generation, add `OPENAI_API_KEY` privately in the Render dashboard. Do not commit a `.env` file or place a key in browser code. Before exposing a key-backed service to visitors, implement access controls and spending limits.

On the Free plan, the service sleeps after a period of inactivity, and local JSON review records may be lost after a restart or redeployment. Use only public or fictional submissions. For durable shared records, replace the JSON store with a persistent database or attach a paid persistent disk.

## Running Locally

Install Node.js 22.16 or later, then run the following commands from the project directory. On Windows PowerShell, use `npm.cmd` if your execution policy blocks `npm.ps1`.

```sh
npm ci
npm run build
npm start
```

Open [ContextIQ](http://127.0.0.1:4173). The default mode uses deterministic sample outputs and requires no API key. Edits and decisions are saved as JSON in `local-data/`. Locally, the server listens on the loopback address unless `HOST` is set.

## Demo Walkthrough

Select a sample and click **Create review**.

| Sample | Expected result |
| --- | --- |
| Brampton job-site news | Job Site Scout builds a pre-dispatch briefing from public map guidance. The news scenario is fictional. |
| First truck | Starter provides a prospective owner-operator with a buying checklist and links to the Ontario CVOR guidance. |
| Outside scope | The submission is set aside, and the reason is displayed. |
| Both personas | The coordinator can compare a crew dispatch briefing with a first-time owner's haul-planning angle. |
| Unsupported claim | The seeded "48 hours" statement appears without evidence and blocks approval. Remove it from the script and save to rerun the checks. |
| Approve locally | Approve a clean draft, then reload the queue to confirm its saved status. The workflow ends at the local review record. |

For a URL demo, submit the City of Brampton Construction Projects URL listed in `config/sources.json`. For pasted text, use a public or fictional summary of a Brampton road project. Never enter real customer or contact data.

To verify the installation, run:

```sh
npm run check
npm run build
npm run verify
```

The verification command exercises the local HTTP API and tests routing, citations, editing, rejection, blocked approval, local persistence, and URL and pasted-text handling.

## Configuration

| Setting | Default and behavior |
| --- | --- |
| `OPENAI_API_KEY` | When unset, the application runs in demo mode. When set, the backend sends submissions, relevant sources, and persona configuration to OpenAI for routing and drafting. |
| `OPENAI_MODEL` | `gpt-4.1-mini`. Select a model that supports Chat Completions JSON mode. |
| `PORT` | `4173`. The service binds to `127.0.0.1`. |

To set an API key or override the port, copy `.env.example` to `.env`. Restart the server after changing environment settings or JSON configuration. In either mode, submissions should remain public or fictional.

The configuration files serve the following purposes:

- **`config/brand.json`** defines the working name, shared editorial voice, and brand rules. Until the guidebook is available, "Field Desk" is used as an assumed internal workspace name, and the voice is plainspoken and practical.
- **`config/personas.json`** defines audiences, allowed and excluded topics, voice rules, and demo routing signals. The demo covers Brampton for Job Site Scout and Ontario for Starter.
- **`config/sources.json`** contains public evidence and a fictional audience question. Each evidence record includes an approved factual sentence and an exact source excerpt. The fictional question can shape the angle of a draft but has no associated URL.

## Limitations

The prototype produces scripts and storyboards for coordinator review. Approved URLs resolve to local records. An unrecognized URL contributes only its path for routing, and the application asks the user to paste the article, since the backend does not fetch it. Pasted articles provide context but require an approved source before they can support a factual claim.

Demo routing is keyword-based, and demo drafts are templates. The backend validates the structure of AI responses and uses a conservative sentence checker to flag unsupported copy. The checker may flag harmless declarative wording and may miss implied claims, fabricated experiences, or out-of-scope language. Source excerpts are point-in-time snapshots, so the coordinator should verify wording, geography, and current source details before approval.

## Next Steps

1. Add optional source intake and credibility evaluation if the team expands beyond manually supplied URLs.
2. Add freshness checks and evidence versioning. Uncertain or conflicting claims should be routed to the coordinator with the competing passages presented side by side for adjudication.
