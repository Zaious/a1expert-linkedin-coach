# LinkedIn Profile Editor — a Claude Code skill

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

A Claude Code skill that actually drives LinkedIn's real edit UI — in your own logged-in
Chrome session, via [claude-in-chrome](https://www.anthropic.com/news/claude-in-chrome) —
instead of just generating copy for you to paste by hand. Plus a positioning layer for
deciding what a profile should say in the first place.

*(繁體中文版：[README_zh-TW.md](README_zh-TW.md))*

## The gap this fills

Most "LinkedIn + AI" tooling falls into two buckets: **content generators** (write a headline
or About section, you copy-paste it in yourself) or **scraping/scheduling automation**
(content calendars, post scheduling, outreach DMs — usually backed by paid third-party APIs).

Almost none of them actually drive LinkedIn's real edit UI, because that UI is genuinely
hostile to automation once you try:

- Chinese/English edit tabs that look like a language switcher but are actually **separate
  page navigations** — switching tabs silently discards whatever you hadn't saved yet.
- A "update profile headline" checkbox, buried below the fold in the "add position" modal,
  **pre-selected to auto-overwrite a carefully written headline** — and it resets on every
  new position, so checking it once doesn't mean you're safe next time.
- Native `<select>` dropdowns (month/year pickers) that silently ignore coordinate clicks.
- A text-input bug that **drops characters** — disproportionately the second letter of a
  double letter (`Embedding` → `Embeding`) — on almost any field longer than a few words.

This skill is what came out of fixing all of that across real, multi-hour editing sessions on
a real profile — turned into something reusable instead of relearned from scratch every time.

## What's inside

- **`references/material-intake.md`** — for when there's no ready source of truth at all: how
  to draft a profile from a pile of raw material (a resume, papers, project repo links, an
  autobiography, facts typed straight into chat) and get the user's sign-off on the draft
  before anything gets typed in. Deliberately lightweight — a one-shot draft-and-confirm pass,
  not a structured fact database.
- **`references/mechanics.md`** — the LinkedIn-specific UI traps above, and the exact
  procedure that defeats each one (bilingual save order, the headline-overwrite check, the
  skill-tagging flow, the share-to-network prompt you don't want to trigger by accident).
- **`references/computer-use-discipline.md`** — the *generic* claude-in-chrome failure modes
  underneath all of that: the text-corruption pattern, a CJK-character-escape trap that
  produces valid-but-wrong output, native-dropdown handling, and how to tell a frozen browser
  window from a real bug. None of this is LinkedIn-specific — useful on its own if you're
  building a different skill that fills in web forms this way.
- **`references/positioning-framework.md`** — a judgment layer for *what a profile should
  say*: headline/About formulas, a pruning framework for deciding what to cut and what to
  keep, and an explicit limit on that pruning (see below).
- **`references/section-benchmarks.md`** — structural benchmarks (character budgets, what
  "good" looks like per section), adapted from
  [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT-licensed).

## You don't need a personal biography system to use this

The reconciliation half of this skill was built and tested against a private dossier system,
but the skill itself only ever asks for "a source of truth" — nothing about it requires that
source to be a formal system. In practice that source is just as often:

- a resume or CV file you attach or paste,
- a plain list of facts typed straight into chat ("add these two papers — here's the title,
  venue, and date for each"),
- a pile of unsorted material — a resume, some papers, project repo links, an autobiography —
  handed over as-is; `references/material-intake.md` covers drafting from that directly, then
  confirming the draft with you before anything gets typed in (it doesn't need to be perfect
  on the first pass — the expected workflow is a light human edit before it ships, same as any
  other Claude-drafted text),
- or nothing at all, if what you actually want is a positioning/rewrite pass on content
  that's already on the profile.

The mechanics layer — the part actually fighting LinkedIn's UI — doesn't care where the facts
came from. Neither does the positioning layer; it works from whatever true information about
you is in front of it.

## The pruning framework has a hard limit

`positioning-framework.md` includes a "ruthless pruning" approach to positioning — cutting
what dilutes a profile's focus, naming the durable capability behind a task instead of the
task itself. That's about emphasis and framing, never about invention: the framework is
explicit that it should never produce a rewrite that implies experience, scale, or authority
someone doesn't actually have. A profile is a public, permanent, searchable record — oversold
positioning gets exposed in the first real conversation it generates.

## Honesty about where this stands

This is a solo project, validated against one real profile across several real editing
sessions — not a large test corpus, not a multi-year maintenance track record. Every UI quirk
documented here was hit and fixed live, not guessed at from reading LinkedIn's HTML. LinkedIn
ships UI changes continuously, so some of this will drift out of date; if you hit a behavior
this doesn't account for, or a step that's changed, issues and PRs are genuinely welcome —
this is exactly the kind of project that gets better from more people hitting more edge cases.

## Install

Copy `SKILL.md` and `references/` into your Claude Code skills directory (typically
`~/.claude/skills/claude-linkedin-profiler/`). Requires the `claude-in-chrome` MCP tools and a
Chrome profile already logged into LinkedIn as the profile owner.

## License

MIT — see [LICENSE](LICENSE).

---

*Formerly published from this repo as "職涯導師 (Career Mentor)," an earlier, narrower
persona-coach version covering only the positioning side. That material is preserved (and now
carries the explicit no-overclaiming limit above) inside `references/positioning-framework.md`;
this repo has grown to cover the full mechanics-plus-positioning skill.*
