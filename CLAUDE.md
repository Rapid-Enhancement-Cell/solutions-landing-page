# OrbitNEXUS — project knowledge base

Context for working on the landing page. In this repo the page is **`index.html`** (earlier drafts called it `supply-chain-smart-tools.html`). Last updated 3 Dec 2026.

Per the README: it's a static HTML page whose only job is to send people to the right solution. Keep it simple (K.I.S.S.) and don't add complexity.

## What this is

**OrbitNEXUS** (formerly "Supply Chain Smart Tools", renamed 3 Dec 2026) is a landing portal for **Supply Chain Operations** at Li & Fung / NeoTangent. Users open the page and find the right automation, agent or dashboard by searching for a task or browsing by module. Each tool card's **Open** button launches the live tool in a new tab.

- Owner: Sankalp Khanna (Assistant Manager, Business Operations).
- **One self-contained HTML file**: inline CSS and JS, no build step. The only external request is the Inter font from Google Fonts (requested by Sankalp; the page falls back to Segoe UI or the system font if it can't load). All logos, the favicon and the three blank Excel request forms are embedded as base64 (the file is about 640 KB, most of it the request forms).
- Keep it single-file unless asked otherwise. The page also has to work inside sandboxed previewers (see "Known gotchas").
- The `<meta name="MSRAI_Label_…_AI_Disclosure" content="Made with AI">` tag came with the original file. Keep it.

## File layout (top to bottom)

1. `<head>`: the favicon (the NeoTangent mark as an SVG data URI), the Google Fonts `<link>`s for Inter, and an early inline `<script>` sets `data-theme` on `<html>` before first paint, so the page doesn't flash the wrong theme.
2. `<style>`:
   1. **Raw palette:** variables named after the brand PDF (`--gray-200`, `--teal-500`, …). Components never use these directly.
   2. **Semantic tokens:** `--bg-canvas`, `--text-strong`, `--brand`, `--border`, `--acc-<colour>-bg/fg` and so on. The dark-mode overrides live under `:root[data-theme=dark]`.
   3. Component CSS, then responsive breakpoints at 1180px and 760px.
3. Markup: header (NeoTangent logo, title, search, theme toggle), `.layout` grid with `nav#nav`, `main#main` and `aside` (announcements and contact), and a `dialog#dialog`.
4. `<script>`:
   1. **CONFIGURATION block:** `CONTACT`, `MODULES`, `DEFAULT_PINS`, `INTENTS`. This is where content edits go.
   2. `LOGOS`: product logo data URIs (light and dark variants, plus aspect `ratio`).
   3. `P`: inline SVG icon paths, rendered through `icon(key)`.
   4. State, rendering (`navHTML`, `card`, `logo`, `row`, `homeView`, `moduleView`, `analyticsView`, `searchView`, `render`) and actions.

## Configuration schema

```js
MODULES = [{ id, name, icon, accent, desc, tools: [Tool] }]
Tool = {
  name,          // unique; also the key for pins and recents
  logo?,         // key into LOGOS: shows the product logo instead of the name text
  icon,          // key into P; used when there's no logo
  url,           // '' = not configured: Open shows a "link not configured" dialog
  request?,      // key into REQUESTS: Open shows the request-by-email dialog instead of a link
  status,        // 'live' | 'pilot' | 'dev' | '' (blank hides the badge)
  desc, tags[]   // tags are extra search keywords; only the first 4 show on the card
}
accent: 'teal' | 'blue' | 'green' | 'purple' | 'orange'
INTENTS = [[label, searchQuery]]   // shortcut chips on the home page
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

| Module (id, accent) | Tool | Logo | URL |
|---|---|---|---|
| General (`general`, orange) | Orbit PDF | orbitpdf | https://orbitpdf.neotangent.com/ |
| | OrbitDuty | orbitduty | https://orbitduty.neotangent.com/ |
| Order Management (`order`, teal) | OrbitFlow | orbitflow | https://orbitflow.neotangent.com/ |
| | Supplier/Factory Onboarding | – | https://n8n-1.lfapps.net/form/4fc25807-d515-4887-b3ce-cbec399a3e85 (n8n form) |
| | QC Platform | – | https://logging-platform-434949040110.asia-southeast1.run.app/ |
| | RPA Case Amendment | – | email request (`request:'amend'`) |
| Shipping & Invoicing (`shipping`, blue) | OrbitMatch | orbitmatch | https://shipbill-validation.neotangent.com/ |
| | L/C Review Agent | – | https://aiportal.lfapps.net/agents/chat/new/7ff3b1ae-3095-4e61-acb7-d28a65723933?agentId=agent_01MnuwkDPN57FvFM5YjuZ3EQ&type=Claude+Agent |
| | CASE 1 Invoicing & DMS | – | http://10.240.56.226/sco-tools/case1-dms/ (internal) |
| | RPA Monthly Accrual | – | email request (`request:'accrual'`) |
| | Invoice Detach & Relink | – | email request (`request:'relink'`) |
| | Shipment Track & Trace | – | http://172.16.216.221:8000/ (internal: office network or VPN only) |
| Traceability (`trace`, green) | FSC Traceability | – | http://172.16.216.221:8888/dashboard (internal) |
| Dashboards (`dash`, purple) | OrbitFlow Dashboard | orbitflow | https://orbit-dashboard-434949040110.asia-southeast1.run.app/orbitflow |
| | OrbitMatch Dashboard | orbitmatch | …/orbitmatch |
| | QC Platform Dashboard | – | …/miles |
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
- Old URLs that are now dashboard sub-paths: the QC Platform tool link (`logging-platform…`) is correct as is.

## Design system

The brand palette comes from two PDFs, "Colors Variables" and "Colors Styles". Both list the same Chakra-style palette and say nothing about which colour is for what. Key values:

- **Neo Teal:** 50 `#E2F1F2`, 100 `#D1E4E6`, 200 `#BFD8DA`, 300 `#AECBCD`, 400 `#7AA5A9`, **500 `#357278` (primary brand)**, 600 `#2A5B60`, 700 `#204448`, 800 `#255055`, 900 `#152E30`
- **Gray:** 50 `#F9FAFA`, 100 `#F1F1F2`, 200 `#E7E7E8`, 300 `#D3D4D5`, 400 `#ABADAF`, 500 `#7D7F83`, 600 `#52555A`, 700 `#33373D`, 800 `#1D2025`, 900 `#171A1D`
- **Blue 900 `#132759`:** headings. **Red 600 `#CD202C`:** the logo dot and the red product-name text.
- Green, Orange, Purple, Cyan and Blue 50/300/700 are used for module accents and status badges. Black is `#0E1012`. There are also the whiteAlpha and blackAlpha scales.

How the roles were assigned:
- **Light mode:** canvas Gray 50, surfaces white, body text Gray 800, muted text Gray 600, borders Gray 200/300, primary Teal 500 (hover 600, pressed 700).
- **Dark mode:** canvas Gray 900, surfaces Gray 800, body text Gray 100, primary Teal 300, and accent chips on `whiteAlpha-200` with the colour's 300 shade as foreground.
- **Header:** white in light mode, black in dark mode. The "OrbitNEXUS" title is 20px with no subtitle under it (the "Supply Chain Operations" subtitle was removed on request, 3 Dec 2026). It uses `--text-brand`: Neo Teal 500 in light mode and Teal 300 in dark mode, because 500 is too dark to read on black.
- **Font:** Inter (variable font from Google Fonts) with body text at Medium weight (500), then `"Segoe UI", system-ui` as fallbacks. Headings keep their own heavier weights.

**Logos**
- **NeoTangent wordmark:** Teal 500 with a Red 600 dot, from a PNG. There's a white variant for dark mode in which the teal pixels become white and the red stays.
- **Orbit product logos** (`NT Orbit<NAME>-Green font.svg`, new set since 3 Dec 2026): a small grey "NT" (`#9BB0B2`) above a Teal 500 ring that forms the "O", "rbit" in Teal 500 (the "i" dot is Red 600) and the product name with a red gradient.
  - The dark variant replaces every `fill="#357278"` (the ring and "rbit") with `#E2F1F2`. The grey "NT" stays as it is.
  - They're embedded as `<img src="data:image/svg+xml;base64,…">` rather than inline SVG, because the gradient ids would clash if inlined more than once.
  - Aspect ratios: PDF 715:200, FLOW 861:200, DUTY 846:200, MATCH 964:200.
  - Heights: 1.9rem on cards (`.plogo-md`) and 1.5rem in the pinned and recent lists (`.plogo-sm`), reduced on request from 2.4rem and 1.9rem.
  - The logo is shown on its own, with no "Dashboard" text after it. The dashboard entries are told apart by the "Dashboards" module label under the logo (decided 3 Dec 2026; the `logoSuffix` option was removed).
- **Favicon:** `Neo Tangent fav logo green.svg`, the NeoTangent mark in teal gradients.
- Light and dark variants are swapped with CSS (`.plogo-l` / `.plogo-d`, `.logo-color` / `.logo-white`), driven by `:root[data-theme=dark]`.

## Behaviour

- **Routing:** hash-based (`#home`, `#general`, `#order`, `#shipping`, `#trace`, `#dash`, `#analytics`). Back and Forward work, and you can link straight to a module.
- **Search:**
  - Scoring: name starts with the query +10, name contains it +6, a tag contains it +4, the description contains it +2, the module name contains it +1.
  - Matches are highlighted with `<mark>`. Tools with a logo can't highlight their name.
  - Press `/` to focus the search box and `Esc` to clear it.
- **Pins and recents:**
  - Stored in `localStorage` under `scst.pins` and `scst.recents`. The theme goes in `scst.theme`.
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
- The `scale` icon in `P` is unused; it's left over from the old Customs & Tax module.

## Open items

1. ~~URLs for RPA Case Amendment and RPA Monthly Accrual~~. These are now email-request dialogs (see `REQUESTS`). Still to do:
   - Confirm the `[RPA BULK]/…` subject with GTS RPA.
2. `CONTACT.email`: the team mailbox for the "Can't find what you need?" box. Ideas that were offered but not built:
   - a separate mailto subject for each request type (new tool, broken link, access)
   - a "Report an issue" link on every card that prefills the tool's name
3. A real description for Orbit PDF. The other non-Orbit descriptions were inferred from tool names, so they're worth confirming.
4. Real announcements to replace the samples, and `status` values for tools if wanted.
5. No logo yet for the QC Platform Dashboard; it falls back to the chart icon.

## Testing approach used

- Headless Chromium (Playwright, Python) at 1440px and 390px wide, in light and dark `color_scheme`, with screenshots checked by eye.
- Pages were checked for script errors through `page.on('pageerror')`.
- Dialogs were tested inside a sandboxed iframe (`allow-scripts allow-same-origin`, no `allow-forms`).
- Theme persistence was tested by toggling and reloading in both system modes.
- Playwright isn't installed on Sankalp's Windows machine. The Claude desktop app's browser pane works for checks instead, but it serves the file as a `data:` URL, so `localStorage` is blocked (the `store` helper falls back to memory) and dark mode has to be forced with `document.documentElement.dataset.theme='dark'`.
