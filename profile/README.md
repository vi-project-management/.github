<h1 align="center">Vi Project Management</h1>

<p align="center">
  <b>Project management and helpdesk software for software teams.</b><br>
  Customer requests in. Finished work out. Everyone stays in the loop.
</p>

<p align="center">
  <a href="https://useviapp.com"><b>Website</b></a> ·
  <a href="https://useviapp.com/pricing">Pricing</a> ·
  <a href="https://useviapp.com/commit-and-close">Commit &amp; Close</a> ·
  <a href="https://useviapp.com/helpdesk">Helpdesk</a> ·
  <a href="https://useviapp.com/mcp-server">MCP Server</a> ·
  <a href="https://useviapp.com/reports">Reports</a> ·
  <a href="https://useviapp.com/blog">Blog</a>
</p>

---

## What is Vi?

**Vi Project Management** ([useviapp.com](https://useviapp.com)) connects the whole path of a piece of work in one product:

1. A customer reports a bug or asks for a feature: by **email**, through a **client portal**, or by opening an **issue on a connected GitHub repository**. Every request lands in one **triage inbox**.
2. The request becomes a **task**, and the team moves it through its **own workflow**, with approvals and an SLA per step.
3. The developer finishes the work **from the IDE** with **Commit & Close**.
4. The customer gets an **automatic update** with a link to the request's status (for a GitHub issue, the reply and the outcome appear on the issue itself).

We call this **Close the Loop**: the developer closes the task, and Vi closes the loop with the customer.

Vi is built for:
- **Software product teams** that receive bug reports and feature requests from their users.
- **Agencies and software service companies** that build and maintain software for clients.
- **Development teams** that want task tracking connected to their IDE and Git, without changing how they write code.

## Commit & Close

Developers see their tasks inside the IDE, start one, and finish their step with a single action:

- The developer picks the files that belong to the task (staged files are preselected, otherwise all changes), and **only those files** go into **one commit tagged with the task ID**, for example `[#142] Fix auth bug`. The commit is pushed if the repository has a Git remote.
- **Vi then moves the task to the next step** of the workflow. Done means the developer's step is finished; the task may still go through review, QA or approval before it is closed.
- The reviewer or QA in the next step sees **exactly the files changed for that task**.
- If the push fails, the task does not move. Ordinary commits and pushes made outside Commit & Close never move a task.

[See how Commit & Close works →](https://useviapp.com/commit-and-close)

### Your source code stays with you

All Git operations run **locally on the developer's machine** through the Vi IDE extension. **Vi does not access, store, upload or review your source code.** Only commit metadata (message, time, lines added and removed) is shown on the task.

### IDE extensions

All IDE extensions work on every plan, including Free.

| IDE | Extension |
|---|---|
| Visual Studio Code | [Vi — Project Management for VS Code](https://marketplace.visualstudio.com/items?itemName=Vi.vi-project-manager) |
| Visual Studio | [Vi — Project Management for Visual Studio](https://marketplace.visualstudio.com/items?itemName=Vi.vi) |
| RAD Studio 13 (Delphi) | [IDE plugin](https://useviapp.com/rad-studio-project-management) |
| Lazarus | IDE package |

A small `.vi` file links a repository folder to its Vi project.

## Connect your AI coding assistant (MCP)

Vi has a built-in MCP server at **`https://useviapp.com/mcp`**. Claude, Claude Code, Cursor, VS Code (GitHub Copilot), Codex and other MCP clients connect with a one-time sign-in in the browser: no token to copy, no extra plan, and it works on every plan, including Free.

- The assistant works **with the developer's own permissions**, never more, and can be disconnected at any time.
- It can read projects and tasks, search before creating, create tasks and subtasks, comment, start a task in the developer's IDE and work on it end to end.
- **Closing is never silent**: the assistant asks, and the developer reviews the files and approves in the IDE before Commit & Close runs.
- It cannot delete anything, move a task between workflow steps by itself, or change settings, members or plans.

```
claude mcp add --scope user --transport http vi https://useviapp.com/mcp
```

[Setup for each assistant →](https://useviapp.com/mcp-server)

## Helpdesk and customer requests

- **Shared email inbox**: customer emails become requests with a full conversation thread.
- **Client portal**: one request form per project, built with a drag-and-drop form builder and custom fields. Customers choose *bug* or *feature request*.
- **GitHub issues as customer requests**: through the Vi GitHub App, new issues arrive in the triage inbox, the team's replies are posted on the issue, and the issue is closed when the work is done.
- **Talk before you convert**: reply to the customer on the request itself, then turn it into a task (or an epic with several tasks) when it is ready.
- **Automatic customer updates** with a status page link when the work is done.
- **Live customer chat**, canned responses, triage and **CSAT** surveys.
- **Problem management**: group repeated requests under one problem, fix the cause once, and see whether it comes back.
- Customers and requesters **do not take paid seats**.

[Helpdesk for software teams →](https://useviapp.com/helpdesk) · [From customer request to code →](https://useviapp.com/customer-request-to-code)

## Tasks, workflows and teams

- A workflow per team, with **approvals** and an **SLA per step**, and auto-assign to the least-loaded person in the right role.
- Alerts for overdue tasks, tasks without updates and SLA breaches.
- Work passes between teams (support → development → QA) while each team keeps its own workflow and intake form.
- Subtasks and checklists, **dependencies**, milestones, epics, **releases and versions**, templates and custom fields.
- Four priority levels including Critical, Markdown descriptions, attachments, comments and @mentions.
- A full history of every step each task went through, who moved it and how long it stayed.
- Built-in **time tracking**, estimates and progress.
- **Flow first**: work moves across a Kanban board and each person has one active task at a time. Teams that want them can turn on **optional cycles** of one to eight weeks, with automatic rollover and a burndown chart.
- **Lichen**: put a task on hold with a reason and the conditions that should wake it (a date, a release being published, another task being finished, more customers asking for the same thing, or a new customer message). Vi checks the conditions and wakes the task with the evidence.

## Views and reports

- **Kanban board**, workflow board, **Gantt timeline**, calendar, portfolio and saved views.
- Project health dashboard and configurable dashboards.
- Delivery metrics: **cycle time**, **cumulative flow diagram (CFD)**, **throughput and burn-up**, created vs resolved, estimate accuracy, **SLA compliance** and handoffs.
- Commit analytics that connect Git activity to tasks (metadata only, never code).
- CSV export and scheduled report delivery.

[Reports and analytics →](https://useviapp.com/reports) · [Gantt for software teams →](https://useviapp.com/gantt-project-management)

## AI built in

Write and improve task descriptions, translate, summarize long tasks, suggest subtasks and generate test cases.

## Notifications

Real-time in-app notifications, email, Telegram, Slack and webhooks. Team chat and meetings linked to tasks.

## Languages

The app and website are available in **English**, **Deutsch**, **Español**, **Português (Brasil)**, **Türkçe** and **فارسی**.

## Plans

| Plan | Includes |
|---|---|
| **Free** | Up to 5 members and 2 projects, 100 active tasks, the default workflow, email notifications, 2 report types. IDE extensions, Commit & Close, the MCP server, Kanban, Gantt, calendar, dependencies and automation are included. GitHub issues from 1 public repository. |
| **Pro** | Up to 20 members and 10 projects, unlimited tasks, custom workflows with approval chains and auto-assign, Telegram, custom fields, time tracking, milestones and epics, releases, optional cycles, Lichen (up to 10 items on hold), canned responses, AI assistance, all 12 standard reports. GitHub issues from 5 public repositories. |
| **Business** | Everything in Pro plus the full helpdesk: email inbox and two-way ticket email, client portal, automatic customer updates, CSAT, problem management, GitHub issues from public and private repositories without limits, full Lichen, Slack and webhooks, advanced analytics and scheduled reports. Unlimited members and projects. |

A 14-day free trial of paid features is available, no credit card required.

Current prices: [useviapp.com/pricing](https://useviapp.com/pricing) · Security: [useviapp.com/security](https://useviapp.com/security)

---

<p align="center">
  <a href="https://useviapp.com"><b>Start free at useviapp.com</b></a>
</p>
