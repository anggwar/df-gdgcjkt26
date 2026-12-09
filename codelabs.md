summary: Build an autonomous AI PM Architect using Google Workspace MCP in Google Antigravity
id: workspace-mcp-antigravity
categories: Google Workspace, AI, Antigravity, MCP
tags: workspace, mcp, antigravity, gemini, productivity, project-management
status: Published
authors: Workshop Facilitator

# Codelabs Session: Workspace MCP in Antigravity

## Overview & Prerequisites
Duration: 5

In this hands-on codelab, you will transform **Google Antigravity** into an autonomous **AI PM Architect** powered by the **Model Context Protocol (MCP)**. 

Instead of manually copying and pasting information across browser tabs, you will connect Antigravity directly to your Google Workspace apps (**Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks**). You will start by generating individual project artifacts step-by-step and finish with a **fully autonomous end-to-end agentic workflow** where a single directive from a Product Owner produces a complete, organized project folder in Google Drive.

### What You'll Learn
* How to connect Google Workspace MCP servers inside Google Antigravity in under 3 minutes.
* How to generate structured Project Charters in **Google Docs** from rough local notes.
* How to build multi-tab project trackers (RACI, Risk Register, Timeline) in **Google Sheets** and sync deadlines to **Google Tasks**.
* How to generate stakeholder presentations in **Google Slides** and executive handover emails in **Gmail**.
* How to orchestrate a multi-app, end-to-end autonomous agent workflow neatly organized inside a dedicated **Google Drive** folder.

### Prerequisites
* **Google Antigravity** installed (latest version with the `+` MCP quick-connect UI).
* A **Google Workspace** or personal **Google account**.
* An empty local folder opened in Antigravity (e.g., `pm-architect-lab`).

---

## Quick Setup: Connect Workspace MCP
Duration: 5

With the latest version of Google Antigravity, connecting to Google Workspace no longer requires manual OAuth JSON files or terminal setup.

1. Open **Google Antigravity** and open an empty local folder (`File > Open Folder...` -> create/select `pm-architect-lab`).
2. Open the Agent panel and navigate to **Customizations > MCP Servers** (or click `...` at the top of the Agent panel > **MCP Servers**).
3. Click **Add MCP Server (`+`)**.
4. Search for and add the core Google Workspace connectors:
   * **Google Drive**
   * **Google Docs**
   * **Google Sheets**
   * **Google Slides**
   * **Gmail**
   * **Google Calendar**
   * **Google Tasks**
5. Click **Authenticate** on each connector and complete the Google sign-in flow in your browser.

### Verification Check
Run the following prompt in the Antigravity Agent chat to confirm your Workspace MCP tools are live:

```text
List all Google Workspace MCP tools currently active in this session.
```

Confirm that Antigravity lists active tools across Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks before moving to Lab 1.

---

## Lab 1: Messy Brief to Project Charter
Duration: 10

### Business Scenario
Leadership asks you to launch a new initiative next quarter, and all you have are three rough bullet points from a chat message. You need a formal **Project Charter** in Google Docs before assembling your team.

### Step 1: Seed the Local Project Brief
Ask Antigravity to create a sample brief file in your local folder so everyone starts with the same baseline context:

```text
Create a file called project_brief.txt in my local folder with these notes: Launch a company-wide Customer Self-Service Portal in 8 weeks. Budget is $15,000. Goal is to cut basic support tickets by 30%. Stakeholders: Sarah (Product Lead), David (IT & Security), Maya (Customer Support), and Alex (Operations).
```

### Step 2: Generate the Charter in Google Docs
Now instruct Antigravity to read your local file and create a formatted Google Doc:

```text
Read project_brief.txt in my local folder. Create a formal Google Doc titled "Project Charter - Customer Self-Service Portal" containing:
1. Executive Summary & Business Case (why we are building this and expected ROI)
2. Objectives & Key Results (OKRs) (1 primary objective and 3 measurable key results)
3. Project Scope (clear bullet points for In-Scope vs. Out-of-Scope)
4. Budget & Stakeholder Directory (table listing name, department, and role)

Format with clean headings and return the direct link to the Google Doc when finished.
```

### Checkpoint
Click the returned link in the chat to verify that **Project Charter - Customer Self-Service Portal** is live and cleanly formatted in your Google Drive.

---

## Lab 2: Build the PM Control Sheet & Tasks
Duration: 15

### Business Scenario
A charter sets the vision, but a PM needs operational control. You need a single multi-tab spreadsheet covering **who owns what (RACI)**, **what could go wrong (Risks)**, and **when milestones happen (Schedule)**—plus immediate action items pushed to your personal task list.

### Step 1: Create the 3-Tab PM Tracker in Google Sheets
Run this prompt to have Antigravity read your Charter Doc and generate a structured Google Sheet:

```text
Read the "Project Charter - Customer Self-Service Portal" Google Doc we just created. Based on its scope and stakeholders, create a new Google Sheet titled "PM Tracker - Customer Self-Service Portal" with three formatted tabs:

1. Tab 1 (RACI Matrix): List 8 concrete project deliverables as rows, and use Sarah, David, Maya, and Alex as columns. Assign R, A, C, or I for each cell so every deliverable has exactly one Accountable (A) owner.
2. Tab 2 (Risk Register): Identify 5 realistic project risks (covering security approval delays, content migration bottlenecks, and low customer adoption). Include columns for Risk ID, Risk Description, Probability (High/Med/Low), Impact (High/Med/Low), Mitigation Strategy, and Risk Owner.
3. Tab 3 (8-Week Schedule): Break the project into 10 sequential milestones across Week 1 to Week 8 with columns for Phase, Milestone, Owner, Start Week, End Week, and Status (set Week 1 items to "In Progress" and the rest to "Not Started").
```

### Step 2: Sync Week 1 Deliverables to Google Tasks
```text
Read the "8-Week Schedule" tab from "PM Tracker - Customer Self-Service Portal". For every milestone starting in Week 1, create a corresponding item in my Google Tasks list with the owner's name in the title and due dates set across the next 7 days.
```

### Checkpoint
1. Open the **PM Tracker - Customer Self-Service Portal** Google Sheet and click through all three tabs (`RACI Matrix`, `Risk Register`, `8-Week Schedule`).
2. Open the **Google Tasks** side panel in Gmail or Calendar to confirm your Week 1 milestones appear with due dates.

---

## Lab 3: Stakeholder Kickoff Deck & Email Draft
Duration: 10

### Business Scenario
Your Charter and PM Tracker are ready. Now you need to align leadership and your core team for project kickoff without spending an hour copying tables into slides and emails.

### Step 1: Generate Kickoff Slides & Handover Email
```text
Using our "Project Charter - Customer Self-Service Portal" Google Doc and "PM Tracker - Customer Self-Service Portal" Google Sheet:

1. Create a 5-slide Google Slides presentation titled "Kickoff - Customer Self-Service Portal" with:
   - Slide 1: Title Slide & Vision Statement
   - Slide 2: Business Problem, Budget ($15K), and 30% Ticket Reduction Goal
   - Slide 3: Team Roles & Key RACI Responsibilities
   - Slide 4: 8-Week Delivery Roadmap (Weeks 1–2, 3–5, 6–8)
   - Slide 5: Top 3 Project Risks & Immediate Week 1 Actions

2. Create a draft email in Gmail (do not send) addressed to Sarah, David, Maya, and Alex with the subject "Project Kickoff: Customer Self-Service Portal (Action Required)". Summarize the project goals, list each stakeholder's primary deliverable, and include clickable links to the Project Charter Doc, PM Tracker Sheet, and Kickoff Slides.
```

### Checkpoint
Open **Google Slides** to inspect your 5-slide deck, and open **Gmail > Drafts** to verify the kickoff email contains working links to all three Workspace files.

---

## Lab 4: Full Agentic Mode — The Product Owner's Request
Duration: 17

### The Finale: End-to-End Autonomous Execution
Now that you have seen individual MCP tools in action, step back and act like a **Product Owner or Director** handing off a brand-new strategic initiative to a Senior PM. 

You will give Antigravity **one comprehensive prompt** and watch it autonomously plan, create a dedicated folder in Google Drive, generate all project artifacts inside that folder, find an open slot on your calendar, schedule tasks, and prepare the executive rollout email—without manual intervention.

### Step 1: Run the Autonomous End-to-End Prompt
Copy and paste this entire prompt into Antigravity:

```text
Act as my Senior PM Architect. Leadership just approved a new strategic initiative, and I need you to set up the entire project workspace end-to-end without asking me for intermediate steps.

Project Context:
- Project Name: Q3 AI Employee Onboarding Assistant
- Objective: Reduce new-hire HR & IT onboarding time from 14 days to 3 days using an internal knowledge bot.
- Timeline & Budget: 6 weeks | $25,000 budget.
- Core Team: Rina (HR Lead), Budi (IT Infrastructure), Clara (Internal Comms), and Dimas (Legal & Compliance).

Execute the following end-to-end workflow:
1. Create a dedicated Google Drive folder named "PMO - Q3 AI Employee Onboarding Assistant".
2. Inside that exact folder, create a Google Doc titled "01 - Project Charter: AI Onboarding Assistant" with an Executive Summary, 3 SMART OKRs, In-Scope/Out-of-Scope lists, and Budget breakdown.
3. Inside that exact folder, create a Google Sheet titled "02 - Master Project Tracker" with three tabs:
   - RACI (mapping 8 key deliverables across Rina, Budi, Clara, and Dimas)
   - Risk & Compliance Log (5 risks, specifically including data privacy/PDPA review and hallucination guardrails, with mitigation plans)
   - 6-Week Sprint Plan (12 tasks across Weeks 1–6 with owners, deliverables, and status)
4. Inside that exact folder, create a 5-slide Google Slides deck titled "03 - Executive Kickoff Deck" summarizing the business case, timeline, team ownership, and top risks.
5. Schedule Kickoff & Actions: Check my Google Calendar for tomorrow and create a 45-minute calendar invite titled "Kickoff: AI Onboarding Assistant" during my first open afternoon slot, and add all Week 1 tasks from the tracker into Google Tasks.
6. Executive Handover Email: Draft (do not send) an email in Gmail to Rina, Budi, Clara, and Dimas containing a crisp executive briefing, each person's Week 1 deliverable, the proposed kickoff meeting time, and direct links to the Google Drive folder and all three documents inside it.

When complete, give me a final status summary with clickable links to the Drive folder and every created asset.
```

### Step 2: Inspect the Agentic Output
1. Click the **Google Drive folder link** returned by Antigravity and verify that `01 - Project Charter`, `02 - Master Project Tracker`, and `03 - Executive Kickoff Deck` are neatly filed inside `PMO - Q3 AI Employee Onboarding Assistant`.
2. Open **Google Calendar** for tomorrow afternoon to see the scheduled kickoff meeting.
3. Open **Google Tasks** and **Gmail > Drafts** to review the generated tasks and executive handover email.

---

## Cleanup & Wrap-Up
Duration: 3

To keep your Google Workspace account tidy after the workshop:

1. **Google Drive:** Move the `PMO - Q3 AI Employee Onboarding Assistant` folder and the three standalone files from Labs 1–3 (`Project Charter - Customer Self-Service Portal`, `PM Tracker - Customer Self-Service Portal`, and `Kickoff - Customer Self-Service Portal`) to Trash.
2. **Calendar, Tasks & Gmail:** Delete the test kickoff meeting on tomorrow's calendar, clear the generated test tasks, and discard the two test drafts in Gmail.
3. **Antigravity MCP Settings:** If you are using a shared or demo computer, open **Customizations > MCP Servers** in Antigravity and sign out or remove the connected Google Workspace MCP servers.

### Congratulations!
You have built a multi-app **AI PM Architect** using Google Workspace MCP and Google Antigravity—turning high-level business directives into structured, cross-linked Workspace deliverables in minutes.
