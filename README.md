<p align="center"><img src="assets/banner.jpg" alt="AI Automation Studio, built in Oracle APEX" width="100%" /></p>

<h1 align="center">AI Automation Studio</h1>
<p align="center"><b>Your business. Your process. Your agent.</b><br/>A framework built in <b>Oracle APEX</b>: business users show a task once, AI builds the agent with them, and they test, approve and run it.<br/>Connect many systems. Use a cloud model or a <b>local LLM inside your own network</b>.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20in-Oracle%20APEX-C74634?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Oracle-Autonomous%20Database-1F3A63?style=for-the-badge" />
  <img src="https://img.shields.io/badge/AI-Agents-7A56C8?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Local-LLM%20ready-0F8B9C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Human-Approval-22885C?style=for-the-badge" />
</p>

<p align="center"><a href="assets/video/ai-automation-studio-detailed.mp4"><b>🎬 Watch the detailed video</b></a> (3½ minutes, voice and subtitles) &nbsp;·&nbsp; <a href="assets/video/ai-automation-studio.mp4"><b>Short version</b></a> (2 minutes, no sound)</p>

<p align="center"><img src="assets/video/ai-automation-studio.gif" alt="AI Automation Studio demo" width="900" /></p>

> This repository is a **showcase**: overview, pictures and video. The source code is not published.
>
> The pictures and the video are **demo screens**, redrawn to show how the application works. The agents, numbers and companies in them are samples.

---

## 💡 The idea

Your people know the work. They know which page to open, what to type and what to check. Until now, they had to explain it to a developer.

With AI Automation Studio, **they show the task once and get their own agent.**

<img src="assets/screenshots/12-before-and-now.jpg" alt="Before: explain and wait. Now: show the task and build the agent yourself" width="860" />

---

## 🏢 Agents for every business team

The studio is not made for one department. If a task can be done step by step in a system, it could be your next agent.

<img src="assets/screenshots/13-ideas-for-teams.jpg" alt="Ideas for agents in six teams" width="860" />

| Team | Ideas to start with |
|---|---|
| **Finance** | Update customer collectors, month-end report |
| **Procurement** | Supplier record check, purchase order follow-up |
| **HR** | New employee setup, leave balance report |
| **Sales** | Customer details update, price list upload |
| **Supply chain** | Late orders check, stock level report |
| **IT** | New user setup, daily system check |

These are ideas, not ready-made agents. Each team builds its own, for its own process.

---

## 🔌 Connect many systems

Save each system once as a connection. An agent can use more than one, so a task can start in one system and finish in another.

<img src="assets/screenshots/01-systems.jpg" alt="Connect many systems to one agent" width="860" />

Connection types: Oracle Fusion, Oracle APEX, web applications, REST and SOAP APIs, databases and SFTP. Every login is stored encrypted.

---

## 🧠 Use a local LLM inside your network

You choose the AI model in a setup screen. No code changes are needed.

<img src="assets/screenshots/02-local-llm.jpg" alt="Set up a local LLM" width="860" />

| Option | When to use it |
|---|---|
| **Local LLM** (vLLM, Ollama or another OpenAI-compatible server) | AI requests must stay inside your network |
| **Azure OpenAI** | Your company already uses Azure |
| **Claude** (API or Azure AI Foundry) | You prefer Claude models |
| **Other compatible API** | For example Qwen |

With a local LLM, building an agent does not need an internet AI service. The model should be able to read pictures if you want it to use screenshots.

---

## 🚀 Build your own agent in eight steps

The example is a real type of finance task: **change the collector of many customers from an Excel file**.

### 1. Create it
Give the agent a name and say what it should do. Then record the task, ask the AI Assistant, or start with an empty flow.

<img src="assets/screenshots/03-create.jpg" alt="Create your agent" width="860" />

### 2. Show the task once
Work on a live picture of your business system. Every click and every value becomes a step. There is nothing to install, and passwords are not recorded.

<img src="assets/screenshots/04-record.jpg" alt="Show the task once" width="860" />

### 3. Link it to your Excel file
Choose the Excel column for each value. You show the task for one row, and the agent repeats it for every row.

<img src="assets/screenshots/05-excel.jpg" alt="Link the steps to Excel" width="860" />

### 4. Let AI build it with you
The AI Assistant reads your recording, asks when something is not clear and writes a plan. You approve the plan, and AI draws the flow.

<img src="assets/screenshots/06-ai-builds.jpg" alt="AI builds the flow" width="860" />

### 5. Make it yours
Add a ready-made step, move it, change it or delete it. For each step you decide what happens if it fails: stop the agent, or continue with the next step.

<img src="assets/screenshots/14-make-it-yours.jpg" alt="Change the agent without code" width="860" />

Most tasks can use the ready-made steps. For a special case, a developer can add a code step.

### 6. Test it first
The agent goes through the task, but nothing is saved. You check the result of every row.

<img src="assets/screenshots/15-test-first.jpg" alt="Test run where nothing is saved" width="860" />

### 7. Approve it
Only an approved version can run on real work. Roles decide who can see, run, build or manage people.

<img src="assets/screenshots/16-approve-and-roles.jpg" alt="Approved version and roles" width="860" />

### 8. Run it
Watch each step live and see the result of each row. If a run fails, you get an e-mail with the log and a screenshot.

<img src="assets/screenshots/07-bot-1-customer-collector.jpg" alt="Run the agent and watch it live" width="860" />

---

## 📤 Share it with your team, or let it run by itself

Each published agent gets its own page. Colleagues open it, add an Excel file and press **Run**. They do not need to know how it was built.

<img src="assets/screenshots/17-agent-page.jpg" alt="The page of one agent" width="860" />

You can also choose a schedule: every day, every week or every month. The result can come by e-mail.

<img src="assets/screenshots/18-schedule.jpg" alt="Schedule and result by e-mail" width="860" />

---

## 🤖 Two test cases, one framework

<img src="assets/screenshots/09-two-bots.jpg" alt="Two different bots in one framework" width="860" />

| | Customer Collector Bot | Budget Refresh Bot |
|---|---|---|
| **Task** | Change the collector of each customer | Refresh the account tree, which needs the budgets closed first |
| **How it was built** | Recorded once by clicking | Built with AI from notes and pictures |
| **Input** | An Excel file | The budgets that are in use |
| **Steps** | Read Excel → sign in → open page → find customer → change collector → check value → save result | Sign in → find budgets → close them → refresh tree → open them again → send e-mail |
| **Pattern** | The same task for many rows | One long process with waiting and checks |
| **Result** | A result for each row | A report by e-mail |

<img src="assets/screenshots/08-bot-2-budget-refresh.jpg" alt="Budget Refresh Bot running" width="860" />

---

## 👔 For leaders: freedom for teams, control for you

| You want | You get |
|---|---|
| **Less repeated work** | Teams automate their own daily tasks |
| **Control** | Only approved versions run |
| **Visibility** | One dashboard with live status, history and results |
| **Security** | Roles, encrypted logins and a record of changes |
| **Predictable AI use** | AI builds the agent. Its ready-made steps run without AI, and monthly AI usage is shown for each user |
| **Data control** | A local LLM can keep AI requests inside your network |
| **Reuse** | One framework for many systems, projects and departments |

<img src="assets/screenshots/10-dashboard.jpg" alt="Dashboard with all agents" width="860" />

---

## 🅰️ For Oracle teams: built in Oracle APEX

APEX is not only the front end here. It is the studio: the dashboard, the flow designer, the recorder screen, the AI chat and the live run are APEX pages.

<img src="assets/screenshots/11-oracle-apex.jpg" alt="How the framework is built with Oracle APEX" width="860" />

| Need | Oracle technology |
|---|---|
| **User interface** | Oracle APEX 26.2, with JavaScript and CSS for the drag-and-drop flow |
| **Business logic** | PL/SQL packages for agents, versions, approvals and access |
| **Data** | Oracle Autonomous Database: agents, runs, logs, results |
| **Schedules** | `DBMS_SCHEDULER` |
| **Results and alerts** | `APEX_MAIL`, with the log and screenshots attached |
| **Use from other APEX apps** | One PL/SQL call starts an agent |

Two parts work next to APEX:

- **The runner** is a small Python service that does the steps in a browser. It only makes outgoing connections, so it needs no open port.
- **The AI model** is your choice. Use a local LLM inside your network or a cloud provider.

```mermaid
flowchart LR
    U["👤 Your team"] --> A["🅰️ Oracle APEX<br/>build, approve, run, watch"]
    A <--> D["🗄️ Oracle Autonomous Database<br/>PL/SQL, scheduler, mail"]
    R["⚙️ Runner"] <-->|"next run, live results"| D
    R --> S["🏢 Your business<br/>systems"]
    R -. "while building" .-> M["🧠 Local LLM<br/>or cloud model"]
```

---

## 🎓 Skills shown in this project

| Area | Skills |
|---|---|
| **Oracle** | APEX, PL/SQL, Autonomous Database, scheduling, application security |
| **AI** | Agent design, planning with questions, several AI providers |
| **Automation** | Recording, browser automation, live monitoring, error handling |
| **Product** | A complex tool made simple for business users |

---

## 👤 Author

**[Subhan319](https://github.com/Subhan319)** · Oracle APEX, digital transformation and AI automation

See also: [AI Supplier Registration](https://github.com/Subhan319/ai-supplier-registration) and [UAE E-Invoicing Readiness](https://github.com/Subhan319/supplier-e-invoicing-showcase).

**Which task would your team turn into an agent first?** I am happy to talk about it.
