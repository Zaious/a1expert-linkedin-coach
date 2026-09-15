---
name: claude-linkedin-profiler
description: |
  Edit or reconcile a LinkedIn profile (headline, About, Experience, Publications,
  Projects, Skills, Featured) through browser automation, driving the profile owner's
  own logged-in Chrome session via the claude-in-chrome MCP tools. Captures LinkedIn-specific
  UI quirks discovered through hands-on editing sessions: which sections have real bilingual
  per-language edit tabs and which silently only support one language, the tab-switch trap
  that discards unsaved edits, the "update profile headline" checkbox that overwrites a
  carefully written headline when you add a new position unless you catch it, native
  <select> dropdowns that ignore coordinate clicks, and a recurring text-corruption pattern
  where typed input drops characters (especially the second of a double letter) that requires
  chunked typing with zoom-verification. Also carries a positioning/copywriting layer —
  headline formulas, About-section structure, section-by-section benchmarks, and a
  ruthless-pruning framework for deciding what a profile should actually say — for when the
  task is deciding content, not just typing it in. Also handles the case where there's no
  ready source of truth at all: drafting a profile from a pile of raw material (a resume,
  papers, project repo links, an autobiography, facts typed straight into chat) and getting
  the user's sign-off before anything gets typed in.
  Use this skill whenever the user asks to update, sync, reconcile, rewrite, fill gaps in, or
  build from scratch their LinkedIn profile — especially when the source of truth is a resume,
  CV, biography system, another platform, or just a pile of unsorted material (e.g. "make
  LinkedIn match my 104 resume", "add this paper to LinkedIn", "my LinkedIn is out of date",
  "rewrite my headline", "review my profile", "optimize my About section", "here's my resume
  and some papers, build me a LinkedIn profile"). Requires the claude-in-chrome MCP tools (computer, navigate,
  find, browser_batch, tabs_context_mcp) to already be loaded/available in the session — if
  they are deferred, load them with ToolSearch first.
compatibility: Requires claude-in-chrome MCP tools (computer, navigate, find, browser_batch, tabs_context_mcp). Assumes the user is already logged into LinkedIn in the driven Chrome profile.
---

# LinkedIn Profile Editor (via claude-in-chrome)

This skill covers three layers of a LinkedIn profile editing task, and most real requests
need at least two of them:

- **Where the content comes from, if there's no ready source of truth yet** — the user has a
  pile of resumes/papers/repos/chat-typed facts but nothing structured. Read
  `references/material-intake.md` for how to draft from that without needing a formal fact
  database first.
- **What the profile should say** — positioning, headline/About structure, what to prune,
  section-by-section benchmarks. Read `references/positioning-framework.md` for the judgment
  layer (deciding content) and `references/section-benchmarks.md` for the structural/data
  layer (character budgets, checklists, what "good" looks like per section).
- **How to actually get it onto the live page safely** — the claude-in-chrome mechanics,
  and the LinkedIn-specific UI traps that will otherwise cost you a retyping cycle or silently
  overwrite something the user cares about. Read `references/mechanics.md` before touching
  the browser.

## How to sequence a real task

1. **Figure out what's actually being asked.** "Update my LinkedIn" after a resume/dossier
   change is a *reconciliation* task (diff against a source of truth, mechanics-heavy).
   "Rewrite my headline" or "review my profile" is a *positioning* task (judgment-heavy,
   `positioning-framework.md` first). "Here's a pile of my papers/resume/repos, build me a
   profile" is a *materials-intake* task — no source of truth exists yet, so
   `references/material-intake.md` comes first, before positioning or mechanics. Most sessions
   are some mix of these — know which one dominates before you start so you're not defaulting
   into a full section-by-section rewrite when the user only wanted three facts added, or
   asking for a formal fact file when the user just wants to hand you a stack of PDFs and get
   a draft back.
2. **If there's no source of truth yet**: follow `references/material-intake.md` to collect
   whatever the user has and draft from it, then get their sign-off on the draft — *then*
   treat the confirmed draft as the source of truth for step 3 below.
3. **If it's a reconciliation task** (source of truth already exists, confirmed or otherwise):
   read it first, know exactly what's changing before opening any modal, then follow
   `references/mechanics.md` for the actual editing mechanics (bilingual tabs, the
   headline-overwrite trap, dropdown handling, the text-corruption pattern, save/verify
   discipline).
4. **If it's a positioning/rewrite task**: work through `references/positioning-framework.md`
   for what should change and why, check the relevant section against
   `references/section-benchmarks.md`, get the user's sign-off on the actual wording (this is
   public, permanent content — don't surprise someone with a rewritten headline they haven't
   seen), *then* go to `references/mechanics.md` to actually place it.
5. **Sensitive or ambiguous facts** (compensation, an NDA'd client name, an unverified claim,
   anything the user hasn't explicitly approved the wording for) get surfaced and confirmed
   before they go on a public profile, regardless of which layer the task started in.

Don't skip straight to typing because a task sounds mechanical — a "just add this one
Experience entry" request still benefits from a quick positioning check (does this entry's
framing match how the rest of the profile is positioned?) and still needs the mechanics
discipline (bilingual save, headline-overwrite trap) to avoid a bad surprise on save.
