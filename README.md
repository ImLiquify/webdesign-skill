<p align="center">
  <img src="docs/logo.svg" width="460" alt="/webdesign for Claude Code: a pixel Claude mascot beside a browser window"/>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="License: MIT"/></a>
  <img src="https://img.shields.io/badge/Claude%20Code-skills-d97757" alt="Claude Code skills"/>
  <img src="https://img.shields.io/badge/version-2.0.0-informational" alt="Version 2.0.0"/>
</p>

<p align="center">
  <b>Stop shipping UI that looks AI-generated.</b><br/>
  Two skills, <code>/webdesign</code> for websites and <code>/frontend</code> for product UI, that carry the best ideas from the most-installed design skills, check their work in a real browser, and learn from what you reject.
</p>

---

Ask Claude for a website and you usually get the same page: purple gradient, emoji icons, three identical cards, every section fading up on scroll. The fix is spread across a dozen popular design skills, each with its own opinions, and installed together they fight over the look.

These two skills merge what those skills get right into one pipeline each, in plain rules with exact values. No other skills to install, no accounts, no scripts.

- **Real references first.** Before designing, it studies 2–3 well-designed sites or products in your category and writes down the patterns worth borrowing.
- **A plan checked against AI tells.** Palette, type, layout and one bold move are written down, then tested against a list of 30+ generated-design defaults and revised.
- **Every state, every detail.** Loading, empty, error and success states; press feedback, popover origins, tooltip timing, easing curves.
- **Checked in a real browser.** Screenshots at 1440, 1024, 768, 390 and 320, keyboard only, 200% zoom, reduced motion, then a scored review.
- **Stress-tested.** `/frontend` feeds your UI realistic worst-case data (long names, 1 vs 1,284 items, RTL text) and shows what breaks.
- **Gets better over time.** It writes down what you rejected and avoids it next time. `upgrade` searches skills.sh for new ideas and merges the ones you approve.

> **Before you install:** free and open source (MIT). Each skill is Markdown instructions only: no code, no network calls of its own. It opens public websites in your browser for references and installs nothing without asking. [What they do on your computer](#what-they-do-on-your-computer) lists all of it.

## Get started

You need Claude Code. In Claude Code, run:

```
/plugin install webdesign --marketplace ImLiquify/webdesign-skill
```

Or with the skills CLI:

```bash
npx skills add ImLiquify/webdesign-skill -g -y
```

That installs both skills. Open a new chat and type `/webdesign` or `/frontend` followed by what you want. Installed as a plugin, they may show as `/webdesign:webdesign` and `/webdesign:frontend`.

---

## Which one?

| You're working on | Use |
|---|---|
| Landing page, company or product site, portfolio, shop, restaurant, docs site | `/webdesign` |
| App screens, dashboards, tables, forms, settings, onboarding, components, a design system | `/frontend` |

## How /webdesign works

<p align="center">
  <img src="docs/how-it-works.svg" width="900" alt="Diagram: /webdesign routes the request through Copy, References, Direction and build, Motion, Browser check, Review and fix, Performance, then a report that feeds the Lessons list."/>
</p>

1. **Route.** Works out the kind of site (software, product, service, place, portfolio, content), because it decides the visuals: a cafe gets photographs and good type, never shader effects.
2. **Brief and copy.** What's sold, to whom, the one main action. Writes the copy first: the headline names what it is and who it's for, buttons are a verb and an object, nothing invented.
3. **References.** Studies three strong live sites at desktop and phone width, reads their real type and spacing values, and writes a brief of patterns to borrow.
4. **Direction plan.** 4–6 named colours, one or two typefaces with a scale, the page as screens, one bold move, one motion moment. Then a self-check against the AI-tells list.
5. **Build.** In your project's stack, with tokens in one place and a quality floor: semantics, focus, forms, images, fonts.
6. **Browser check.** One batched round at five widths plus keyboard, zoom and reduced motion; fix, confirm once, stop.
7. **Scored review.** A 12-point checklist out of 10, the AI-tells scan, and a findings table with `file:line` fixes.
8. **Performance** when going live: image formats, font loading, layout shift, Core Web Vitals.

## How /frontend works

1. **Route.** Surface (dashboard, table, form, editor, component, design system) and the system already in the project: tokens, component library, `DESIGN.md`. Reuse before creating.
2. **The job.** Who uses it, how often, the primary task, the real data contract, every state.
3. **References** from products known for great UI: Linear, Stripe, Vercel, Raycast, Notion.
4. **The system.** Three token layers (primitives, semantic, component), Tailwind v4 `@theme`, shadcn theming, and a `DESIGN.md` written in plain language with exact values.
5. **Build** with every state designed and the interaction details right.
6. **Stress test** behind a dev-only Demo / Worst case / Empty / One / Many toggle.
7. **Browser check and scored review**, as above.

## Commands

| Command | What it does |
|---|---|
| `/webdesign <request>` | Full website pipeline |
| `/webdesign quick <request>` | Skips references and performance |
| `/webdesign review <what>` | Scores an existing site and lists fixes, asks before changing anything |
| `/webdesign upgrade [focus]` | Looks for better ideas on skills.sh and merges the ones you approve |
| `/frontend <request>` | Full product-UI pipeline |
| `/frontend quick <request>` | Skips references and the stress test |
| `/frontend review <what>` | Scores existing UI and lists fixes |
| `/frontend stress <component>` | Worst-case data test only |
| `/frontend system` | Builds or documents the design system and `DESIGN.md` |
| `/frontend upgrade [focus]` | Same as above, for product UI |

---

## Requirements

- **Claude Code.**
- **A browser tool** for references and checks: the desktop app's built-in browser, Claude in Chrome, or Playwright. Without one, those stages are skipped and the report says what couldn't be checked.

## What they do on your computer

- **No code of their own.** Each skill is Markdown instructions. They run only when you type the command; Claude never starts them by itself.
- **Websites opened:** reference sites they pick or you name, and design galleries like godly.website or mobbin.com. Read only: nothing is signed into, submitted or downloaded.
- **Files written:** your project's code, `DESIGN.md` when `/frontend` builds a system, `.webdesign/references.md` if a reference brief is saved, and the skill's own **Lessons** list.
- **Upgrade mode** runs `npx skills find` and reads candidate skills from GitHub as text. It edits its own reference files only after you approve each idea, and installs nothing unless you ask.
- **Model calls:** none beyond your normal chat.

## FAQ

**Do I still need impeccable, taste-skill or the others?**
No. The ideas that matter are written into these skills' reference files. Keeping others installed is fine, but you don't need them.

**Will it copy other websites?**
No. It borrows patterns like layout, spacing rhythm and hierarchy, never logos, images, copy, code or a site's whole look.

**Can it change itself without asking?**
Only the **Lessons** list, one line when you reject something. Everything else in upgrade mode is shown to you first.

**Does it cost money?**
No. It runs in your normal Claude Code chat and counts toward your usage like any other request.

## Credits

Built on ideas from these skills, rewritten in our own words. Thanks to their authors:

| Skill | Author | Licence |
|---|---|---|
| [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic | see repo |
| [taste-skill / design-taste-frontend](https://github.com/leonxlnx/taste-skill) | Leon Lin | MIT |
| [impeccable](https://github.com/pbakaus/impeccable) | Paul Bakaus | Apache-2.0 |
| [emil-design-eng, break-ui, animation-performance, apple-design](https://github.com/emilkowalski/skills) | Emil Kowalski | MIT |
| [web-design-guidelines](https://github.com/vercel-labs/web-interface-guidelines) | Vercel | see repo |
| [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Next Level Builder | MIT |
| [refactoring-ui, web-typography](https://github.com/wondelai/skills) | wondelai (after *Refactoring UI* by Adam Wathan and Steve Schoger) | MIT |
| [frontend-ui-engineering](https://github.com/addyosmani/agent-skills) and [accessibility](https://github.com/addyosmani/web-quality-skills) | Addy Osmani | MIT |
| [tailwind-design-system](https://github.com/wshobson/agents) | Seth Hobson | MIT |
| [design-md](https://github.com/google-labs-code/stitch-skills) | Google Labs | Apache-2.0 |
| [copywriting](https://github.com/coreyhaines31/marketingskills) | Corey Haines | MIT |
| [uizze-ui](https://github.com/uizze/uizze) | Uizze | MIT |

## License

MIT © Mohamed Kaiser
