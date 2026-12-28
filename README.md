> **A fork of [alpacachen/dsh-automation](https://github.com/alpacachen/dsh-automation) that adds support for newer DSH versions, tested on 0.4.0-rc.1.**
>
> If you used the original plugin, disable it before installing this one, or tasks will run twice.

<p align="center">
  <img src="docs/images/automation-overview-en.png" alt="dsh-automation: natural-language schedules, session continuity, models and skills, permissions, message delivery, and failure protection" width="100%">
</p>

<div align="center">

<p>
<strong>English</strong> · <a href="README.zh.md">简体中文</a>
</p>

<p>
<a href="https://www.npmjs.com/package/@hhuangpanda/dsh-automation"><img alt="npm version" src="https://img.shields.io/npm/v/@hhuangpanda/dsh-automation?color=5b8def&label=npm"></a>
<a href="https://awesome-dsh-plugin.com/p/hhuangpanda/dsh-automation/"><img alt="Awesome DSH Plugin" src="https://awesome-dsh-plugin.com/badge.svg"></a>
<a href="https://github.com/hhuangpanda/dsh-automation/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/hhuangpanda/dsh-automation/actions/workflows/ci.yml/badge.svg"></a>
</p>

<p>
<a href="#get-started">Get started</a> &nbsp; / &nbsp; <a href="#demo">Demo</a> &nbsp; / &nbsp; <a href="docs/reference.md">Reference</a> &nbsp; / &nbsp; <a href="https://github.com/hhuangpanda/dsh-automation/issues">Report an issue</a>
</p>

<p>Release checks. Dependency reviews. Daily handoffs.<br>Set the schedule. Let your Agent take it from there.</p>

</div>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🗓 Work on a schedule</h3>
      <p>One-time or recurring, across time zones.<br>Set dates, intervals, and limits visually.</p>
    </td>
    <td width="33%" valign="top">
      <h3>💬 Keep the conversation</h3>
      <p>Start fresh by default, or confirm<br>an existing session to keep its context.</p>
    </td>
    <td width="33%" valign="top">
      <h3>🧩 Choose the capabilities</h3>
      <p>Pick an Agent, model, and skills per task.<br>You set permissions and confirm changes.</p>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🔎 Follow every run</h3>
      <p>See summaries, duration, and errors.<br>Open past sessions to review the work.</p>
    </td>
    <td width="33%" valign="top">
      <h3>📨 Bring results to chat</h3>
      <p>Optionally deliver through <a href="https://github.com/xmanrui/dsh-im">dsh-im</a>.<br>Sidebar alerts for failures or every run.</p>
    </td>
    <td width="33%" valign="top">
      <h3>⏸ Stay in control</h3>
      <p>Run now, pause, resume, or stop.<br>Optionally auto-pause after 3 failures.</p>
    </td>
  </tr>
</table>

## Get started

| Plugin version | Supported DSH versions |
| --- | --- |
| 0.4.0 and later | 0.4.0-alpha.1 to the latest 0.4.x release |
| 0.3.41 | 0.1.7-rc.2 to the latest 0.3.x release |
| 0.3.40 | 0.1.7-rc.2 to the latest 0.2.2 RC, and 0.2.3 prereleases |
| 0.3.38 to 0.3.39 | 0.1.7-rc.2 to the latest 0.2.2 RC (fails to load on 0.2.3) |
| 0.3.36 to 0.3.37 | 0.1.7-rc.2 to 0.2.2-rc.1 (fails to load on 0.2.2-rc.2 and later) |
| 0.3.35 | 0.1.7-rc.2 to the latest 0.2.1 RC (fails to load on 0.2.2) |
| 0.3.34 and earlier | 0.1.7-rc.2 to 0.2.0-rc.2 (fails to load on 0.2.1 and later) |

```sh
dsh plugin --profile web add @hhuangpanda/dsh-automation
```

Restart `dsh web`, open a workspace, and make your first request:

> Every weekday at 6 PM in Asia/Shanghai, summarize today's changes, next actions, and blockers. Read only; don't change files. Show me the configuration before creating it.

The Agent previews the schedule, permissions, and other settings. **It creates the task only after you confirm.** Or choose New automation in the sidebar and start from a built-in template.

Plans change: just say “Move the daily handoff to 7 PM.” To receive results in chat, select a bot and saved target under Edit → Message delivery. [Set up message delivery ↗](https://github.com/xmanrui/dsh-im/blob/main/PROACTIVE_DELIVERY.en.md)

> **Keep DSH running** for scheduled tasks. Runs have a 1-hour limit by default, and interactive approvals are never granted automatically. [How execution works →](docs/reference.md)

## Demo

Copy an example to your Agent and adjust the time or scope. **Every task requires a configuration preview and your confirmation before creation.** Fill in missing essentials, such as log paths, before saving the task.

<table>
  <tr>
    <td width="100%" valign="top">
      <h3>🌙 A handoff before you log off</h3>
      <p><sub>Recurring · Read only · Notify after each run</sub></p>
      <blockquote>Create a daily handoff for weekdays at 18:00 in Asia/Shanghai. Read today's commits and uncommitted workspace changes. Report completed work, next actions, and blockers with evidence; say so if nothing changed. Do not modify files. Notify me after each run.</blockquote>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <h3>🚀 A check before the release</h3>
      <p><sub>One-time · A verdict with evidence</sub></p>
      <blockquote>Create a one-time release check for tomorrow at 09:00 in Asia/Shanghai. Read the workspace's version configuration, release docs, and uncommitted changes. Report Ready or Blocked with evidence, and list anything not verified. Do not modify files or publish anything.</blockquote>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <h3>📦 A Monday dependency review</h3>
      <p><sub>Recurring · Choose models and skills</sub></p>
      <blockquote>Create a dependency review for Mondays at 09:30 in Asia/Shanghai. First list the available models and skills for me to choose. Inspect manifests and lockfiles, consult accessible official release notes, and report upgrade priorities, compatibility risks, and sources. Do not install or upgrade anything.</blockquote>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <h3>💬 Keep an investigation moving</h3>
      <p><sub>Pinned session · Retain context</sub></p>
      <blockquote>Create an investigation follow-up for weekdays at 10:00 in Asia/Shanghai, pinned to our investigation session in this workspace. Show me the target session for confirmation first. Read the logs I specify, build on our existing conclusions, and report new evidence and next steps. Do not repeat the entire history or modify files.</blockquote>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <h3>📨 A weekly report delivered to chat</h3>
      <p><sub>Recurring · Optional dsh-im delivery</sub></p>
      <blockquote>Create a weekly report for Fridays at 17:00 in Asia/Shanghai. Read this week's workspace commits and project docs. Produce a short chat-ready briefing: completed work, unresolved issues, and suggested next steps. Do not modify files or invent progress; flag missing evidence.</blockquote>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top">
      <h3>📝 Keep project docs up to date</h3>
      <p><sub>Recurring · Controlled file changes</sub></p>
      <blockquote>Create a docs-maintenance task for the first day of each month at 10:00 in Asia/Shanghai. Check README commands against the current package.json and update only outdated command instructions. Do not change application code, commit, or push. Let me confirm the model, skills, and workspace-write permissions before creation. Summarize the edits after each run.</blockquote>
    </td>
  </tr>
</table>

Dependency reviews need working web tools on the Host. For report delivery, configure dsh-im on the same Host, then select and confirm a bot and saved target under Edit → Message delivery; creating the task alone does not enable delivery. Docs maintenance requires write permissions.

---

<p align="center">
  <a href="docs/reference.md">Execution rules &amp; tool reference</a> &nbsp; · &nbsp;
  <a href="https://github.com/hhuangpanda/dsh-automation/issues">Feedback &amp; ideas</a> &nbsp; · &nbsp;
  <a href="LICENSE">MIT License</a>
</p>
