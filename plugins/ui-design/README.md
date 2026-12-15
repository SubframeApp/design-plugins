# UI Design

Improve the UI of any app or website, or design a new screen, even if you're not a designer. Makes it look polished, modern and consistent by fixing layout, spacing, typography, color and visual hierarchy, and explains each change in plain words. Start from a screenshot, a link or your code. Works with React, Tailwind, or plain HTML and CSS.

## Try asking

- "Something looks off on this page. Tell me what and fix it."
- "Design a settings screen that matches the rest of my app."
- "Why does this screen look AI-generated?"

## What's inside

| Skill | What it does |
| --- | --- |
| **ui-design** | Design a new screen, component or interface for any app or website that looks polished and fits the product. |
| **ui-polish** | Make an existing interface look better without redesigning it: fix spacing, alignment, type, color and visual hierarchy, and explain each change in plain words. |
| **ui-review** | Review a screen, page or component and say what looks off and why, in plain words, most important first. |

You see a new design before it goes into your app. When you ask for a clean-up, the polish skill changes the styling directly, keeps a copy of the original and explains each change. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install ui-design --marketplace SubframeApp/design-plugins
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
