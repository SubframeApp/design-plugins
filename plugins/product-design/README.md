# Product Design

Design a new app or feature before you build it. Turn an idea into user flows, wireframes and UI mockups, compare a few directions, and agree on screens that reflect your taste before any code is written. UI/UX and product design help for founders and product managers without a designer.

## Try asking

- "I have an idea for an app that helps neighbors share tools. Design it before we build anything."
- "Map the steps from opening the app to booking a first lesson."
- "Should editing open in a popup or on its own page?"

## What's inside

| Skill | What it does |
| --- | --- |
| **product-design** | Design a new app or feature before building it: turn an idea into screens, compare a few directions and agree on one that reflects your taste before any code is written. |
| **user-flow** | Map the steps someone takes through an app or website, from where they start to the moment they're done, then find steps to cut. |
| **design-decisions** | Work through a product design choice and write down what was decided and why. |

You see the design first. Your app or website changes only after you say yes. The plugin contains no scripts.

## Install

Add it from the plugin directory in Claude, or in Claude Code:

```
/plugin install product-design --marketplace SubframeApp/design-plugins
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
