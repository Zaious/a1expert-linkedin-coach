# Section benchmarks: what "good" looks like, section by section

Load this file for concrete character budgets, structural checklists, and benchmark data
when auditing or rewriting a specific section. Pair with `positioning-framework.md` for the
judgment calls about *what* to say; this file is more about *how much* and *in what shape*.

Adapted from the `linkedin-profile-optimizer` skill in
[sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) (MIT-licensed,
actively maintained, large-scale usage — the most substantial open-source LinkedIn-skill
project found as of 2026-09). The benchmark figures below come from that project's cited
research; treat them as directional industry data, not guaranteed outcomes for any specific
profile. Stripped of anything specific to that project's own backend (it uses third-party
scraping/scheduling APIs this skill doesn't use, since this skill drives the real UI directly
via claude-in-chrome instead).

## The nine components, pass criteria

| # | Section | What "pass" looks like |
|---|---------|----------------------|
| 1 | Photo | ≥400×400px, face fills roughly 60% of frame, recent (roughly within the last few years), natural lighting, approachable expression |
| 2 | Banner | 1584×396px, any text sits in the right two-thirds (the left third is often covered by the profile photo on mobile), high contrast, communicates a value proposition rather than being purely decorative |
| 3 | Headline | Uses most of the ~220-character budget; multi-clause structure (see `positioning-framework.md`) rather than a single job title |
| 4 | About | Roughly 200–300 words, first person, hook that survives the "…see more" truncation — the first **265–275 characters** are what's visible before a reader has to click, so the opening has to work standalone |
| 5 | Featured | A handful of items (3 is a common target), each chosen deliberately rather than left to whatever LinkedIn auto-suggests, with a thumbnail/preview that actually renders (see `mechanics.md` for the link-preview retry quirk) |
| 6 | Experience | Bullets pair an action with a concrete outcome rather than listing responsibilities; each role has enough associated skills tagged that the role itself surfaces in skill-based search |
| 7 | Skills | A broad underlying list (not just the 3 pinned "Top Skills" — see `mechanics.md` for where the full list actually lives), with the highest-leverage ones pinned to the top; skills central to the person's stated positioning (e.g. named in the headline) should not be missing from the list entirely — that's a silent search-visibility gap |
| 8 | Custom URL | `linkedin.com/in/firstnamelastname`-style, not the default auto-generated hash |
| 9 | Recommendations | A few recent, specific ones (naming an actual project or skill) rather than generic praise, ideally from more than one context (manager, peer, client) |

## Why this matters beyond "looking nice"

The underlying claim (per the source project's cited research) is that profiles matching
this checklist get meaningfully more profile views and convert visitors (to connections,
replies, interview requests) at a noticeably higher rate than resume-style profiles that
default to minimal effort on Featured/Skills/custom URL. The specific multipliers are
industry benchmark estimates, not a promise for any individual profile — use them as a reason
to actually do the unglamorous parts (claiming a custom URL, filling Featured) rather than as
a number to cite verbatim to the profile owner.

Two structural points worth internalizing rather than just following as a checklist item:

- **Featured is usually neglected**, which is exactly why filling it well is disproportionately
  effective — it's one of the few sections where doing the obviously-correct thing is still a
  differentiator because most profiles skip it.
- **A thin Skills list undermines search-based discovery even when the rest of the profile is
  strong** — a recruiter or collaborator filtering by a specific keyword will not find a
  profile whose headline claims that expertise but whose Skills section never explicitly lists
  it. Cross-check the headline's own claimed specialties against the Skills list as a
  matter of course whenever either one is being edited.

## Headline formula, in practice

`[What You Do / Vision] | [Who You Help / Core Niche] | [Distinguishing Result or Background]`

Fill close to the full character budget — a short, single-clause headline is leaving free
SEO surface area unused. Multiple pipe-delimited clauses each carrying a different searchable
term (a technology, a domain, a methodology) is the intended shape, not a sign of an
unfocused headline.

## About section: seven-part shape

A good About section generally moves through: a hook that stands alone in the pre-truncation
window → the core problem/theme the person operates in → their specific angle or method on
it → concrete evidence (a result, a body of work, a credential) → how they think about the
work → what they're currently focused on or open to → a low-pressure closing line. Not every
About needs all seven beats explicitly, but a section that's missing the hook or the concrete
evidence beats is usually the one that reads as generic.

Line breaks matter more than they seem like they should — a wall of unbroken text reads as
effort-minimizing even when the content itself is strong; breaking into short paragraphs
substantially changes how "considered" the section feels on a skim.

## Featured section: match the content to the goal

What belongs in Featured depends on what the profile is *for* (see the "audience" question in
`positioning-framework.md`):

- **Attracting clients/consulting work**: a lead magnet or case study with a visible result,
  plus something that makes booking a conversation easy.
- **Job seeking**: portfolio pieces, best work samples, a strong-performing post if one exists.
- **Building authority/thought leadership**: best long-form content, any media/podcast
  features, a way to keep following the person's output (newsletter, blog).

Don't default to whatever LinkedIn auto-populates (usually just the most recent posts) — a
Featured section that's been deliberately curated for the actual goal reads very differently
from one that's just "whatever happened to be recent."

## Experience: bullets and skill tagging

Each bullet: `action verb + specific, ideally quantified outcome`. "Built a system that does
X" is weaker than "Built a system that reduced X from A to B" whenever a real number exists —
but never invent a number that isn't real; an honest qualitative outcome beats a fabricated
metric every time (see the fabrication limit in `positioning-framework.md`).

Tag enough skills against each role that the role itself becomes discoverable through
skill-based search, not just through reading the bullet text. This is also where a large
fraction of a profile's overall Skills inventory actually accumulates (see `mechanics.md`) —
skill tags added while editing Experience/Projects entries are what LinkedIn aggregates into
the full Skills list, so this isn't a separate chore from writing good bullets, it's a
byproduct of doing it with the skill-tagging field filled in rather than left blank.
