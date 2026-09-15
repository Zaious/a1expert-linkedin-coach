# Positioning framework: deciding what a profile should say

Load this file when the task is "what should this profile actually say" — before opening
any edit modal, and especially before rewriting a headline, About section, or deciding what
to prune from Skills/Experience. This is a decision framework for judgment calls, not a
copy-paste template; use it to reason about a specific person's specific background, not to
generate generic-sounding output.

Adapted from the profile owner's own earlier work on this problem
([a1expert-linkedin-coach](https://github.com/Zaious/a1expert-linkedin-coach)), which framed
LinkedIn optimization as B2B positioning strategy rather than resume formatting. The voice
here is intentionally blunt — that was a deliberate choice in the source material, not
something softened for this reference.

## The core move: stop translating job titles, start naming the meta-skill

The most common failure in a technical person's profile is describing tasks instead of the
capability underneath them. The fix isn't better adjectives — it's finding what the task was
actually *training*, and naming that instead:

- Managing an open-source community → decentralized governance / contributor coordination
- Patent or legal engineering background → complex-system compliance and defense
- "I build AI agents" → "I architect AI systems for human adoption"
- "Prompt Engineer" → "AI Governance Architect" / "Fractional Chief AI Officer" (when the
  work actually supports that framing — see "Don't hallucinate a positioning" below)

This is a paradigm shift from *doer* to *architect*: not a rebrand, a genuine reframing of
what the work demonstrates. Apply it by asking, for each significant piece of experience,
"what durable capability did this actually build, independent of the specific
tools/technologies involved?"

## Ruthless pruning — and its limit

Not all experience deserves a place in the primary narrative. Two pruning rules:

- **Rule of obsolescence.** If the *current* frontier AI can do the task trivially, it doesn't
  belong in the headline positioning — it can still be true and even still be work the person
  does, but it shouldn't be what defines them to a reader skimming in five seconds.
- **Rule of relevance.** Side projects and hobbies that don't build B2B trust for the target
  audience dilute rather than enrich a profile, even when the person is personally proud of
  them. This is about the *profile's* job (fast, credible signal to a specific audience), not
  a verdict on the work's intrinsic worth.

**The limit on pruning: never prune past what's true.** This framework is about emphasis and
framing — which true things go in the headline versus lower down versus not at all — never
about inventing capability that isn't there. If a rewrite would require implying experience,
scale, or authority the person doesn't actually have, that's not positioning, that's
misrepresentation, and it's also a bad bet: LinkedIn is a public, permanent, searchable
record that recruiters, collaborators, and the person's own future self will all read against
the same facts later. See the "no fabrication" discipline that should already govern any
resume/biography reconciliation work this profile is part of — it applies here identically.

## Don't hallucinate a positioning that outruns the evidence

If someone's actual background is thin or scattered relative to a stated goal (e.g. they want
"Principal Architect" positioning off entry-level, disconnected task experience), the honest
move is to say so plainly and propose a realistic intermediate positioning — not to write
copy that papers over the gap. A profile that oversells gets exposed in the first real
conversation it generates; a profile that's honestly positioned one step below the ultimate
goal, with a visible trajectory toward it, survives scrutiny and still does its job.

## Structural formulas

- **Headline** (up to ~220 characters): `[Vision/Mission] | [Core Niche Expertise] | [Unique
  Differentiator]`. Treat it as boolean-search SEO for the specific audience you want finding
  you, not as a job title. A multi-clause, "|"-delimited headline using most of the character
  budget is a deliberate pattern, not clutter — see `section-benchmarks.md` for the
  character-budget data behind this.
- **About**: structure as an implicit pitch, not a diary — state the problem the audience
  actually has, position the person as the answer to it, close with a soft opening rather than
  a hard sales CTA. Lead with a hook that survives LinkedIn's "…see more" truncation (see
  `section-benchmarks.md` for the exact character count that matters).
- **Experience bullets**: impact and scale, not day-to-day duties. Every bullet should answer
  "so what changed because of this," not "what did I spend time doing."
- **Skills**: pin the highest-leverage strategic/architectural keywords at the top; don't let
  foundational/commodity skills crowd out the ones that actually differentiate. This doesn't
  mean deleting real skills wholesale — see `section-benchmarks.md` for why a broad underlying
  skill list still matters even when only a few are pinned prominently.

## Tactical platform hygiene (do this before or during a big rewrite pass)

These are cheap, easy to forget, and easy to do wrong if left until "later":

- **Custom URL**: claim `linkedin.com/in/firstname-lastname` (or similar) instead of leaving
  the auto-generated hash suffix — this is both a legibility and a credibility signal.
- **Turn off update broadcasting before a multi-section edit pass.** See
  `mechanics.md` → "Before you start" for exactly where this toggle lives and why it matters
  mechanically, not just tactically — without it, a bulk edit session either spams the
  person's network with a string of individual "updated their profile" notifications, or
  forces you to manually dismiss a share-prompt after every single save.
- **Visual anchor**: profile photo and banner should read as consistent with the stated
  positioning — a generic default banner or an outdated photo undercuts an otherwise strong
  rewrite.
- **Connection requests**: never send LinkedIn's default blank invite when the goal is
  relationship-building; a one-line note with actual context converts and reads very
  differently from a blank request.

## When goals and audience aren't yet specified

Before doing a serious rewrite pass, it's worth knowing (even informally): who is this
profile trying to reach, and what should that reader conclude in the first five seconds? A
rewrite optimized for "impress AI-agent-space collaborators" and one optimized for "land a
specific enterprise-architect role" pull the headline and About in different directions even
off the identical underlying facts. If this isn't obvious from context, it's worth a quick
check-in rather than guessing — the framing decision has more leverage on outcome than any
single sentence-level edit.
