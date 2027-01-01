# Brand Strategy Skills: 17 agent skills for brand strategy, from positioning and buyer personas to brand voice, business naming, taglines and a brand guide

**Brand Strategy Skills is a free, open-source collection of 17 agent skills for brand strategy: a brand discovery interview, competitor analysis, buyer personas, a positioning statement, a messaging framework, a brand voice guide, business name ideas with trademark and domain checks, taglines, a logo design brief and brand guidelines. Each skill is a SKILL.md file that teaches an agent the questions to ask, the order of work, the common traps and the checks for one brand task. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/brand-strategy-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/brand-strategy-skills/actions/workflows/ci.yml) [![Skills: 17](https://img.shields.io/badge/skills-17-0c6b4e.svg)](#all-17-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/brand-strategy-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills help with brand research and drafting. A name or tagline screen is not legal clearance: trademark and advertising rules differ by country, so confirm names, marks and public claims with a qualified trademark or legal professional before you invest in them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/brand-strategy-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/brand-strategy-skills --skill positioning-statement
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/brand-strategy-skills
/plugin install brand-strategy-skills@brand-strategy-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 17 skills

| Skill | What it does |
| --- | --- |
| [audience-profile-builder](skills/audience-profile-builder/SKILL.md) | Builds evidence-based buyer personas and target audience profiles around the buying situation (job to be done, trigger, alternatives, objections, who decides), tags each line as confirmed or a guess, and gives a cheap test for every guess. |
| [brand-architecture-planner](skills/brand-architecture-planner/SKILL.md) | Decides how a company's brands, products and services relate (a branded house with one master brand, endorsed brands, sub-brands, or a house of brands), with a test for when a new brand is justified and naming rules for product lines and tiers. |
| [brand-consistency-audit](skills/brand-consistency-audit/SKILL.md) | Audits every place customers meet a brand (website, social profiles, map and review listings, emails, packaging, signage, invoices, support replies) against the brand guide and messaging, grades each touchpoint and produces a ranked fix list with wrong facts first. |
| [brand-discovery-interview](skills/brand-discovery-interview/SKILL.md) | Runs a brand discovery session or brand workshop with a founder, team or client before any brand work starts, then turns the answers into a one-page brand brief with facts, proof, open questions and disagreements between people. |
| [brand-guide-builder](skills/brand-guide-builder/SKILL.md) | Builds a short, usable brand guide (brand guidelines or brand style guide) for a small business, covering brand basics, logo rules, colour codes for screen and print with WCAG contrast checks, fonts and their licences, imagery, a voice summary and real examples. |
| [brand-name-generator](skills/brand-name-generator/SKILL.md) | Writes a naming brief, then generates business, brand or product name ideas across name types (descriptive, suggestive, compound, altered, invented, borrowed, founder or place), scores them against the brief and builds a shortlist ready for trademark and domain checks. |
| [brand-story-writer](skills/brand-story-writer/SKILL.md) | Writes a true brand story or founder story for an about us page, pitch deck or press kit by interviewing for the real origin, the problem, the setbacks and the customer served, then shaping one-line, short and long versions without inventing drama. |
| [brand-voice-guide](skills/brand-voice-guide/SKILL.md) | Defines a brand voice as three or four traits, each with what it means, what it does not mean, words to use and avoid and before-and-after rewrites, plus a tone of voice chart for situations such as errors, complaints, price rises and launches. |
| [competitor-brand-audit](skills/competitor-brand-audit/SKILL.md) | Maps how competitors position themselves (headline promise, audience, main benefit, proof, price signals, tone and visual cues) from their public pages with sources and dates, then draws a positioning map that shows crowded claims and possible open ground. |
| [customer-language-mining](skills/customer-language-mining/SKILL.md) | Pulls the exact words customers use about their problem, the product and the alternatives from reviews, interviews, support tickets, surveys and forums, counts how often each theme appears and sorts them into a phrase bank for positioning, copy and voice work. |
| [messaging-hierarchy](skills/messaging-hierarchy/SKILL.md) | Builds a brand messaging framework or message house (core message, two to four pillars with proof points, objection answers, audience variants and versions from 5 words to 100 words) from an approved positioning, so every page, pitch and post tells the same story. |
| [name-availability-check](skills/name-availability-check/SKILL.md) | Screens shortlisted brand or business names for obvious conflicts before money is spent, covering web search, official trademark registers by class, company registers, domain names, social handles, app stores, and meaning or sound in each target language, with a red, amber or green result per name. |
| [positioning-statement](skills/positioning-statement/SKILL.md) | Writes an internal brand positioning statement (target customer, frame of reference, point of difference, reason to believe) from real evidence, offers two or three genuinely different options and runs swap, value, proof, focus and durability tests on each. |
| [rebrand-decision](skills/rebrand-decision/SKILL.md) | Helps a business decide between a full rebrand, a rename, a refresh, a repositioning or no change at all, by separating real brand problems from product, price or sales problems, listing what would be lost, and planning a staged rollout with redirects and customer notices. |
| [tagline-writer](skills/tagline-writer/SKILL.md) | Writes brand taglines and slogans from the positioning and voice in four styles (descriptor, benefit, promise, attitude), strikes clichés and lines any competitor could use, and tests finalists for clarity, truth, fit, distinctiveness, durability and translation. |
| [value-proposition-ladder](skills/value-proposition-ladder/SKILL.md) | Turns a feature list into a benefit ladder (feature, functional benefit, outcome, emotional payoff) with proof on every rung, then picks the rung each audience and placement needs, from homepage headline to sales email. |
| [visual-identity-brief](skills/visual-identity-brief/SKILL.md) | Writes a logo design brief or visual identity brief that turns positioning and personality into direction a designer can use, with ranked uses, references, a full deliverables and file formats list, ownership terms, feedback rounds and written judging criteria. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| Our website sounds like every competitor. What actually makes us different? | [positioning-statement](skills/positioning-statement/SKILL.md) |
| I need a name for my new business and every good one seems taken. | [brand-name-generator](skills/brand-name-generator/SKILL.md) |
| Is this business name already trademarked, and can I get the domain? | [name-availability-check](skills/name-availability-check/SKILL.md) |
| Different people write our posts and emails and they all sound different. | [brand-voice-guide](skills/brand-voice-guide/SKILL.md) |
| I don't really know who my customer is. | [audience-profile-builder](skills/audience-profile-builder/SKILL.md) |
| Designers keep using the wrong logo, colours and fonts. | [brand-guide-builder](skills/brand-guide-builder/SKILL.md) |

## Who it is for

For founders, freelancers, small business owners and marketers who need brand work done properly without a large agency, and for consultants who want a repeatable process. You get skills that run a discovery interview, audit competitors, build audience profiles from evidence, write a positioning statement you can test, turn features into benefits, set a voice with examples, generate and screen names, write taglines and a true brand story, brief a designer, assemble a short brand guide, and audit every touchpoint for consistency. The agent drafts and checks; you decide, and nothing is published, bought or filed without your approval.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the positioning-statement skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a brand strategy?

A brand strategy is the set of decisions about who the business serves, what customers compare it with and why they should choose it, and how it looks and sounds as a result. In practice it covers positioning, audience, messaging, voice, name and visual identity, written down so everyone applies them the same way.

### How do I write a brand positioning statement?

Name the target customer and their need, the category they would file you under, the one benefit you deliver better than the alternatives, and the proof. A common template is: For <customer> who <need>, <brand> is the <category> that <difference>; unlike <alternative>, we <proof>. Then swap in a competitor's name: if the sentence still fits, it is not a real difference.

### How do I check if a business name is trademarked?

Search the official trademark register of every country where you will trade, for the exact name and for similar spellings and sounds, in the classes that cover your goods and services, and include pending applications. A free domain or a registered company name does not mean the name is free to use as a brand. A quick screen only rules names out; a trademark attorney should clear the finalists.

### What should brand guidelines include?

For a small business: a one-line description of the brand, logo versions with clear space and minimum size, colour codes for screen and print with text pairs that pass a contrast check, one or two fonts with fallbacks, image examples, a short voice summary and real examples of the rules applied.

### What is the difference between brand voice and tone?

Voice is the brand's personality in writing and stays the same everywhere. Tone is how that voice adjusts to the moment: warmer in a complaint reply, plainer in an error message, lighter in a launch post.

### When should a business rebrand?

When the brand itself is the problem: a name that limits growth, a trademark conflict, a merger, or a look far behind the market. If sales are down because of product, price or channel, a new logo will not fix it, so choose the smallest change that solves the real problem.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/brand-strategy-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
