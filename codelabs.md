summary: Build an autonomous AI PM Architect using Google Workspace MCP in Google Antigravity
id: workspace-mcp-antigravity
categories: Google Workspace, AI, Antigravity, MCP
tags: workspace, mcp, antigravity, gemini, productivity, project-management
status: Published
authors: Workshop Facilitator

# Codelabs Session: Workspace MCP in Antigravity

## Overview & Prerequisites
Duration: 5

Let's be honest: being a Project Manager—or anyone suddenly told *"Hey, can you quickly lead this new initiative?"*—usually means drowning in 14 open browser tabs. You copy bullet points from chat, paste them into a Doc, manually build a RACI table in Sheets, copy-paste that into Slides, and then spend 20 minutes writing a "Please find attached" email.

In this hands-on codelab, you will turn **Google Antigravity** into your personal **AI PM Architect** powered by the **Model Context Protocol (MCP)**. 

Instead of acting as the human glue between your Workspace apps, you will connect Antigravity directly to **Google Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks**. We'll start with quick, step-by-step wins and end with the ultimate dream: **receiving a chaotic last-minute message from "The Boss" and watching Antigravity build an entire organized project folder in Google Drive while you sip your coffee.**

### What You'll Build
* **3-Minute Workspace Hookup:** Connect Antigravity to your Google Workspace apps with zero terminal commands or JSON config files.
* **Lab 1 — From Napkin Sketch to Project Charter:** Turn three messy bullet points into an executive-ready **Google Doc**.
* **Lab 2 — The "Who's Doing What?" Control Sheet:** Generate a 3-tab **Google Sheet** (RACI Matrix, Risk Register, 8-Week Schedule) and push Week 1 deadlines straight to **Google Tasks**.
* **Lab 3 — The Friday Afternoon Kickoff Package:** Auto-generate a 5-slide **Google Slides** deck and a ready-to-send **Gmail** draft with all links attached.
* **Lab 4 — Full Agentic Mode ("The Boss Just Pinged You"):** Give Antigravity **one** realistic executive prompt and watch it autonomously create a Google Drive folder, populate Docs/Sheets/Slides inside it, book your kickoff meeting on Calendar, and draft the team rollout email.

### What You Need
* **Google Antigravity** installed (latest version with the `+` MCP quick-connect UI).
* A **Google Workspace** or personal **Google account**.
* An empty local folder opened in Antigravity (e.g., `pm-architect-lab`).

---

## Quick Setup: Connect Workspace MCP
Duration: 5

Remember when connecting AI to Google Workspace meant creating a Google Cloud Project, configuring OAuth consent screens, downloading `credentials.json`, and praying you didn't break a Python environment? **Forget all of that.** With the new Antigravity MCP Store, setup takes less time than making instant noodles.

1. Open **Google Antigravity** and open an empty local folder (`File > Open Folder...` -> create/select `pm-architect-lab`).
2. Open the Agent panel and go to **Customizations > MCP Servers** (or click `...` at the top of the Agent panel > **MCP Servers**).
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

### Vibe Check (Verification)
Run this quick prompt in the Antigravity Agent chat to make sure your new AI coworker is clocked in and ready:

```text
List all Google Workspace MCP tools currently active in this session.
```

Once Antigravity confirms it can see Drive, Docs, Sheets, Slides, Gmail, Calendar, and Tasks, you are ready to roll!

---

## Lab 1: From Napkin Sketch to Project Charter
Duration: 10

### The Relatable Scenario
It's Tuesday morning. Leadership just decided that the company needs a **Customer Self-Service Portal** by next quarter so your support team stops answering *"How do I reset my password?"* 400 times a week. All they gave you was a 3-line message on chat. Before anyone takes this project seriously, you need a proper **Project Charter** in Google Docs.

### Step 1: Drop the Messy Notes Locally
Ask Antigravity to save those raw chat notes into your local folder so everyone in the room starts with the exact same baseline:

```text
Create a file called project_brief.txt in my local folder with these notes: Launch a company-wide Customer Self-Service Portal in 8 weeks. Budget is $15,000. Goal is to cut basic support tickets by 30%. Stakeholders: Sarah (Product Lead), David (IT & Security), Maya (Customer Support), and Alex (Operations).
```

### Step 2: Turn It Into a Polished Project Charter
Now tell Antigravity to read that local file and turn those three sentences into a structured Google Doc that looks like you spent all morning writing it:

```text
Read project_brief.txt in my local folder. Create a formal Google Doc titled "Project Charter - Customer Self-Service Portal" containing:
1. Executive Summary & Business Case (why we are building this and expected ROI)
2. Objectives & Key Results (OKRs) (1 primary objective and 3 measurable key results)
3. Project Scope (clear bullet points for In-Scope vs. Out-of-Scope so we avoid scope creep)
4. Budget & Stakeholder Directory (a clean table listing name, department, and role)

Format it with clean headings and return the direct link to the Google Doc when finished.
```

### Checkpoint
Click the link Antigravity gives you. Boom—a clean, structured **Project Charter** sitting in your Google Drive, ready for leadership review.

---

## Lab 2: The "Who's Doing What?" Control Sheet & Tasks
Duration: 15

### The Relatable Scenario
Everyone loves a good Project Charter, right up until the first status meeting when someone says, *"Wait, I thought David was handling security sign-off?"* and *"When is this actually due?"* 

To keep the project from turning into finger-pointing chaos, you need a single **PM Control Sheet** in Google Sheets with a **RACI Matrix**, a **Risk Register**, and an **8-Week Schedule**—plus immediate action items pushed to your **Google Tasks** so Week 1 doesn't slip.

### Step 1: Build the 3-Tab PM Tracker
Run this prompt so Antigravity reads your Charter Doc and builds the operational spreadsheet automatically:

```text
Read the "Project Charter - Customer Self-Service Portal" Google Doc we just created. Based on its scope and stakeholders, create a new Google Sheet titled "PM Tracker - Customer Self-Service Portal" with three formatted tabs:

1. Tab 1 (RACI Matrix): List 8 concrete project deliverables as rows, and use Sarah, David, Maya, and Alex as columns. Assign R, A, C, or I for each cell so every deliverable has exactly one Accountable (A) owner.
2. Tab 2 (Risk Register): Identify 5 realistic project risks (covering security approval delays, help-center content migration bottlenecks, and low customer adoption). Include columns for Risk ID, Risk Description, Probability (High/Med/Low), Impact (High/Med/Low), Mitigation Strategy, and Risk Owner.
3. Tab 3 (8-Week Schedule): Break the project into 10 sequential milestones across Week 1 to Week 8 with columns for Phase, Milestone, Owner, Start Week, End Week, and Status (set Week 1 items to "In Progress" and the rest to "Not Started").
```

### Step 2: Push Week 1 Deadlines to Google Tasks
A spreadsheet is great, but nobody checks a spreadsheet at 9:00 AM unless it's in their to-do list. Let's sync Week 1 straight to Google Tasks:

```text
Read the "8-Week Schedule" tab from "PM Tracker - Customer Self-Service Portal". For every milestone starting in Week 1, create a corresponding item in my Google Tasks list with the owner's name in the title and due dates spread across the next 7 days.
```

### Checkpoint
1. Open **PM Tracker - Customer Self-Service Portal** in Google Sheets and click through the three tabs (`RACI Matrix`, `Risk Register`, `8-Week Schedule`).
2. Pop open the **Google Tasks** sidebar in Gmail or Calendar—your Week 1 action items are already queued up with deadlines.

---

## Lab 3: The Friday Afternoon Kickoff Package
Duration: 10

### The Relatable Scenario
It's Friday at 4:00 PM. Your Charter and Tracker are done, and you want to send a crisp kickoff deck and alignment email to Sarah, David, Maya, and Alex before logging off for the weekend—without spending another hour resizing text boxes in Google Slides or hunting down three different sharing URLs.

### Step 1: Generate the Kickoff Slides & Gmail Draft
```text
Using our "Project Charter - Customer Self-Service Portal" Google Doc and "PM Tracker - Customer Self-Service Portal" Google Sheet:

1. Create a 5-slide Google Slides presentation titled "Kickoff - Customer Self-Service Portal" with:
   - Slide 1: Title Slide & Vision Statement
   - Slide 2: Business Problem, Budget ($15K), and 30% Ticket Reduction Goal
   - Slide 3: Team Roles & Key RACI Responsibilities
   - Slide 4: 8-Week Delivery Roadmap (Weeks 1–2, 3–5, 6–8)
   - Slide 5: Top 3 Project Risks & Immediate Week 1 Actions

2. Create a draft email in Gmail (do not send) addressed to Sarah, David, Maya, and Alex with the subject "Project Kickoff: Customer Self-Service Portal (Action Required)". Summarize the project goals, list each stakeholder's primary deliverable so nobody misses their action items, and include clickable links to the Project Charter Doc, PM Tracker Sheet, and Kickoff Slides.
```

### Checkpoint
Open **Google Slides** to admire your 5-slide kickoff deck, and open **Gmail > Drafts** to review your ready-to-send email complete with all three clickable Workspace links. *(Notice we asked Antigravity to **draft, not send**—because human-in-the-loop keeps your career safe!)*

---

## Lab 4: Full Agentic Mode — "The Boss Just Pinged You"
Duration: 17

### The Finale: True End-to-End Agentic Orchestration
Up to now, you've guided Antigravity one deliverable at a time. Now let's test what happens when **real life hits**: your Product Owner / Director drops a high-priority initiative in your lap and says:

> *"Hey! Board just approved the Q3 AI Employee Onboarding Assistant. Can you spin up the full project folder, charter, RACI, timeline, kickoff deck, calendar invite, and team email by end of day? Thanks!"*

Instead of panicking, you're going to hand **one comprehensive directive** to Antigravity and watch its agentic reasoning kick in—creating a neat folder in Google Drive first, placing every generated Doc, Sheet, and Slide **inside that exact folder**, finding a free slot on your Calendar, adding Week 1 tasks, and drafting the executive handover email.

### Step 1: Fire Off the Autonomous Prompt
Copy and paste this entire prompt into Antigravity, sit back, and watch the tool calls chain together:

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
   - Risk & Compliance Log (5 risks, specifically including employee data privacy/PDPA review and AI hallucination guardrails, with mitigation plans)
   - 6-Week Sprint Plan (12 tasks across Weeks 1–6 with owners, deliverables, and status)
4. Inside that exact folder, create a 5-slide Google Slides deck titled "03 - Executive Kickoff Deck" summarizing the business case, timeline, team ownership, and top risks.
5. Schedule Kickoff & Actions: Check my Google Calendar for tomorrow and create a 45-minute calendar invite titled "Kickoff: AI Onboarding Assistant" during my first open afternoon slot, and add all Week 1 tasks from the tracker into Google Tasks.
6. Executive Handover Email: Draft (do not send) an email in Gmail to Rina, Budi, Clara, and Dimas containing a crisp executive briefing, each person's Week 1 deliverable, the proposed kickoff meeting time, and direct links to the Google Drive folder and all three documents inside it.

When complete, give me a final status summary with clickable links to the Drive folder and every created asset.
```

### Step 2: Inspect Your Neatly Organized Workspace
1. Click the **Google Drive folder link** returned by Antigravity. Look how clean that is: `01 - Project Charter`, `02 - Master Project Tracker`, and `03 - Executive Kickoff Deck` are all filed inside `PMO - Q3 AI Employee Onboarding Assistant`—zero Drive clutter!
2. Check **Google Calendar** for tomorrow afternoon to see your newly booked 45-minute kickoff slot.
3. Open **Google Tasks** and **Gmail > Drafts** to verify that your action items and executive email with all four live links are ready to go.

---

## Cleanup & Wrap-Up
Duration: 3

Before heading out, let's tidy up your test files so your real Workspace stays spotless:

1. **Google Drive:** Move the `PMO - Q3 AI Employee Onboarding Assistant` folder and the three standalone files from Labs 1–3 (`Project Charter - Customer Self-Service Portal`, `PM Tracker - Customer Self-Service Portal`, and `Kickoff - Customer Self-Service Portal`) to Trash.
2. **Calendar, Tasks & Gmail:** Delete the test kickoff meeting on tomorrow's calendar, check off/delete the generated test tasks, and discard the two test drafts in Gmail.
3. **Antigravity MCP Settings:** If you are on a shared or demo machine, open **Customizations > MCP Servers** in Antigravity and sign out or remove the connected Google Workspace MCP servers.

### 🎉 You Did It!
You just turned **Google Antigravity** into an autonomous **AI PM Architect**—bridging local context and live Google Workspace apps to eliminate hours of repetitive project busywork. Now go reclaim your afternoon!