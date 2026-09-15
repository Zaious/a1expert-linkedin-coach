---
name: linkedin-profile-editor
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
  task is deciding content, not just typing it in.
  Use this skill whenever the user asks to update, sync, reconcile, rewrite, or fill gaps in
  their LinkedIn profile — especially when the source of truth is a resume, CV, biography
  system, or another platform (e.g. "make LinkedIn match my 104 resume", "add this paper to
  LinkedIn", "my LinkedIn is out of date", "rewrite my headline", "review my profile",
  "optimize my About section"). Requires the claude-in-chrome MCP tools (computer, navigate,
  find, browser_batch, tabs_context_mcp) to already be loaded/available in the session — if
  they are deferred, load them with ToolSearch first.
compatibility: Requires claude-in-chrome MCP tools (computer, navigate, find, browser_batch, tabs_context_mcp). Assumes the user is already logged into LinkedIn in the driven Chrome profile.
---

# LinkedIn Profile Editor (via claude-in-chrome)

This skill covers two layers of a LinkedIn profile editing task, and most real requests need
both:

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
   `positioning-framework.md` first). Most sessions are some mix of both — know which one
   dominates before you start so you're not defaulting into a full section-by-section rewrite
   when the user only wanted three facts added, or typing literal dossier text into a headline
   when the ask was actually "make this land better."
2. **If it's a reconciliation task**: read the source of truth first, know exactly what's
   changing before opening any modal, then follow `references/mechanics.md` for the actual
   editing mechanics (bilingual tabs, the headline-overwrite trap, dropdown handling, the
   text-corruption pattern, save/verify discipline).
3. **If it's a positioning/rewrite task**: work through `references/positioning-framework.md`
   for what should change and why, check the relevant section against
   `references/section-benchmarks.md`, get the user's sign-off on the actual wording (this is
   public, permanent content — don't surprise someone with a rewritten headline they haven't
   seen), *then* go to `references/mechanics.md` to actually place it.
4. **Sensitive or ambiguous facts** (compensation, an NDA'd client name, an unverified claim,
   anything the user hasn't explicitly approved the wording for) get surfaced and confirmed
   before they go on a public profile, regardless of which layer the task started in.

Don't skip straight to typing because a task sounds mechanical — a "just add this one
Experience entry" request still benefits from a quick positioning check (does this entry's
framing match how the rest of the profile is positioned?) and still needs the mechanics
discipline (bilingual save, headline-overwrite trap) to avoid a bad surprise on save.
