# Design plugins

Design skills for Claude, made by [Subframe](https://www.subframe.com). Each plugin covers one kind of design work and shows you a new design before it goes into your code. New designs are made in Subframe, which needs a free account. If you'd rather not connect it, Claude makes a simple mockup instead. Reviews and advice need no account.

| Plugin | Skills |
| --- | --- |
| [Product Design](plugins/product-design) | product-design, user-flow, design-decisions, product-review |
| [SaaS Dashboard Design](plugins/saas-dashboard-design) | saas-dashboard-design, dashboard-metrics, dashboard-redesign, saas-dashboard-review |
| [Mobile App Design](plugins/mobile-app-design) | mobile-app-design, mobile-flow, mobile-review |
| [Android App Design](plugins/android-app-design) | android-app-design, android-navigation, android-app-redesign, android-app-review |
| [UI Design](plugins/ui-design) | ui-design, ui-polish, ui-review |
| [Internal Tool Design](plugins/internal-tool-design) | internal-tool-design, admin-panel, dashboard-layout, internal-tool-review |
| [App Redesign](plugins/app-redesign) | app-redesign, website-redesign, design-audit |
| [Homepage Design](plugins/homepage-design) | homepage-design, hero-section, homepage-redesign, homepage-review |
| [Marketing Design](plugins/marketing-design) | marketing-site-design, pricing-page, brand-style, marketing-site-review |
| [Online Store Design](plugins/online-store-design) | online-store-design, product-page, cart-checkout, online-store-review |
| [Client Website Design](plugins/client-website-design) | client-website-design, client-brief, homepage-directions |
| [Design Variations](plugins/design-variations) | design-variations, compare-designs, combine-designs |

## Install in Claude Code

```
/plugin marketplace add SubframeApp/design-plugins
/plugin install homepage-design@subframe-design-plugins
```

## Working on the plugins

Run `python3 scripts/check.py` before pushing. It checks the files, names, links between skills, and description lengths. Raise `version` in a plugin's `plugin.json` with every release.

MIT license.
