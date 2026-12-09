# Codelabs Session: Workspace MCP in Antigravity

Hands-on 60-minute workshop guide demonstrating how to turn **Google Antigravity** into an autonomous **AI PM Architect** using **Google Workspace MCP** (Model Context Protocol).

Attendees learn how to connect Antigravity to Google Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks in under 3 minutes—progressing from single-artifact generation to a fully autonomous end-to-end project setup neatly filed inside a Google Drive folder.

---

## 🕒 60-Minute Session Run-of-Show

| Time | Module | Business Outcome |
| :--- | :--- | :--- |
| **00–05 min** | **Quick Setup** | Connect Google Workspace MCP servers via Antigravity's `+` quick-add UI and authenticate. |
| **05–15 min** | **Lab 1: Brief to Project Charter** | Convert a rough local project brief into a structured Project Charter & OKRs in Google Docs. |
| **15–30 min** | **Lab 2: The PM Control Sheet** | Build a 3-tab Google Sheet (RACI Matrix, Risk Register, 8-Week Schedule) + sync to Google Tasks. |
| **30–40 min** | **Lab 3: Kickoff Deck & Email** | Generate a 5-slide kickoff presentation in Google Slides + draft the kickoff email in Gmail. |
| **40–57 min** | **Lab 4: Autonomous PM Architect** | **End-to-End Finale:** One "Product Owner" prompt → Dedicated Drive folder + Docs + Sheets + Slides + Calendar + Tasks + Gmail. |
| **57–60 min** | **Wrap-Up & Cleanup** | Review agentic tool chaining and clean up test Drive folders/drafts. |

---

## 📂 Repository Contents

* [`codelabs.md`](./codelabs.md) — Full step-by-step codelab guide formatted for Google Codelabs / `claat` or direct Markdown viewing.

---

## 🚀 Quick Start for Presenters & Attendees

### Prerequisites
1. **Google Antigravity** (latest version featuring built-in `+` MCP Server quick-connect).
2. A **Google Workspace** or personal **Google account**.
3. An empty local working directory opened in Antigravity (e.g., `pm-architect-lab`).

### Connecting Google Workspace MCP (3 Mins)
1. Open **Antigravity** and navigate to **Customizations > MCP Servers** (or click `...` in the Agent panel > **MCP Servers**).
2. Click **Add MCP Server (`+`)**.
3. Add **Google Drive, Google Docs, Google Sheets, Google Slides, Gmail, Google Calendar, and Google Tasks**.
4. Click **Authenticate** on each connector and complete the Google OAuth sign-in in your browser.

---

## 💡 Facilitator Tips
* **Emphasize Safety & Human-in-the-Loop:** All email prompts explicitly instruct Antigravity to **create a draft (do not send)** so business users see how AI prepares executive communications safely without accidental external sends.
* **Highlight Cross-App Context:** In Lab 4, point out to the audience how Antigravity captures the newly created Google Drive `folderId` first, passes it into the creation calls for Docs, Sheets, and Slides, and embeds all four live URLs into the final Gmail draft.
* **Codelab Export:** If you use Google's `claat` CLI tool to render Codelabs HTML, you can compile `codelabs.md` directly via `claat export codelabs.md`.
