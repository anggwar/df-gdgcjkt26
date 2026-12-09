# Codelabs Session: Workspace MCP in Antigravity

Hands-on 60-minute workshop showing business leaders, PMs, and operators how to turn **Google Antigravity** into an autonomous **AI PM Architect** using **Google Workspace MCP** (Model Context Protocol).

Instead of acting as the human copy-paste bridge between browser tabs, attendees connect Antigravity to **Google Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks** in under 3 minutes—progressing from a messy 3-line project brief to a fully autonomous end-to-end project launch neatly filed inside a Google Drive folder.

## 🕒 60-Minute Session Run-of-Show

| Time | Module | What Happens |
| :--- | :--- | :--- |
| **00–05 min** | **Quick Setup** | Click `+` in Antigravity MCP Servers, connect Google Workspace apps, and sign in. No JSON config files or terminal setup required! |
| **05–15 min** | **Lab 1: Napkin Sketch to Project Charter** | Turn a chaotic 3-line chat note into a polished **Google Doc** Project Charter with OKRs, scope boundaries, and stakeholder table. |
| **15–30 min** | **Lab 2: The "Who's Doing What?" Sheet** | Generate a 3-tab **Google Sheet** (RACI Matrix, Risk Register, 8-Week Schedule) and push Week 1 deadlines straight to **Google Tasks**. |
| **30–40 min** | **Lab 3: Friday Kickoff Package** | Auto-generate a 5-slide **Google Slides** deck + draft a **Gmail** kickoff email with all clickable Workspace links attached. |
| **40–57 min** | **Lab 4: Full Agentic Mode ("The Boss Ping")** | **End-to-End Finale:** One executive prompt → Dedicated **Google Drive folder** + Docs + Sheets + Slides + **Calendar** invite + **Tasks** + **Gmail** draft. |
| **57–60 min** | **Wrap-Up & Cleanup** | Review multi-tool agentic chaining and clean up test Drive folders and drafts. |

## 📂 Repository Contents

* [`codelabs.md`](./codelabs.md) — Full step-by-step codelab guide formatted for Google Codelabs (`claat`) or direct GitHub Markdown reading.
* [`Readme.md`](./Readme.md) — Session overview, run-of-show, and facilitator guide.

## 🚀 Quick Start for Attendees

### Prerequisites
1. **Google Antigravity** (latest version featuring built-in `+` MCP Server quick-connect).
2. A **Google Workspace** or personal **Google account**.
3. An empty local working folder opened in Antigravity (e.g., `pm-architect-lab`).

### Connecting Google Workspace MCP (3 Mins)
1. Open **Antigravity** and navigate to **Customizations > MCP Servers** (or click `...` in the Agent panel > **MCP Servers**).
2. Click **Add MCP Server (`+`)**.
3. Add **Google Drive, Google Docs, Google Sheets, Google Slides, Gmail, Google Calendar, and Google Tasks**.
4. Click **Authenticate** on each connector and complete the Google sign-in flow in your browser.

## 💡 Facilitator Tips

* **Highlight the "3-Minute Setup" Shift:** Emphasize to attendees that they no longer need GCP OAuth client secrets or local MCP server installations—clicking `+` and signing in unlocks full Workspace orchestration immediately.
* **Human-in-the-Loop Safety:** All email prompts explicitly tell Antigravity to **create a draft (do not send)** so business audiences feel confident letting the agent prepare external communications without accidental sends.
* **Watch the Tool Chain in Lab 4:** Point out how Antigravity creates the Google Drive folder first, captures the `folderId`, places the Doc, Sheet, and Slides deck *inside* that folder, checks tomorrow's Calendar for an open slot, and links all four assets in the final Gmail draft.
* **Optional `claat` Export:** If rendering via Google Codelabs CLI (`claat`), run `claat export codelabs.md`.