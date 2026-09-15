# Mechanics: driving LinkedIn's edit UI via claude-in-chrome

Load this file whenever the task involves actually clicking, typing, or saving on
linkedin.com — as opposed to just deciding what content should go where (see
`positioning-framework.md` and `section-benchmarks.md` for that layer). Some of what breaks
here isn't actually about LinkedIn — it's `computer-use-discipline.md`, the base-layer
failure modes of claude-in-chrome itself (text-drop corruption, CJK-escape mistakes, native
dropdowns, frozen-window diagnosis). This file cross-references that one rather than
repeating it; read both when you're deep in an editing session.

You are editing a real person's live LinkedIn profile through browser automation. Every
click and keystroke lands on the actual page — there is no draft/preview mode for most
fields, and some saves trigger a "share to network" prompt that would post publicly if you
click through it by accident. Move deliberately, verify before you save, and never assume a
field looks the way you typed it — LinkedIn's inputs corrupt text in specific, recurring ways
(see "The text-corruption problem" below), so verification is not optional paranoia here, it
is the actual failure mode you will hit almost every session.

## Before you start

1. Load the claude-in-chrome tools if they're deferred: `ToolSearch` with
   `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__find,mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__get_page_text`.
2. Get the current tab context and confirm you're on `linkedin.com/in/<handle>/` and logged
   in as the profile owner, not viewing someone else's profile.
3. If you're reconciling against a source of truth (a resume system, a dossier, a CV), read
   that source *first* and know exactly which facts you're about to add or change before you
   open any LinkedIn edit modal. Don't improvise facts while you're inside the modal.
4. If a fact is ambiguous, sensitive (compensation, an NDA'd client name, an unverified
   claim), or the user hasn't explicitly approved the wording, surface it and ask before
   typing it into a public profile — this is an irreversible-adjacent action (LinkedIn shows
   edit history to nobody, but it's public the moment you save).
5. **If you're about to make several edits in one sitting, turn off broadcast before you
   start, not after you've already tripped the prompt a few times.** LinkedIn's Settings →
   Visibility has a "Share profile updates with your network" toggle; switching it off before
   a multi-section editing pass means you don't have to catch and dismiss the "share to
   network" interstitial after every single save (see "Saving, and the share-to-network
   prompt" below for what happens if you forget). Remember to mention to the user that you
   turned it off, and offer to turn it back on when the editing pass is done — it's their
   setting, not a permanent default to silently leave changed.

## Where things live and how to get there

Sections sit in a fixed order down the profile page:
`頭像/Cover → 姓名/頭銜(headline) → 關於(About) → 精選(Featured) → 動態(Activity) →
工作經歷(Experience) → 教育背景(Education) → 出版作品(Publications) → 榮譽獎項(Honors) →
專案(Projects) → 已連結的 App → 技能(Skills) → 組織(Organizations)`.

The fastest way to reach a section is `find` with a query like `"出版作品 Publications
section heading"` — it returns a ref you can `scroll_to`. Manual scrolling on a long profile
is slow and easy to overshoot; don't do 10+ blind scroll ticks guessing where a section is.

Each section has a `+` (add) and pencil (edit-all) icon in its header. Clicking `+` on
Experience/Projects/Publications opens a "新增 X" modal at a dedicated URL
(`/edit/forms/<type>/new/`). Clicking the pencil on an *existing* entry opens
`/edit/forms/<type>/<id>/`.

Skills work a little differently: the About-page widget only shows the 3 "Top Skills" a
person has pinned, but the full skill list (often 20–30+ entries, auto-populated from skill
tags attached to individual Experience/Project entries) lives at a dedicated
`/details/skills/` page. Before concluding a profile's Skills section is "empty," check that
page directly — a thin Top-Skills widget does not mean the underlying skill inventory is
thin.

## Which sections are bilingual, and which are not

This is the single most important structural fact about editing a profile with more than one
display language, and it is not obvious until you open the modals and look:

- **About, Headline, Experience (position) entries — real per-language tabs.** The edit
  modal has a "Chinese (Simplified)" tab (the primary profile language, which despite the
  label may actually hold Traditional Chinese content — check what the profile owner
  actually uses) and an "English" tab. These are **independently stored drafts**, not one
  field with live translation. If the profile's primary language isn't English, you must
  fill and save *both* tabs for a bilingual profile — filling only one leaves the other stale
  or duplicated from whatever it last had.
- **Projects and Publications — no language tabs at all.** There is exactly one title field,
  one description field. Whatever you type is what every viewer sees regardless of their
  interface language. Don't go looking for a language switcher here — it doesn't exist, and
  don't tell the user you'll "do the English version" of a Publications entry as if it's a
  separate step, because there isn't one.
- **Featured links and Skills — also no language tabs.** Same as Projects/Publications: one
  field, one language, no toggle.

When you're not sure which category a section falls into, open the "新增/編輯" modal and
look for a tab bar under the modal title before you type anything.

## The tab-switch-discards-your-edit trap

Switching from the "Chinese (Simplified)" tab to "English" inside a position/About modal is
a **full page navigation** (the URL gains `?language=en&country=US`), not a client-side tab
swap. Any unsaved text in the tab you're leaving is gone the instant you click the other tab
— there is no "are you sure" prompt, and it doesn't autosave.

The safe procedure is: fill and click 儲存 (Save) on the Chinese tab completely, wait for the
save to register, then reopen the entry, switch to English, fill, and save that
independently. Never plan to "fill both tabs, then save once" — that workflow silently loses
the first tab's work, and you often won't notice until you reload the page later and find the
old content still there.

## The headline-overwrite trap

When you add a new Experience/position entry, scroll down in the "新增職務" modal past the
description field and you'll usually find a **"更新個人檔案頭銜"** (update profile headline)
block with two radio options: the newly auto-generated headline (built from the title + org
you just typed) and the profile's *existing* headline. The auto-generated option is
pre-selected by default.

If the person has a carefully written, curated headline (a "|"-delimited multi-clause one is
common — see `section-benchmarks.md` for why that structure is deliberate, not accidental),
saving with the default selection silently replaces it with the generic "<title> at <org>"
string. **Check this radio group every single time you add a position**, even if you checked
it on the previous position in the same session — it resets per-entry, and it is easy to
scroll past without noticing because it's below the fold in a tall modal.

If you do overwrite it by mistake: the headline itself is editable directly via the pencil
icon next to the name (`/edit/intro/`), and — this is the part that bites people — the
headline there is *also* split across a Chinese/English tab pair the same way About is, so
fixing it means retyping the full headline in both tabs, not just one.

## Filling fields without corrupting them

The text-drop corruption pattern, the CJK-escape-from-memory trap, and native `<select>`
handling are **generic claude-in-chrome behaviors, not LinkedIn-specific ones** — see
`computer-use-discipline.md` for the full technique (chunked typing, zoom-verify cadence,
the double-click-and-retype recovery pattern, and why a misremembered `\uXXXX` escape is a
different failure mode than a dropped character). Apply that discipline to every field on
this site; nothing about LinkedIn's fields makes them exempt.

The one LinkedIn-specific wrinkle: this corruption shows up in plain URL fields just as often
as in prose fields, so don't assume a "just paste a link" step (Featured/Publications/Projects
media links) is safe to skip verification on.

## Native dropdowns (month/year, etc.)

Date-of-month and year dropdowns on Experience/Projects/Publications forms are native HTML
`<select>` elements — see `computer-use-discipline.md` for the general type-ahead technique
that works reliably here (coordinate-clicking the rendered option does not).

Free-text date fields that show a `mm/dd/yyyy` placeholder (seen on Publications) are
sometimes plain text inputs, not native pickers — typing digits without slashes just
concatenates raw digits. If a typed date produces a red "請輸入有效的日期" validation error
that doesn't clear even after the text looks right, stop fighting the text input and use the
calendar-icon picker instead: click the small calendar icon at the field's right edge, use
the `‹`/`›` arrows to reach the right month, then click the day number directly.

## Adding a link/media to a Project, Publication, or Featured item

Projects, Featured, and some Experience entries support a "多媒體" (media) section with "新增
連結" (add link). Pasting a URL and clicking 新增 sometimes returns "系統無法為這個連結產生
預覽" (couldn't generate a preview) on the first attempt even for a live, reachable URL — this
appears to be a transient fetch failure on LinkedIn's side, not a real problem with the URL.
**Retry the same URL once** (click 新增 again) before concluding the link can't be previewed;
it frequently succeeds on the second attempt and fills in a title/thumbnail automatically. If
it keeps failing after 2 retries, you can still save the link with the auto-filled name field
left as a plausible URL-derived string.

Also watch for the modal's link-input field itself coming up empty after you click "新增連結"
from the section's `+` menu — the click sometimes registers before the modal has finished
mounting, so the subsequent `type` lands nowhere. If a `zoom` check on the URL field shows it
blank right after you typed into it, don't assume the type silently corrupted to nothing —
click into the field again and retype; this is a modal-timing issue, not the character-drop
issue described above.

## Adding a skill

The "新增技能" (add skill) flow has a required step that's easy to miss: after typing the
skill name and clicking 儲存, LinkedIn shows a **"請說明您使用此技能的情境"** (explain the
context you used this skill in) panel requiring at least one associated Experience,
Education, or Project entry to be checked before the skill can actually be saved. Pick
whichever associated item is most directly relevant — this context is what LinkedIn shows
under the skill entry, so a well-chosen association (not just the first checkbox) makes the
skill list itself more legible to anyone who clicks into it.

If you type a skill name and a dropdown suggestion appears matching an *existing* skill (e.g.
you type "Human-Computer Interaction" and LinkedIn suggests the already-present "人機互動"),
don't click that suggestion if your intent is to add a genuinely separate bilingual entry —
clicking it will just re-select the existing skill instead of creating the new one you meant
to add. Keep typing past the dropdown and save your own text as-is.

## Saving, and the share-to-network prompt

After saving certain Experience additions, LinkedIn shows a "職位已新增！下一步，請將此更新
分享到人脈網" interstitial with a pre-drafted public post. **Do not click 下一步 (Next) unless
the user explicitly asked to post about it** — click 略過 (Skip). Posting to the network is a
publish action with real reach; treat it the same as any other "send/publish" action that
needs explicit sign-off, not a default step in "adding an experience entry." (See "Before you
start" above for disabling this prompt proactively for a whole editing session.)

## If the browser window looks frozen or screenshots come back tiny/blank

This is a generic claude-in-chrome/OS window-state issue, not a LinkedIn page bug — see
`computer-use-discipline.md` for the diagnosis and recovery steps, including the specific
gotcha that content typed just before the glitch may not have actually saved.

## Bilingual-sync workflow, end to end

When the ask is "make LinkedIn match X" for a section that *does* have language tabs:

1. Open the edit modal, confirm the Chinese tab is active, read the current content in full
   (scroll/zoom through it, don't trust the truncated inline preview on the profile page).
2. Diff it against the source of truth. Decide the minimal edit — for long fields (About),
   prefer surgical select-and-replace of just the stale sentence over deleting and retyping
   the whole field, using the character-offset technique above to land the selection
   precisely; retyping a whole paragraph multiplies your corruption-recovery surface area for
   no benefit when only one sentence changed.
3. Verify the whole field once more, save the Chinese tab, confirm the success toast.
4. Reopen the entry (the edit icon on the now-saved entry, not a fresh "add new"), switch to
   English, and repeat steps 1–3 for that tab independently. Do not assume the English tab
   needs the *same* diff — it started from its own drafted content and may have other stale
   spots.
5. Do a final pass reloading the live profile page (not the edit modal) and reading the
   rendered text for both language settings if the user can toggle "檔案語言" — this catches
   anything that looks fine inside a modal's textarea but renders oddly on the actual page.
