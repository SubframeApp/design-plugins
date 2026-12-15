# App Redesign

Redesign an existing app or website that works but looks generic, dated or AI-made. Finds what makes it look that way, shows new design directions that reflect your taste before changing your code, then applies the one you pick screen by screen, keeping your features and content. Works with React, Vue, Tailwind, or plain HTML and CSS.

## Try asking

- "My app works but it looks AI-made. Show me a few new directions."
- "Why does my website look dated?"
- "Redesign our company website, but keep our content."

## What's inside

| Skill | What it does |
| --- | --- |
| **app-redesign** | Redesign an existing app or web app that works but looks generic, dated or AI-made, without losing features. Shows new directions that reflect your taste before any code changes, then applies the chosen one screen by screen. |
| **website-redesign** | Redesign an existing website that looks dated, generic or template-made, keeping its content and pages. Shows new directions that reflect your taste before changing the site. |
| **design-audit** | Find out why an app or website looks generic, dated, inconsistent or AI-generated, with evidence for each cause and what to fix first. |

You see the design first. Your app or website changes only after you say yes. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install app-redesign --marketplace SubframeApp/design-plugins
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
