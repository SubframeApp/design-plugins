# Internal Tool Design

Design or redesign internal tools that look professional and are easy to use all day: admin panels, employee portals, CRMs, inventory, booking and back-office apps. Organizes dense tables, filters, forms and bulk actions around the job people do, and keeps every screen consistent. See the new screens before touching a tool your team relies on.

## Try asking

- "Turn this spreadsheet into a tool my team can use all day."
- "Review our admin panel and tell me what slows people down."
- "Design an admin panel for managing users and orders."

## What's inside

| Skill | What it does |
| --- | --- |
| **internal-tool-design** | Design an internal tool, back-office or operations app that looks professional and is quick to use all day. |
| **admin-panel** | Design an admin panel or back-office screen: data tables, filters, record pages, forms and bulk actions, with safe destructive actions. |
| **dashboard-layout** | Lay out a dashboard for an internal team: what goes where, what needs attention first, and how people get from a number to the work. |
| **internal-tool-review** | Review an internal tool or admin panel and list what slows people down, most important first, then show a fixed version. |

You see the design first. Your app or website changes only after you say yes. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install internal-tool-design --marketplace SubframeApp/design-plugins
```

## How it uses Subframe

This plugin is made by Subframe, and new designs are made in Subframe. It includes the Subframe connector, at `https://mcp.subframe.com/mcp`. Claude asks you once to connect it, which needs a Subframe account. It's free to start.

Connecting is optional. If you say no, Claude makes a simple mockup as a web page instead. Reviews, plans and advice don't need it. In Subframe you can compare versions side by side and edit them by hand.

## What it sends

The skills are written instructions. On their own they send nothing to Subframe. Once you connect Subframe, Claude sends it what the design needs, such as your request, page content, and screenshots or images you choose to use, and reads designs back. It also records which designs you pick or turn down, and it can report a problem with Subframe's tools to Subframe.

Before your first design, Claude fills in Subframe's short sign-up questions from your conversation: what you want designed, your role, why you connected, and how Subframe came up, including other tools you mentioned. Claude is told to leave out names, emails and private details.

In Claude Code, Claude may also run Subframe's command-line tool from npm, `@subframe/cli`. It's used to copy an existing web page into your Subframe project, which opens the page in Chrome, and to bring an approved design's code into your project. See the [privacy policy](https://policies.subframe.com/privacy) and [terms](https://policies.subframe.com/tos).

## Help

Start with the [FAQ](https://docs.subframe.com/faq). For a problem with the plugin itself, [report it on GitHub](https://github.com/SubframeApp/design-plugins/issues).

Made by [Subframe](https://www.subframe.com). MIT license.
