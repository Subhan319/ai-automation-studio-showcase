<h1 align="center">AI Automation Studio</h1>
<p align="center"><b>Show a task once. Get an agent that does it.</b><br/>Record. Build. Approve. Run.</p>

<p align="center"><img src="assets/video/ai-automation-studio.gif" alt="AI Automation Studio demo" width="860" /></p>

<p align="center"><a href="assets/video/ai-automation-studio.mp4"><b>🎬 Watch the full video</b></a> &nbsp;·&nbsp; 84 seconds, no sound</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI-Agents-5A4FCF?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Workflow-Automation-0F766E?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Human-Approval-2E9E6B?style=for-the-badge" />
</p>

> This repository is a **showcase**: overview, pictures and video. The source code is not published.
>
> The pictures and the video are **illustrations** of how the application works. The supplier example and all data in them are made up.

---

## 📌 The problem

Office teams repeat the same clicks every day: open, search, copy, paste, save. Automation can help, but it usually needs a developer who writes a script for each task.

## 💡 The idea

The person who knows the task shows it **once**. AI turns the recording into an agent. A person approves it, and the agent does the work.

```mermaid
flowchart LR
    A["🔴 Record<br/>the task"] --> B["💬 AI makes a plan<br/>and asks questions"]
    B --> C["🧩 AI draws<br/>the flow"]
    C --> D["✅ A person<br/>approves"]
    D --> E["▶️ Run now or<br/>on a schedule"]
    E --> F["📊 Live view,<br/>log and e-mail"]
    F -. "change the flow" .-> C
```

## 🤖 AI builds it. Then its steps run without AI.

| Building the agent | Running the agent |
|---|---|
| AI reads the recording, documents and screenshots | The agent follows the approved steps |
| It writes a plan and asks when something is not clear | The ready-made steps make no AI call |
| It creates the flow | The same steps run in the same order each time |

A step can also call AI when a task needs it, but this is a choice and not the default.

## ✨ Features

### 🔴 Record
- Work on a live picture of the target system, with nothing to install on your computer
- Each click or typed value becomes a step with a picture
- Passwords are not recorded. The step uses the saved login

### 🧩 Build
- An AI Assistant that plans with you in a chat
- A flow of connected steps that you can add, move, change or delete
- Ready-made steps for common actions, and custom steps for special cases
- A choice of AI provider, including models that run on your own server and use a compatible API

### ✅ Control
- Every version must be approved before it runs
- A test mode that skips Save and Submit
- Roles for users, builders and administrators
- Logins stored encrypted
- Monthly AI usage for each user

### ▶️ Run
- On request, on a schedule, or from another application
- A live view: the current step, the screen and the log
- When a step fails, the remaining steps are skipped, and an e-mail brings the error, log and screenshot

## 🖼️ The story in pictures

| Record the task | Passwords are not recorded |
|---|---|
| ![Recording a task](assets/screenshots/01-record.jpg) | ![Passwords are not recorded](assets/screenshots/02-passwords.jpg) |

| AI makes the plan | AI draws the flow |
|---|---|
| ![AI makes the plan](assets/screenshots/03-plan.jpg) | ![AI draws the flow](assets/screenshots/04-flow.jpg) |

| A person approves | The agent runs live |
|---|---|
| ![A person approves the agent](assets/screenshots/05-approve.jpg) | ![The agent runs](assets/screenshots/06-live-run.jpg) |

| When a step fails | On request or on a schedule |
|---|---|
| ![A failed step and an e-mail](assets/screenshots/07-failure.jpg) | ![Run now or on a schedule](assets/screenshots/08-schedule.jpg) |

## 🧱 How it is built

```mermaid
flowchart LR
    U["👤 User<br/>in the browser"] --> W["🖥️ Web application<br/>record, build, approve"]
    W --> Q["🗄️ Database<br/>agents, runs, logs"]
    R["⚙️ Runner<br/>works in a browser"] -->|"picks up the next run"| Q
    R --> T["🏢 Target<br/>system"]
    R -. "only while building" .-> AI["🧠 AI model"]
```

The runner makes outgoing connections only, so it needs no open port. It can run on Windows, and it is designed for Linux too.

## 🎓 Skills shown in this project

| Area | Skills |
|---|---|
| **AI** | Agent design, planning with questions, several AI providers |
| **Automation** | Browser automation, recording, scheduling, error handling |
| **Product** | One framework for many projects, simple enough for business users |
| **Security** | Encrypted logins, roles, approvals, activity history |

---

## 👤 Author

**[Subhan319](https://github.com/Subhan319)** · Digital transformation, AI automation and system integration

See also: [AI Supplier Registration](https://github.com/Subhan319/ai-supplier-registration) and [UAE E-Invoicing Readiness](https://github.com/Subhan319/supplier-e-invoicing-showcase).

Which task would you show to an agent first? I am happy to talk about it.
