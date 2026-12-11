# OrbitNEXUS — project knowledge base

Context for working on the landing page. In this repo the page is **`index.html`** (earlier drafts called it `supply-chain-smart-tools.html`). Last updated 10 Dec 2026.

**Design source (since 10 Dec 2026):** the Figma file "Orbit UI Theme 1.0 2026 (Inhouse)", page "Demo Dashboard", section **OrbitNEXUS-Revised** (fileKey `QCSyw8smguUV5VUln0LPp2`; Home frame `64762:11738`, Basic Tools frame `64762:10724`). Sankalp has a View seat, which is enough for reading it through the Figma MCP. Note that the screenshot tool refuses without edit access, but `get_design_context` works. The design's text is placeholder in places (e.g. the OrbitFLOW card carries the Orbit PDF description, and the contact box button says "View all updates"); the page keeps its own content.

Per the README: it's a static HTML page whose only job is to send people to the right solution. Keep it simple (K.I.S.S.) and don't add complexity.

## What this is

**OrbitNEXUS** (formerly "Supply Chain Smart Tools", renamed 3 Dec 2026) is a landing portal for **Supply Chain Operations** at Li & Fung / NeoTangent. Users open the page and find the right automation, agent or dashboard by searching for a task or browsing by module. Each tool card's **Open** button launches the live tool in a new tab.

- Owner: Sankalp Khanna (Assistant Manager, Business Operations).
- **One self-contained HTML file**: inline CSS and JS, no build step. The only external request is the Inter font from Google Fonts (requested by Sankalp; the page falls back to Segoe UI or the system font if it can't load). The Orbit product logos, tool avatars, the favicon and the three blank Excel request forms are embedded as base64 data URIs; the NeoTangent logo and the OrbitNEXUS wordmark are inline SVGs taken from Figma (the file is about 775 KB: most of it is the three blank Excel request forms, then logos and icon paths).
- Keep it single-file unless asked otherwise. The page also has to work inside sandboxed previewers (see "Known gotchas").
- The `<meta name="MSRAI_Label_…_AI_Disclosure" content="Made with AI">` tag came with the original file. Keep it.

## File layout (top to bottom)

1. `<head>`: the favicon (the NeoTangent mark as an SVG data URI), the Google Fonts `<link>`s for Inter, and an early inline `<script>` sets `data-theme` on `<html>` before first paint, so the page doesn't flash the wrong theme.
2. `<style>`:
   1. **Raw palette:** variables named after the Figma theme (`--gray-200`, `--teal-500`, `--green-500`, …). Components never use these directly.
   2. **Semantic tokens:** `--bg-canvas`, `--bg-home`, `--bg-chrome`, `--text-heading`, `--brand`, `--cta`, `--nav-active-bg/fg`, `--badge-border/fg` and so on. The dark-mode overrides live under `:root[data-theme=dark]`.
   3. Buttons (`.btn-brand`, `.btn-cta`, `.btn-outline`, `.icon-btn`), the shell, page components, then responsive breakpoints at 1180px and 760px.
3. Markup: `.shell` grid = `.sidebar` (NeoTangent logo, collapse button, `nav#nav`) | `.right` (`header.navbar` with the OrbitNEXUS wordmark, search, help and theme buttons; then `.content` = `main#main` + `aside.updates` with announcements and contact), plus a `dialog#dialog`.
4. `<script>`:
   1. **CONFIGURATION block:** `CONTACT`, `MODULES`, `DEFAULT_PINS`, `INTENTS`. This is where content edits go.
   2. `LOGOS`: product logo data URIs (light and dark variants, plus aspect `ratio`).
   3. `FI`: icons from the Figma file as `[viewBox, paths]`, drawn in `currentColor` so they follow the theme. `P`: stroke icons for tools Figma has no icon for. `icon(key)` checks `FI` first, then `P`.
   4. State, rendering (`navHTML`, `card`, `logo`, `row`, `homeView`, `moduleView`, `analyticsView`, `searchView`, `render`) and actions.

## Configuration schema

```js
MODULES = [{ id, name, icon, desc, tools: [Tool] }]   // icon: key into FI/P, shown in the sidebar
Tool = {
  name,          // unique; also the key for pins and recents
  logo?,         // key into LOGOS: shows the product logo instead of the name text
  avatar?,       // key into AVATARS: 48px round tool art (SVG from Figma's per-tool icon frames)
  icon,          // key into FI/P; fallback in a green circle when there's no logo or avatar
  url,           // '' = not configured: Open shows a "link not configured" dialog
  request?,      // key into REQUESTS: Open shows the request-by-email dialog instead of a link
  status,        // 'live' | 'pilot' | 'dev' | '' (blank hides the badge)
  desc, tags[]   // tags are extra search keywords; only the first 4 show on the card
}
INTENTS = [[label, searchQuery, icon]]   // green shortcut buttons on the home page
DEFAULT_PINS = ['OrbitMatch', 'FSC Traceability']
CONTACT = { name: 'Business Operations', email: '' }  // a blank email shows a "not configured" dialog
```

**Renaming a tool resets anyone's pins and recents for it**, because they're stored by name. Tool names must be unique: `byName` returns the first match.

### Request-by-email tools (`REQUESTS`)

Some tools have no web app: users email a filled Excel form to GTS RPA (`GTSRPA@NeoTangent.com`). These tools set `request:'<key>'`, and Open shows a 3-step dialog:
1. Download the blank form, which is embedded in a `<script type="text/plain" id="tpl-…">` block and served via a `data:` URI.
2. Enter details, with a live subject preview.
3. **Open email in Outlook** builds a `mailto:` with the recipient, subject and body. The user attaches the form manually.

`.eml` downloads are blocked by the corporate Edge policy (`DownloadRestrictions=1`), and `mailto:` can't carry attachments.

| Key | Tool | Form | Subject |
|---|---|---|---|
| `accrual` | RPA Monthly Accrual | Auto accrual request form.xlsx | `Auto accrual request/<User>/<YYYYMMDD>/<Seq>` (per the RPA manual) |
| `amend` | RPA Case Amendment | RPA Request Template - Case Amendement & PO addition v.73.xlsx | `[RPA BULK]/<User>/<YYYYMMDD>/<Seq>` |
| `relink` | Invoice Detach & Relink | RPA - Auto-detach and relink shipment item - Request Form (User Fill in) V5.xlsx | `DETACH/…` or `RELINK/<User>/<YYYYMMDD>/<Seq>` (per the form's instructions) |

Field kinds:
- `user`: the email prefix, stored in `scst.user`.
- `seq`: the request number for today, auto-incremented per tool in `scst.seq.<key>`.
- `text`: free text.
- `choice`: a drop-down (Detach & Relink request type).

The embedded forms are **blank copies**:
- The originals people send around contain real invoices and shipments, so they must never be embedded.
- To replace a form, base64-encode the blank `.xlsx` and paste it into its `tpl-…` block.
- Don't re-save a form with openpyxl, because that strips the drop-down validations. Edit the XML inside the file instead.

## Current inventory (matches Sankalp's hierarchy spreadsheet)

| Module (id) | Tool | Logo | URL |
|---|---|---|---|
| Basic Tools (`general`) | Orbit PDF | orbitpdf | https://orbitpdf.neotangent.com/ |
| | OrbitDuty | orbitduty | https://orbitduty.neotangent.com/ |
| | RollForward | rollforward | https://orbit-admin.neotangent.com/ |
| Order Management (`order`) | OrbitFlow | orbitflow | https://orbitflow.neotangent.com/ |
| | Supplier/Factory Onboarding | – | https://n8n-1.lfapps.net/form/4fc25807-d515-4887-b3ce-cbec399a3e85 (n8n form) |
| | QC Platform | crosscheck | https://logging-platform-434949040110.asia-southeast1.run.app/ |
| | RPA Case Amendment | – | email request (`request:'amend'`) |
| Shipping & Invoicing (`shipping`) | OrbitMatch | orbitmatch | https://shipbill-validation.neotangent.com/ |
| | L/C Review Agent | – | https://aiportal.lfapps.net/agents/chat/new/7ff3b1ae-3095-4e61-acb7-d28a65723933?agentId=agent_01MnuwkDPN57FvFM5YjuZ3EQ&type=Claude+Agent |
| | CASE 1 Invoicing & DMS | – | http://10.240.56.226/sco-tools/case1-dms/ (internal) |
| | RPA Monthly Accrual | – | email request (`request:'accrual'`) |
| | Invoice Detach & Relink | – | email request (`request:'relink'`) |
| | Shipment Track & Trace | – | http://172.16.216.221:8000/ (internal: office network or VPN only) |
| Traceability (`trace`) | FSC Traceability | – | http://172.16.216.221:8888/dashboard (internal) |
| Dashboards (`dash`) | OrbitFlow Dashboard | orbitflow | https://orbit-dashboard-434949040110.asia-southeast1.run.app/orbitflow |
| | OrbitMatch Dashboard | orbitmatch | …/orbitmatch |
| | QC Platform Dashboard | crosscheck | …/miles |
| | Orbit PDF Dashboard | orbitpdf | …/orbitpdf |

Product notes (useful for descriptions):
- **OrbitFlow:** AI parses customer order documents, then a deterministic engine builds ERP sales orders for operator review.
- **OrbitMatch:** validates shipping documents against per-customer policies using AI vision.
- **OrbitDuty:** tariff classification, duty rates and sales tax lookup.
- **Orbit PDF:** the description is still a placeholder ("PDF document tool for Orbit workflows"). Ask Sankalp what it does.

Decisions so far:
- "Oritflow" in the original file was a typo for OrbitFlow.
- **Removed on request:** CN/DN Automation and the standalone "Orbit Dashboard" link.
- **Re-added by Roger (3 Dec 2026):** **CASE 1 Invoicing & DMS** (internal URL) and **Invoice Detach & Relink** (email request; replaces the earlier "Invoice Reactivation" idea). Both had been removed earlier.
- **Renamed:** Monthly Accrual → RPA Monthly Accrual → Manual Monthly Accrual → back to **RPA Monthly Accrual** (confirmed 3 Dec 2026). It is now an email request; "manual accrual" stays as a search tag.
- **Removed on request (3 Dec 2026):** the "Portal" label above Home in the sidebar, and the whole "Browse by module" section on the home page (modules are reached from the sidebar).
- OrbitDuty briefly had its own "Customs & Tax" module. It now sits under General, per the spreadsheet.
- **Restyled to the Figma "OrbitNEXUS-Revised" frames (10 Dec 2026).** Along with it: "General" is now labelled **Basic Tools** (the id stays `general`, so links and pins still work); per-module accent colours were dropped (every module badge is the same green outline); the sidebar count badges were dropped; a **?** help button (usage dialog) and a sidebar collapse button were added, as in the design.
- **Cross-check against every OrbitNEXUS-Revised frame (10 Dec 2026):** QC Platform and its dashboard use the **CrossCheck** logo; non-logo tools use per-tool avatar SVGs (`AVATARS`: supplier, rpa-case, lc-review, accrual, track-trace, fsc); tool titles are Gray 700 (Green 700 when pinned); cards keep their own heights; the grid is at most 3 columns (2 cards fill the row, 1 card is 349px); the collapsed sidebar is 48px with 24px spacers for the labels; Adoption Analytics shows a plain "Management" crumb and an empty-state card. Text for the Order Management and Shipping modules, RPA Case Amendment and RPA Monthly Accrual was taken from the design. The QC dashboard entry was renamed **QC Platform Dashboard** (it shared the name "QC Platform" with the tool, so its Open button launched the wrong URL).
- **RollForward added under Basic Tools (11 Dec 2026)** from the two Basic Tools frames (`64762:10724`, `64762:11332`). The logo, description and tags come from Figma. The logo is a plain wordmark ("Roll" Teal 500, "Forward" Green 500; "Roll" turns `#E2F1F2` in dark mode), 245.34:32, and it fills the card's whole logo slot. `.plogo` uses `object-fit:contain`, because Figma's SVG has `preserveAspectRatio="none"` and would otherwise stretch on narrow cards.
- Old URLs that are now dashboard sub-paths: the QC Platform tool link (`logging-platform…`) is correct as is.

## Design system

The brand palette comes from two PDFs, "Colors Variables" and "Colors Styles". Both list the same Chakra-style palette and say nothing about which colour is for what. Key values:

- **Neo Teal:** 50 `#E2F1F2`, 100 `#D1E4E6`, 200 `#BFD8DA`, 300 `#AECBCD`, 400 `#7AA5A9`, **500 `#357278` (primary brand)**, 600 `#2A5B60`, 700 `#204448`, 800 `#255055`, 900 `#152E30`
- **Gray:** 50 `#F9FAFA`, 100 `#F1F1F2`, 200 `#E7E7E8`, 300 `#D3D4D5`, 400 `#ABADAF`, 500 `#7D7F83`, 600 `#52555A`, 700 `#33373D`, 800 `#1D2025`, 900 `#171A1D`
- **Green:** 50 `#EBFEF6`, 100 `#DBF5EA`, 300 `#68EDC0`, 500 `#08C18F`, 600 `#009D76`, 700 `#007D61`, 800 `#026B54`, **900 `#035141` (headings)**. **Red 600 `#CD202C`:** the logo dot and the red product-name text. Yellow 50 `#FFFEFB` starts the home gradient.
- Blue 100/800 and Orange 50/700 are used for the announcement tags and status badges. Black is `#0E1012`. There are also the whiteAlpha and blackAlpha scales.

How the roles were assigned (light values come from the Figma frames; Figma has no dark mode, so the dark values are ours):
- **Light mode:** canvas Gray 50 (Home uses a Yellow 50 → Teal 50 vertical gradient), sidebar, navbar and surfaces white, headings Green 900, body text Gray 800, muted Gray 600, borders Gray 200/300 and blackAlpha-200, primary Teal 500 (Open button, help/theme buttons), call-to-action Green 500 (intent buttons, "View all updates"), active nav item Green 100 with Teal 600 text, module badge Green 500 outline with Green 600 text, tags Gray 200.
- **Dark mode:** canvas Gray 900 (Home: Gray 900 → Teal 900), sidebar and navbar black, surfaces Gray 800, headings Teal 50, body text Gray 100, primary Teal 300, call-to-action Green 700, badges and accents in Green 300 on `whiteAlpha-200`.
- **Navbar:** the OrbitNEXUS wordmark (an SVG from Figma: "Orbit" Teal 500, "NEXUS" Green 500; "Orbit" turns Teal 50 in dark mode), then search (4px radius), an outlined **?** button and a solid teal theme button.
- **Type:** Inter (variable font from Google Fonts), body 14px at Medium (500), then `"Segoe UI", system-ui` as fallbacks. Page titles 36/48 bold, section titles 24/36 bold.

**Logos**
- **NeoTangent wordmark:** an inline SVG from Figma, at the top of the sidebar. Teal 500 (`--logo-ink`, white in dark mode) with a Red 600 dot. It replaced the two PNG variants.
- **Orbit product logos** (`NT Orbit<NAME>-Green font.svg`, new set since 3 Dec 2026): a small grey "NT" (`#9BB0B2`) above a Teal 500 ring that forms the "O", "rbit" in Teal 500 (the "i" dot is Red 600) and the product name with a red gradient.
  - The dark variant replaces every `fill="#357278"` (the ring and "rbit") with `#E2F1F2`. The grey "NT" stays as it is.
  - They're embedded as `<img src="data:image/svg+xml;base64,…">` rather than inline SVG, because the gradient ids would clash if inlined more than once.
  - Aspect ratios: PDF 715:200, FLOW 861:200, DUTY 846:200, MATCH 964:200. CrossCheck is 5.19:1 and RollForward 7.67:1. Neither is part of the Orbit set.
  - Heights: 32px on cards (`.plogo-md`) and 24px in the pinned and recent lists (`.plogo-sm`), per the Figma frames.
  - The logo is shown on its own, with no "Dashboard" text after it. The dashboard entries are told apart by the "Dashboards" module label under the logo (decided 3 Dec 2026; the `logoSuffix` option was removed).
- **Favicon:** `Neo Tangent fav logo green.svg`, the NeoTangent mark in teal gradients.
- Product logo variants are swapped with CSS (`.plogo-l` / `.plogo-d`), driven by `:root[data-theme=dark]`. The two inline SVG logos are recoloured through CSS variables instead.

## Behaviour

- **Routing:** hash-based (`#home`, `#general`, `#order`, `#shipping`, `#trace`, `#dash`, `#analytics`). Back and Forward work, and you can link straight to a module.
- **Search:**
  - Scoring: name starts with the query +10, name contains it +6, a tag contains it +4, the description contains it +2, the module name contains it +1.
  - Matches are highlighted with `<mark>`. Tools with a logo can't highlight their name.
  - Press `/` to focus the search box and `Esc` to clear it.
- **Pins and recents:**
  - Stored in `localStorage` under `scst.pins` and `scst.recents`. The theme goes in `scst.theme`, and the collapsed-sidebar state in `scst.navCollapsed`.
  - The `store` helper wraps every read and write in try/catch.
  - `MAX_PINS` and `MAX_RECENTS` are both 5. Pinning a sixth tool shows a "Pin limit reached" dialog. Stored lists that are longer get cut to 5 on load.
- **Storage keys** keep the old `scst.` prefix from the "Supply Chain Smart Tools" name. Don't rename them, or everyone loses their pins, recents and theme.
- **Theme:**
  - The page follows `prefers-color-scheme` and keeps following live changes.
  - The toggle saves an override. Toggling back to the system's theme deletes the override, so the page goes back to following the system.
- **Open:** calls `window.open(url, '_blank', 'noopener')` and records a recent. A tool with no URL shows a dialog instead.
- **Dialogs:** the Close button calls `dialog.close()` directly. Clicking the backdrop or pressing Esc also closes them.
- **Adoption Analytics:** a placeholder view; nothing is collected.
- **Announcements:** sample content only.

## Known gotchas

- **Never close dialogs with `<form method="dialog">`.** Sandboxed iframes without `allow-forms` block form submission, so Close silently did nothing. It now uses a click handler.
- **Storage keys keep the old `scst.` prefix** from the "Supply Chain Smart Tools" name. Don't rename them, or everyone loses their pins, recents and theme.
- `http://172.16.x.x` links only work inside the corporate network.
- A `mailto:` link can prefill `subject`, `cc`, `bcc` and `body` (URL-encoded, with `%0D%0A` for line breaks). It's plain text only, gets unreliable past roughly 2,000 characters, and needs a default mail client.
- Some Figma icons are 14px and some 16px; `icon()` uses each one's own viewBox, and CSS sets the size.
- When re-syncing from Figma: download assets with `curl`, then convert them (fills → `currentColor`) rather than linking the temporary `figma.com/api/mcp/asset/…` URLs, which expire after 7 days.

## Open items

1. ~~URLs for RPA Case Amendment and RPA Monthly Accrual~~. These are now email-request dialogs (see `REQUESTS`). Still to do:
   - Confirm the `[RPA BULK]/…` subject with GTS RPA.
2. `CONTACT.email`: the team mailbox for the "Can't find what you need?" box. Ideas that were offered but not built:
   - a separate mailto subject for each request type (new tool, broken link, access)
   - a "Report an issue" link on every card that prefills the tool's name
3. A real description for Orbit PDF. The other non-Orbit descriptions were inferred from tool names, so they're worth confirming.
4. Real announcements to replace the samples, and `status` values for tools if wanted.
5. Nothing outstanding from the Figma cross-check: CASE 1 Invoicing & DMS and Invoice Detach & Relink are on the page (Roger's commits) and use their Figma avatars.

## Testing approach used

- Headless Chromium (Playwright, Python) at 1440px and 390px wide, in light and dark `color_scheme`, with screenshots checked by eye.
- Pages were checked for script errors through `page.on('pageerror')`.
- Dialogs were tested inside a sandboxed iframe (`allow-scripts allow-same-origin`, no `allow-forms`).
- Theme persistence was tested by toggling and reloading in both system modes.
- Playwright isn't installed on Sankalp's Windows machine. The Claude desktop app's browser pane works for checks instead, but it serves the file as a `data:` URL, so `localStorage` is blocked (the `store` helper falls back to memory) and dark mode has to be forced with `document.documentElement.dataset.theme='dark'`.
