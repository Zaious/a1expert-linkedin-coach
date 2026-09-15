# Material intake: drafting from whatever the user hands you

Load this file when there's no ready-made "source of truth" yet — the user wants their
profile updated or rewritten but hasn't handed you a clean, structured set of facts to
reconcile against. This is the on-ramp for someone who doesn't run a personal biography
system: they just have a pile of stuff.

This is deliberately lightweight. It is **not** a structured fact database with provenance
tracking, dedup logic, or a formal schema — that's a materially bigger, different kind of
tool. This is a one-shot draft-and-confirm pass: collect whatever the user has, draft
something grounded in it, let them correct it, then hand the confirmed result to
`mechanics.md` (LinkedIn) or the 104 skill's equivalent to actually type in.

## What counts as material

Whatever the user actually has, in whatever shape it's in — don't ask them to reformat
anything first:

- An existing resume/CV file (PDF, Word, plain text)
- An autobiography, self-introduction, or "about me" doc
- Papers/publications (a list, or the PDFs/links themselves)
- Project repo links, or just the repo names if you can look them up
- An existing LinkedIn/104 profile export or just the live profile itself as a starting point
- Facts typed straight into chat, unstructured ("oh also I did X in 2024, forgot to mention")

Don't block on completeness. If the user hands over three things and says "start with this,"
start with three things — draft what you can support and flag gaps rather than waiting for a
complete picture.

## Drafting from it

1. Read everything handed over before drafting anything — don't draft section-by-section as
   material trickles in, since an early section can end up contradicted by something read
   later.
2. Draft in the target section shapes (see `section-benchmarks.md` for LinkedIn's, or the
   104 skill for 104's card structure) but stay inside what the material actually supports.
   A vague or thin source produces a modest, honest draft — not a padded one. If the
   positioning framework's reframing move (`positioning-framework.md`) would require implying
   scale or authority the material doesn't back up, don't make that leap silently; flag it as
   a question instead of resolving it yourself.
3. **It doesn't need to be perfect on the first pass.** The normal, expected workflow is: you
   draft, the user reads it and tweaks a few words themselves — the same way any other
   Claude-drafted text gets a light human pass before it ships. Optimize for "a good enough
   draft the user can correct in one skim," not for extracting a provably complete fact set
   before you're allowed to write anything.
4. Where the material is genuinely ambiguous or missing something a section needs (a date, a
   venue, which of two similar projects a claim belongs to), leave a visible placeholder or a
   direct question rather than guessing silently — a guess that's wrong and unflagged is much
   more expensive to catch later than an obvious gap.

## The confirmation step is not optional

Before anything from this draft goes anywhere near `mechanics.md` (i.e. before it's typed
into a live, public page), show the user the actual drafted text — not a summary of what
you're about to write, the text itself — and get a real go-ahead. This is where the user's
own light editing pass happens. Treat this the same as any other "public, permanent content"
sign-off already required elsewhere in this skill; a materials-intake draft doesn't get a
lighter confirmation bar just because it started from messier input.

## What this deliberately doesn't do

It doesn't persist a reusable fact store across sessions, track which source a given claim
came from, or reconcile against a prior draft's history — if a later session needs to update
the same profile again, it starts a fresh intake pass (or reconciles against whatever the live
profile already says, which is its own record). If a user's needs grow into wanting that —
a durable, cross-platform fact base with provenance — that's a different, larger project, not
a scope creep of this one.
