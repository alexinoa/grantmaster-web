# GrantMaster — Design Brief for the SPA (Lovable)

This is the narrative + visual direction for the GrantMaster web app. Paste it into Lovable alongside
the API contract (`/api/openapi.json` from the box). It tells the design what the product *is*, who
it's for, how it should *feel*, and the concrete style + component + accessibility rules to build to.

> **Golden rule for Lovable:** build a **self-contained** SPA that calls **relative `/api/...`** paths.
> No external CDNs, web fonts, analytics, or Lovable-hosted URLs — the app is served offline by nginx
> on the family's own box (a Linode today, a Raspberry Pi later), often over plain-http Tailscale. Use
> `system-ui` fonts and inline/bundled assets only. Everything must work with no internet.

---

## 0. Creative latitude — build the best design you can

**Treat this brief as direction and guardrails, not a cage.** We are deliberately giving Lovable the
freedom and the liberty to bring its highest craft — to interpret this narrative and deliver the best
design quality it can. You are encouraged to **elevate, surprise, and go beyond these examples**: push
the aesthetics, propose bolder layouts, a richer motion language, more delightful celebration moments,
a more refined type scale — whatever makes the product genuinely excellent and a joy to use.

The specific palette shades, spacing, component styling, and layouts here are a **coherent starting
point**, not a spec to trace. Reinterpret them freely in service of the best possible experience, as
long as the result stays **on-narrative** (calm, trustworthy, celebratory), **coherent** (reads as one
designed system), and respects the small set of things that are genuinely firm:

- The **hard technical / sovereign constraints** in §9 (self-contained, no external calls, relative
  `/api`, same-origin cookie, static output to `web/dist`) — these are load-bearing, not stylistic.
- **Accessibility** (WCAG-AA, never color-alone, light **and** dark, keyboard) — a quality floor.
- **Privacy** (never sample real PII; nothing is public-facing).
- The one product rule: **celebrate, never rank siblings.**

Everything else is yours to make great.

---

## 1. The narrative — what GrantMaster is

GrantMaster is a family's **private, always-on scholarship engine**. It runs on a box the family owns.
Every night it hunts for scholarships and grants their kids can actually win, reads each one, checks
eligibility, drafts essays from the kids' own words, and tracks every dollar in play — then surfaces
only the vetted opportunities, one clear decision at a time.

The emotional arc we're designing for: **overwhelm → calm confidence → momentum → celebration.**
Paying for college is stressful and the scholarship world is noise. This app should feel like a
trusted, tireless ally that has already done the hard part — so the family's job shrinks to *approve,
write a little, and win.* Money found should feel **exciting**; the daily work should feel **light**;
a win should feel like a **genuine celebration**.

It is also quietly **sovereign and trustworthy**: the data never leaves the box, nothing is ever
published, keys and backups are encrypted. The UI should *radiate* that safety without lecturing.

## 2. Who uses it — and the tone

- **The parent / guardian (primary).** The operator. Sets up the family, approves opportunities,
  reads the Money Meter, manages settings. Often on a laptop, sometimes a phone. Wants **clarity,
  trust, and a sense of progress** — "is this working, and what should I do next?"
- **The kid / student (secondary).** The one the money is for. Sees their board, quests, badges,
  streak. Mostly on a **phone**. Wants it to feel like a **game worth playing**, never a chore, and
  **never a competition with a sibling** (celebration, not ranking — this is a hard product rule).

**Voice:** warm, plain-spoken, encouraging, honest. Short sentences. Celebrate real wins; never hype
or fake urgency. Money is serious, so be precise about it — but the surrounding tone is friendly.

## 3. Experience principles

1. **Calm, not cluttered.** One primary action per screen. Generous whitespace. The engine did the
   filtering — don't dump lists; present decisions.
2. **Money is the hero.** The Money Meter (won / in-play / expected value) is the emotional center of
   the dashboard. Make numbers feel big and alive.
3. **Celebrate.** Wins, badges, streaks, and milestones get real moments — motion, color, delight —
   not a toast that vanishes.
4. **Responsive-first, phone-friendly.** Kids live on phones; parents switch devices. Design mobile
   layouts first, scale up to a comfortable desktop.
5. **Trust is visible.** Subtle "stays on your box · never published · encrypted" cues where PII or
   money lives. Auth should feel solid, not fussy.
6. **Accessible by construction.** WCAG AA contrast, never color-alone, full keyboard support,
   light **and** dark. (See §8.)
7. **Sovereign & self-contained.** No external requests, ever. Works offline on a Pi.

## 4. Visual direction

**Mood:** modern, sleek, confident, warm. Think a premium fintech dashboard crossed with the delight
of a well-made game — clean surfaces, one strong accent, expressive data, tasteful motion. Eye-catching
through **hierarchy, color, and a great Money Meter**, not through noise.

### Color

Brand primary is **blue** (the app already uses `#2563eb`); it means "GrantMaster / in-progress / act."
A **warm gold** carries delight (badges, streaks, celebration). Data screens use the reserved
**status palette** below so a color always means the same thing. All values are chosen to pass contrast
in light **and** dark; dark mode is a **selected** set, not an auto-invert.

| Role | Light | Dark | Use |
|---|---|---|---|
| Brand / primary | `#2563eb` | `#3987e5` | primary buttons, links, "in play", active nav |
| Success (won) | `#0ca30c` | `#0ca30c` | won money, wins, positive deltas |
| Warning (blocked) | `#fab219` | `#fab219` | needs an answer / blocked (always + icon + label) |
| Critical (lost/expired) | `#d03b3b` | `#e66767` | lost, expired, destructive actions |
| Delight (badges/streak) | `#eda100` | `#c98500` | badges, streak flame, celebration accents |
| Page plane | `#f9f9f7` | `#0d0d0d` | app background |
| Surface / card | `#ffffff` | `#1a1a19` | cards, sheets, the Money Meter |
| Primary ink | `#0b0b0b` | `#ffffff` | headlines, values |
| Secondary ink | `#52514e` | `#c3c2b7` | labels, secondary text |
| Muted | `#898781` | `#898781` | captions, axis/labels, hairlines `#e1e0d9`/`#2c2c2a` |

**Status colors are reserved** — never reuse them as a decorative/series color, and always pair them
with an icon + text label (never color alone). Map the app's match statuses like this:

- **won** → success green · **applied / editing / approved** → brand blue ("in play") ·
  **proposed** → muted/neutral · **blocked** → warning gold + ⚠ + "needs an answer" ·
  **passed / lost / expired** → muted or critical.

For multi-series charts (source quality, provider ROI), use this **fixed categorical order** (assign in
order, never cycle past 8; a 9th folds into "Other"): blue `#2a78d6`, green `#008300`, magenta
`#e87ba4`, yellow `#eda100`, aqua `#1baf7a`, orange `#eb6834`, violet `#4a3aa7`, red `#e34948` (dark
steps: `#3987e5 #008300 #d55181 #c98500 #199e70 #d95926 #9085e9 #e66767`). Sequential magnitude (the
ROI funnel, any heatmap) = one blue hue, light→dark.

### Typography

`system-ui, -apple-system, "Segoe UI", sans-serif` only (no web fonts — sovereign constraint). Strong
size hierarchy: big confident hero numbers (Money Meter, stat values) in proportional figures; use
`tabular-nums` only where columns must align (tables, axis ticks). Clear H1/H2/label rhythm.

### Layout, shape, motion

- **Radius** ~10–16px on cards, pill/999px on chips and the primary button. **Elevation** soft and
  minimal — a hairline border + a faint shadow; let color and spacing do the work, not heavy shadows.
- **Grid:** a max content width ~1000–1100px on desktop; single-column, thumb-reachable on mobile.
- **Motion:** purposeful and quick (150–250ms). Reserve bigger, joyful motion for **wins and badges**
  (a count-up on the Money Meter, a badge that pops in, a streak flame). Respect
  `prefers-reduced-motion`. Never animate just to animate.
- **Icons:** a single clean line-icon set, bundled (no icon CDN). Emoji are already used for warmth
  (🎓 💰 🏆 🎯 🔥) and are fine as accents.

## 5. Signature components

- **Money Meter (hero).** The dashboard centerpiece: **Won $** (green, count-up), **In play (expected
  value) $** (blue), **Active** count, **Wins** count. Big, alive, the first thing you see.
- **Stat tiles / KPI row.** Value + label + optional delta. Value in primary ink, not the accent color.
- **Kid board.** Per-student list of opportunities: name, **status chip** (color + label), **win-%
  tag**, amount, deadline. Scannable, sortable by deadline/EV. This is where "approve" decisions live.
- **Opportunity / decision card.** One opportunity, its eligibility, deadline, amount, and the primary
  action (Approve / Pass) — a calm, single-decision surface.
- **Quests · Badges · Streak (kid delight).** Weekly quest checklist (derived from real gaps), badges
  that celebrate milestones (announce with motion the moment earned), a daily-spark streak with a
  flame. Warm gold accents. **No cross-kid ranking, ever.**
- **ROI funnel.** findings → opportunities → matches → applied → won, as an ordinal **blue** ramp
  (start no lighter than a 2:1 step) with the spend called out. Sequential, one hue, direct-labeled.
- **Wins ledger.** A celebratory list of awards (🏆 + student + amount).
- **Documents dropzone.** Paste-or-upload material-bank intake, per student, with a clear note on what
  feeds the essay drafter.
- **Provider & backup cards.** Settings surfaces: provider key state (set / not set — never show the
  key), monthly caps; last-backup status + "Back up now". Trust cues here ("encrypted on this box").

For every chart: one axis (never dual-y), a legend whenever ≥2 series (single series needs none),
selective direct labels (not a number on every point), recessive gridlines, and a **hover tooltip by
default**. Provide a table view for any chart.

## 6. Screens & flows (mapped to the API)

Auth model: on load, call **`GET /api/session`** → `{authenticated, needs_setup}`, then route:

- **First-run / claim the box** (`needs_setup: true`) → a welcoming "set your family password" screen.
  (The password itself is set via the box's `/first-run`; the SPA can guide the user there.)
- **Login** (`authenticated: false`) → password screen → **`POST /api/login`** (JSON `{password}` →
  `{ok}` + cookie). Warm, simple, trustworthy; a wrong password is gentle, not alarming.
- **Setup wizard** (replaces the old `/setup` form): a friendly **multi-step** flow — Family → each
  Student → attributes (where you live, need, affiliations, per-kid GPA/scores/major). Uses
  `POST/PATCH /api/family`, `/api/students`, `/api/attrs`. Every field optional except a student name;
  a blank is an honest "we don't know yet," framed reassuringly (the engine turns gaps into questions,
  not guesses). Show progress; celebrate completion.
- **Dashboard** (`GET /api/roi`, `/api/awards`, per-student `/api/gamification/{id}`): Money Meter →
  a section per kid (board + quests/badges/streak) → wins ledger → ROI funnel + source/provider ROI.
- **Documents** (`GET /api/students/{id}/documents`, `POST /api/documents`): the material bank.
- **Providers / Backups** (settings): `GET /api/backup/status`, `POST /api/backup/run`; provider keys.
- **Logout:** `POST /api/logout` (JSON).

Guarded API calls return **401** when the session is gone — the SPA should catch 401 globally and
route back to login.

## 7. Responsive behavior

- **Mobile (kid-first):** single column; the Money Meter and the kid's board/quests dominate; large
  tap targets; bottom-reachable primary actions; charts collapse to their table/summary form or scroll
  horizontally inside their own container (never make the page scroll sideways).
- **Tablet/desktop:** a comfortable centered column (~1000–1100px); two-column panels for
  source-quality / provider-ROI; the wizard gets more breathing room. No dense enterprise tables.

## 8. Accessibility & dark mode

- WCAG **AA** contrast for text and meaningful marks. **Never color-alone** — status always carries an
  icon + label; chart identity carries a legend/direct label.
- Full **keyboard** support and visible focus; semantic HTML; labelled inputs; ARIA where needed.
- **Light and dark** both first-class (use the dark column above; don't auto-invert). Respect
  `prefers-color-scheme` and offer a toggle.
- Respect `prefers-reduced-motion` (drop the celebratory motion, keep the state change).

## 9. Technical constraints for Lovable (must-follow)

- **Relative `/api/...`** for every request; the box's nginx serves the SPA and proxies `/api` to the
  API on the same origin, so the session **cookie** works automatically — **do not** add Authorization
  headers, tokens, or a separate auth store; just `fetch(..., { credentials: 'same-origin' })`.
- **No external network at all:** no CDN scripts/styles, no Google Fonts, no analytics, no remote
  images. Bundle/inline everything. `system-ui` fonts. (Sovereign, offline-capable.)
- Build output must be **static files** that drop into `web/dist/` (SPA index + assets); client-side
  routing with a single `index.html` fallback (nginx already does `try_files … /index.html`).
- Treat all family data as **private** — never sample real names/PII in mockups; use obvious
  placeholders. Nothing in this app is ever public-facing.
- The contract is **`/api/openapi.json`** — build request/response shapes from it, don't invent fields.

## 10. One-paragraph prompt (drop-in for Lovable)

> Design a sleek, modern, responsive web app for **GrantMaster**, a family's private scholarship engine
> that finds and tracks money for their kids' college. It should feel like a premium, trustworthy
> fintech dashboard with the delight of a good game: a hero **"Money Meter"** (won / in-play / expected
> value), per-kid opportunity boards with status chips and win-% tags, quests/badges/streaks that
> celebrate progress (never rank siblings), plus a friendly multi-step setup wizard. Warm, encouraging,
> plain-spoken tone. Brand blue `#2563eb`, success green, warm-gold delight accents, generous
> whitespace, big confident numbers, tasteful motion (bigger, joyful motion only for wins/badges),
> soft rounded cards, full light **and** dark mode, WCAG-AA and mobile-first (kids use phones).
> **Self-contained** (no external fonts/CDNs/analytics — served offline), calling a same-origin JSON
> API at relative `/api/...` with a session cookie. **Treat this as creative direction, not a spec —
> bring your best craft and elevate it beyond these examples; the palette and layouts are a starting
> point to make excellent, not a cage.**
