# Computer-use discipline: driving any web form via claude-in-chrome

This file is platform-agnostic. Nothing here is specific to LinkedIn, 104, or any other
site — it's the recurring failure modes of claude-in-chrome's `computer`/`type`/`screenshot`
tools themselves, observed across multiple live-profile-editing skills. If you're building or
using a skill that fills in web forms in someone's real, logged-in browser session, this is
the base layer underneath whatever site-specific quirks that skill also documents.

**Canonical copy of this file lives in `claude-linkedin-profiler/references/`.** Other local
skills (e.g. `job104-resume-editor`) reference it by path rather than duplicating it. If this
content is ever split into a separately-published repo per skill, each published repo should
carry its own copy — don't leave a cross-repo path reference in anything meant to run
standalone.

## The text-corruption problem

The single biggest source of wasted turns in any browser-form-filling session is retyping
text that came out wrong. Text inputs (single-line fields and multi-line textareas alike)
exhibit a specific, repeatable corruption when driven via `type`: **individual characters get
dropped**, and this happens disproportionately to the **second letter of a doubled pair**
(`Embedding` → `Embeding`, `conference` → `conerence`, `building` → `buiding`, `science` →
`sciece`). It is not random typo noise — it is a systematic dropped-repeat-key artifact of
fast synthetic typing, and it will happen on nearly every field longer than a few words if you
type the whole string in one `type` call. It shows up in plain URL fields just as often as in
prose fields, so don't assume a "just paste a link" step is safe to skip verification on.

The reliable pattern:

1. **Type in small chunks** — word by word for anything you care about getting right, using
   a separate `key: space` action between words rather than embedding the space in the typed
   string. (Spaces embedded in longer typed strings are the *other* thing that reliably goes
   missing, especially right after a `double_click`-select-then-retype.)
2. **Zoom-verify after every few words**, not just at the end. Use the `zoom` action on the
   region containing the field — `region: [x0, y0, x1, y1]` in viewport pixels from a recent
   screenshot — and actually read the returned text back character by character before
   moving on. Catching a drop three words later is a two-second fix; catching it after the
   whole paragraph is done means re-deriving where the missing letter belongs.
3. **When you find a corrupted word**, `double_click` it to select the whole word (this
   usually works cleanly on a single mis-typed word), then retype the correct word. Watch out
   for two follow-on issues this specific fix pattern causes:
   - The double-click selection typically does **not** include the trailing space, so
     retyping the word alone will glue it to the next word (`Embedding` + `Design` →
     `EmbeddingDesign`). Always check the boundary after the fix and add back a `space` key
     press if needed.
   - If double-click grabs the wrong neighboring word, don't fight it with more double-clicks
     at slightly different pixels — click once to place the cursor at a landmark you can see
     clearly (end of field, or right after a distinctive character), then use `key: Right`
     or `key: Left` with `repeat: N` to walk to the exact character offset you counted by
     hand, and edit there. This is slower per-fix but stops the wild-goose-chase of guessing
     coordinates.
   - If a field has accumulated more than 2–3 corruptions, don't keep patching piecemeal —
     select-all (`ctrl+a`), delete, and retype the whole field fresh in the word-by-word
     pattern above. It's faster than untangling compounding fixes.
4. **After you believe a field is correct, do one final read-through** from `Home` to `End`
   (via `key` actions, then a full-width `zoom`) before you click Save. A field that looked
   right mid-edit can still have a stray issue at a boundary you didn't zoom into.

This same corruption shows up in single-character inline edits too — if you're inserting one
character by hand (say, a missing "d"), count the offset from a `Home`/`End` anchor rather
than eyeballing pixel position; miscounting by one character is common and produces a
different, equally wrong result (`Embeding` → `Embedidng` instead of `Embedding`).

## Don't hand-type CJK or symbol characters from memory as escapes

**Don't hand-type CJK or symbol characters as `\uXXXX` escapes from memory** inside a `type`
call's text — Unicode code points for look-alike characters (e.g. 兼 "concurrently" vs 兵
"soldier", or 陪 "accompany" vs 陰 "shade") are easy to misremember and produce a real word
that is simply wrong, which reads as correct at a glance and won't show up as visual
"corruption" in a zoom check. This is a **different failure mode from the character-drop
pattern above** — it produces valid-but-wrong output, not garbled output, so the zoom-verify
habit that catches drops won't catch this. Type the literal character in the tool call's text
argument instead of an escape sequence when you have a choice, and when you must reference an
uncommon character, copy it from source material rather than typing a code point from memory.

## Native `<select>` dropdowns

Native HTML `<select>` elements (date pickers, category pickers, any browser-rendered
dropdown) often don't respond reliably to coordinate-clicking the option text after opening —
the click lands on the OS-rendered popup, which the extension can't always hit-test. The
reliable method: click the dropdown to focus it, then use `key` actions to type the target
value's leading characters (e.g. `"5"` for May, or `"2"`, `"0"`, `"2"`, `"6"` in sequence for
2026) followed by `key: Return`. This uses the browser's native type-ahead-select behavior
instead of trying to click a rendered option.

## If the browser window looks frozen or screenshots come back tiny/blank

A `screenshot`/`zoom` call that times out (`CDP sendCommand "Page.captureScreenshot" timed
out`) or returns a suspiciously small image (well under the real viewport size) usually means
the Chrome window has been minimized, moved off-screen, or lost focus to another app — this
is an OS-level window-state issue, not a page bug. Ask the user to bring the Chrome window
back to the foreground/normal size, then retry the screenshot; don't attempt further clicks
against coordinates computed from a screenshot you know is bad, since you'll be clicking
blind. After recovering from this state, don't assume the last thing you typed before the
glitch actually saved — re-check that field once the window is back, since content typed just
before a window-state failure has been observed to silently not persist.

## Verify against a reload, not against the editor's own state

After saving, verify the *live* rendered page — reload it, don't trust the editor modal's own
post-save appearance. An editor can show a field as saved while the underlying value differs
from what actually rendered (stale client-side state, a save that silently partially failed).
This matters most for the fields you spent the most effort getting exactly right — the ones
most worth re-checking are the ones you fixed via the corruption-recovery pattern above.
