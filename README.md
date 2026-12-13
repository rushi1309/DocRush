# DocRush — Document Generation for Salesforce

Generate PDF, Word, Excel, and PowerPoint documents from any Salesforce record. Merge PDFs, add barcodes and QR codes, compute totals — 100% native: no external services, no callouts, your data never leaves Salesforce. The source is available under the Apache 2.0 license. DocRush is distributed as an unlocked package, so its code is readable in the org that installs it.

> **Derived from Portwood.** DocRush is a modified version of
> [Portwood](https://github.com/Portwood-Global-Solutions/Portwood) by Portwood Global Solutions,
> used under the Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
> DocRush is not affiliated with, endorsed by, or sponsored by Portwood Global Solutions.

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#install)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Salesforce-00A1E0.svg)](https://www.salesforce.com)

---

## Install

Install the unlocked package in a sandbox or scratch org:

https://test.salesforce.com/packaging/installPackage.apexp?p0=04tgK000000fd2DQAQ

Production orgs can only install a promoted version of the package:

https://login.salesforce.com/packaging/installPackage.apexp?p0=04tgK000000fd2DQAQ

**Then:** Assign the **DocRush Admin** permission set | Enable the **Blob.toPdf() Release Update** | Open the **DocRush** app

### Deploy from source

Clone the repository and deploy it to an authenticated scratch org or sandbox. Replace `my-org` with its CLI alias.

```bash
git clone https://github.com/rushi1309/DocRush.git
cd DocRush
sf project deploy start --source-dir force-app --target-org my-org --wait 60
sf org assign permset --name DocGen_Admin --target-org my-org
```

Then open **App Launcher → DocRush**.

### AI template authoring

**Copy AI Prompt** in the template designer gives you a ready-made brief (your fields, the merge-tag syntax and the PDF layout rules) to paste into your own AI assistant. Paste the returned HTML back into the designer.

In-org generation (a **Generate with Agentforce** button) is not included in the package. The designer shows that button only when an AI provider class exists in the org. You can write your own by implementing the `DocGenAiProvider` interface. See [UserGuide § 5.7.11](UserGuide.md#5711-generate-the-template-with-agentforce-v346).

---

## User guide

Read the complete [knowledgebase](UserGuide.md): first document, template design, worked examples, bulk generation, signatures, and troubleshooting. It comes from the upstream Portwood project and may still use that name in places. Documentation contributors edit the small [task articles](docs/knowledgebase/MAINTAINING.md) and regenerate the guide.

## Quick Start

1. **Create a template** — design one in the browser with the **Canvas designer**, or bring a Word, Excel, PowerPoint, or HTML file you already have. Choose your Salesforce object.
2. **Select your fields** — use the visual query builder, or paste a full SOQL statement for complex nested relationships.
3. **Add tags** — type `{Name}` where you want data. If you brought a file, upload it (or a Google Docs "Download → Web Page" zip for HTML templates).
4. **Generate** — from any record page, in bulk, or from a Flow.

Example templates are in the example template library in this repository.

---

## What You Can Do

### Template Formats

| Format                   | Template                | Output Options | Best For                                                   |
| ------------------------ | ----------------------- | -------------- | ---------------------------------------------------------- |
| **Canvas** _(beta)_      | designed in-browser     | PDF            | Laying a page out yourself — no Word, no HTML              |
| **Word**                 | `.docx`                 | PDF or DOCX    | Contracts, proposals, invoices, letters                    |
| **HTML**                 | `.html`, `.htm`, `.zip` | PDF            | Google Docs, Notion, ChatGPT, Apple Pages, any HTML source |
| **PDF**                  | `.pdf`                  | PDF            | Fillable PDF forms / AcroForm field mapping                |
| **Excel** _(alpha)_      | `.xlsx`                 | XLSX           | Data exports, reports, financial summaries                 |
| **PowerPoint** _(alpha)_ | `.pptx`                 | PPTX           | Presentations, slide decks                                 |

Word and HTML are the fully supported authoring formats — both handle images, rich text, headers/footers, barcodes, charts, and PDF output. **Excel and PowerPoint are alpha:** core merge mechanics work (fields, parent lookups, loops including PowerPoint slide-table rows, format suffixes), but expect rough edges — PowerPoint→PDF isn't supported by the Salesforce platform, and complex Excel formulas may not survive merging. For mission-critical decks and spreadsheets today, render to PDF or DOCX. See [UserGuide § 2](UserGuide.md#2-what-portwood-does).

**HTML templates** accept Google Docs "Download → Web Page" zips directly — the admin UI unzips client-side, extracts each image into a ContentVersion, and rewrites the HTML to reference them. Inline `data:image/...` URIs from Notion / ChatGPT / rich-text paste are handled the same way. Optional `Header HTML` / `Footer HTML` fields with a WYSIWYG editor (and a **Show HTML** toggle for raw-source edits) support merge tags including `{PageNumber}` and `{TotalPages}`.

### Canvas Designer (Beta)

**Design a document in the browser.** Pick **Start from a blank canvas** in the template wizard and you get an artboard the size of your page: drag a box where you want it, and that is where it prints. No Word, no HTML, nothing to upload.

- **Boxes go where you put them** — position and size in inches, pinned to the page or flowing with the content
- **Text, tables, images, shapes, QR codes and barcodes, signature placements** — with a rich-text editor inside any text box
- **Tables that grow with your data** — a row per related record, a nested list underneath each row (an opportunity's products under each opportunity), and totals that add themselves up
- **Images from your Asset Library** — the same shared images the rest of DocRush uses
- **Show a box only when it applies** — attach a condition and it appears only for the records that meet it
- **Import an existing HTML template** and keep editing it as boxes
- Undo/redo, layering, duplicate page, custom page sizes

Canvas templates always produce a PDF. **Marked Beta** — it works, and more is still being added (running headers and footers, multi-select, keyboard nudge). Existing templates are unaffected.

### Template Designer

You don't have to leave Salesforce to author a template. The **Visual Designer** edits an HTML template on a real page canvas — WYSIWYG or raw source, switchable at any time:

- **Insert panel** — blocks, tables, charts, barcodes, special characters (or press `` ` `` anywhere on the page)
- **Tags panel** — your query's merge fields as clickable chips, styled inline like ordinary text
- **Images** — shared Asset Library, drag to place, corner-resize, align, double-click to edit the tag
- **Query panel** — the same click-to-build query tree used everywhere else, editable without leaving the designer
- **Versions, Header/Footer, and Watermark panels** — including background watermarks with baked-in opacity so canvas and PDF match
- **PDF Preview** — opens your unsaved draft in the native viewer, with nothing written to Files

**AI authoring** — **Copy AI Prompt** gives you a brief for your own assistant. If an AI provider class is deployed in the org, the designer can also generate a template from a description and revise it in plain English. Everything the model produces is validated against the PDF engine first (invisible `rgba()` tints flattened to hex, ignored `border-radius`/`box-shadow` stripped, stranded loop tags moved into cells), and any merge tag that went missing on an edit is reported by name.

### Merge Tags

| Tag                                     | What It Does                          | Example                                                      |
| --------------------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| `{FieldName}`                           | Insert a field value                  | `{Name}`, `{Email}`, `{Phone}`                               |
| `{Parent.Field}`                        | Pull from a related record            | `{Account.Name}`, `{Owner.Email}`                            |
| `{#ChildList}...{/ChildList}`           | Repeat for each child record          | `{#Contacts}{FirstName}{/Contacts}`                          |
| `{#GroupBy List by Field}...{/GroupBy}` | One block/table per distinct value    | `{#GroupBy Lines by Product2.Family}{GroupName}…{/GroupBy}`  |
| `{#BoolField}...{/BoolField}`           | Show/hide based on checkbox           | `{#IsActive}Active member{/IsActive}`                        |
| `{#Field}...{:else}...{/Field}`         | Show/hide with fallback               | `{#Industry}Sector: {Industry}{:else}No industry{/Industry}` |
| `{^Field}...{/Field}`                   | Show when field is false/blank        | `{^HasDiscount}No discount applied{/HasDiscount}`            |
| `{#IF Field op Value}...{/IF}`          | Compare field against value           | `{#IF Amount > 50000}Premium{:else}Standard{/IF}`            |
| `{RichTextField}`                       | Rich text with formatting and images  | `{Description}` renders bold, italic, lists                  |
| `{RowNumber}`                           | 1-based row counter inside any loop   | `{#Contacts}{RowNumber}. {Name}{/Contacts}`                  |
| `{Today}` / `{Now}`                     | Generation date / date-time           | `{Today:MMMM d, yyyy}`                                       |
| `{RunningUser.Field}`                   | Who generated the document            | `Prepared by {RunningUser.Name}`                             |
| `{#Approvals}...{/Approvals}`           | Classic approval history related list | `{#Approvals}{StepStatus} — {ActorName}{/Approvals}`         |

`{RowNumber}` restarts per nested loop and per `{#GroupBy}` group, and counts straight through on giant-query tables. Full reference in [UserGuide § 7](UserGuide.md#7-merge-tag-reference).

### Formatting

| Tag                      | Output                     |
| ------------------------ | -------------------------- |
| `{CloseDate:MM/dd/yyyy}` | 03/18/2026                 |
| `{Amount:currency}`      | $500,000.00                |
| `{Rate:percent}`         | 15.5%                      |
| `{Quantity:number}`      | 1,234                      |
| `{IsActive:checkbox}`    | [X] or [ ]                 |
| `{StageName:label}`      | User-facing picklist label |

### Aggregates

Place these **outside** the loop to compute totals from child records:

| Tag                                     | Example                                |
| --------------------------------------- | -------------------------------------- |
| `{SUM:List.Field}`                      | `{SUM:QuoteLineItems.TotalPrice}`      |
| `{COUNT:List}`                          | `{COUNT:Contacts}`                     |
| `{AVG:List.Field}`                      | `{AVG:OpportunityLineItems.UnitPrice}` |
| `{MIN:List.Field}` / `{MAX:List.Field}` | `{MIN:QuoteLineItems.Quantity}`        |

### Images

Store a ContentVersion ID (starts with `068`) in a text field, then use `{%FieldName}` in your template:

| Tag                     | What It Does                                   |
| ----------------------- | ---------------------------------------------- |
| `{%Logo__c}`            | Insert image at original size                  |
| `{%Logo__c:200x60}`     | Fixed size: 200px wide, 60px tall              |
| `{%Logo__c:100%x}`      | Full page width, keep aspect ratio             |
| `{%Logo__c:m100%xm50%}` | Shrink to fit within page width and 50% height |

Images work in both **PDF** and **DOCX** output. You can also embed images directly in your Word template — they render in PDFs automatically.

### Rich Text Fields

Rich text fields render with full formatting (bold, italic, lists, images) in PDF output. Images inside rich text fields work in PDFs. For DOCX output, use `{%FieldName}` image tags instead of rich text images.

### Barcodes & QR Codes

Word **and** HTML templates, across PDF and DOCX output. Generated natively in Apex — no external services required.

| Tag                             | What You Get                     |
| ------------------------------- | -------------------------------- |
| `{*ProductCode}`                | Code 128 barcode                 |
| `{*ProductCode:code128:300x80}` | Barcode at 300px wide, 80px tall |
| `{*Website:qr}`                 | QR code (150px default)          |
| `{*TrackingUrl:qr:200}`         | QR code at 200px square          |

QR codes use Level Q error correction and support values up to 600 characters. For printed or mailed documents, short URLs or tokens under 120 characters scan most reliably at 1 inch square. **Only `code128` and `qr` are supported** — an unsupported type (e.g. `code39`) renders nothing, silently.

### Charts

Nine chart styles, one tag, every output format. Pure-Apex PNG rasterization — no `<canvas>`, no external services, no JavaScript libraries. Works in HTML→PDF (Flying Saucer), Word DOCX, Word→PDF, PowerPoint PPTX, and server-side Flow / batch / Queueable contexts.

```
{Chart:Survey_Responses__r:Selected_Answer__c}                                                            ← bar (default)
{Chart:Survey_Responses__r:Department__c:pie:title=Department Share}
{Chart:Survey_Responses__r:Selected_Answer__c:stacked:groupBy=Department__c&colSort=Eng,Sales,Marketing}
{Chart:Survey_Responses__r:Selected_Answer__c:line:groupBy=Department__c&colSort=Eng,Sales,Marketing}
```

| Style       | Visual                                               | Best for                                      |
| ----------- | ---------------------------------------------------- | --------------------------------------------- |
| `bar`       | Horizontal bars, label + count + percent             | One dimension, long labels                    |
| `column`    | Vertical bars                                        | One dimension, short labels                   |
| `pie`       | Pie + right-side legend                              | Share of total, ≤8 slices                     |
| `donut`     | Pie with center hole                                 | Pie, lighter visual                           |
| `pivot`     | Cross-tab table with Total column                    | Numeric matrix readout                        |
| `stacked`   | Horizontal stacked bar segmented by `groupBy`        | "How does each row split across dimension 2?" |
| `clustered` | Vertical clustered bars, mini-bar per col            | Side-by-side comparison                       |
| `line`      | Polyline through (bucket index, count), multi-series | Trend / ordering matters                      |
| `area`      | Line + semi-transparent fill below each series       | Trend + accumulated volume                    |

Composable modifiers: `title=`, `width=`, `height=`, `where=` (SOQL fragment), `groupBy=`, `colSort=`, `colors=` (hex palette), `split=` (multi-select delimiter), `scale=`, `htmlRender=svg`. Aggregates via SOQL `GROUP BY` — constant cost regardless of row count. Full reference + LLM authoring prompt in `UserGuide.md` §7.6; reference templates ship in `docs/ChartEngineShowcase.{html,docx}`.

### Repeating Tables

To repeat rows inside a table (not the whole table), put the loop tags in the data row:

| Name                                | Title     | Email                |
| ----------------------------------- | --------- | -------------------- |
| `{#Contacts}{FirstName} {LastName}` | `{Title}` | `{Email}{/Contacts}` |

The `{#Contacts}` goes in the first cell and `{/Contacts}` goes in the last cell of the same row. The header row stays fixed, and the data row repeats for each record.

### Cover Pages & Section Breaks

- **Title pages** — If your Word template has "Different First Page" enabled, the PDF will suppress headers and footers on page 1. Your cover page stays clean.
- **Section breaks** — Section breaks in your Word template create proper page breaks in the PDF.

### Page Breaks in Loops

Put a page break inside a loop to give each child record its own page:

```
{#Opportunities}
Customer: {Account.Name}
Amount:   {Amount:currency}
                              ← page break here (Insert → Page Break in Word)
{/Opportunities}
```

### PDF Merger

Six ways to combine PDFs:

| Mode                  | What It Does                                                                          |
| --------------------- | ------------------------------------------------------------------------------------- |
| **Generate & Merge**  | Generate a doc, then append existing PDFs from the record                             |
| **Document Packets**  | Generate from multiple templates, merge into one PDF                                  |
| **Merge Only**        | Combine existing PDFs on the record with drag-and-drop ordering                       |
| **Child Record PDFs** | Pull PDFs from child records (e.g., all Opportunity PDFs under an Account)            |
| **Bulk Merge**        | After bulk generation, merge all generated PDFs into one download                     |
| **Flow Action**       | Merge uploaded PDFs server-side using ContentVersion IDs as Text or a Text collection |

**DocRush: Merge PDFs** runs entirely in Apex and returns the new File IDs. It supports modern compressed PDFs and ordinary forms, with optional record attachment and duplex padding. Apex file-size limits and PDF restrictions apply; see [the Flow recipe](UserGuide.md#11101-merge-existing-pdfs-entirely-in-flow).

### Giant Query Engine

Records with **2,000 to 50,000+ child records** are detected automatically. Same template, same button — the engine handles pagination and async processing behind the scenes.

### E-Signatures

Collect legally valid electronic signatures directly from DocRush — no third-party tools required. Built-in Simple Electronic Signature (SES) support that's valid under the US ESIGN Act and UETA. Guided field-to-field signing **on the actual PDF** — **draw or type** signatures and initials — date stamps, document packets, parallel / sequential / single multi-signer flows, decline flow, sender **and signer** completion notifications, and a **Certificate of Completion** (signed timestamps, IP, consent, document hash) — all 100% native. Send from the **Signature Sender** UI or trigger from a **Flow / platform event** — both take the same guided experience. Signed documents follow your template's **Document Title Format** naming, and each signature lands as a clean, professional signature stamp card.

**Signature tag syntax:** `{@Signature_Role:Order:Type}`

| Type       | What It Does                       | Example                         |
| ---------- | ---------------------------------- | ------------------------------- |
| `Full`     | Signer types their full legal name | `{@Signature_Buyer:1:Full}`     |
| `Initials` | Signer types their initials        | `{@Signature_Buyer:2:Initials}` |
| `Date`     | Auto-filled server timestamp       | `{@Signature_Buyer:3:Date}`     |
| `DatePick` | Signer selects a date              | `{@Signature_Buyer:4:DatePick}` |

Backward compatible: `{@Signature_Buyer}` still works (treated as `:1:Full`).

**How it works:**

1. Add signature tags to your Word template — DocRush auto-detects roles and placement types
2. Select template(s) from the Send For Signature tab — preview the merged document before sending
3. Each signer receives a branded email with a secure link
4. Signers verify their email with a 6-digit PIN, then walk through each placement step by step — an arrow points to where they need to sign, initial, or add a date
5. The document updates live as each placement is confirmed — signers can leave and resume later
6. After all signers complete, DocRush generates a signed PDF with an Electronic Signature Certificate

**Key features:**

- **Guided signing** — step-by-step walk-through with live document updates and arrow indicators
- **Document packets** — send multiple templates as one signing session (e.g., NDA + Contract + Addendum)
- **Sequential signing** — signers go one at a time in order (next signer notified after previous completes)
- **Decline flow** — signers can decline with a reason; sender is notified immediately
- **Sender notifications** — email alerts when each signer completes, when all are done, or when someone declines
- **Sender preview** — see the fully merged document with highlighted signature placements before sending
- **Resume support** — per-placement persistence; signers pick up exactly where they left off
- **Signer form fields** — collect input during signing (text, picklist, checkbox, date) and write the answers back to the related record automatically
- **In-person signing** — bypass the email PIN for signing on the spot, on freshly-created or previously-sent requests
- **Automated reminders** — configurable reminder emails for signers who haven't responded
- **Setup validation** — automated checklist verifies site, permissions, OWA, and email deliverability

**What's captured for every signature:**

| Data Point         | How                                                                    |
| ------------------ | ---------------------------------------------------------------------- |
| Signer identity    | Email PIN verification (SHA-256 hashed, 10-min expiry, 3 attempts max) |
| Consent            | Explicit checkbox — timestamp recorded                                 |
| IP address         | Server-side capture via request headers, shown on PDF certificate      |
| User agent         | Browser fingerprint                                                    |
| Document integrity | SHA-256 hash of the final PDF                                          |
| Tamper evidence    | Field history tracking on all audit fields                             |

**Verification:** Every signed PDF includes a certificate page with signer details (name, role, email, IP address, timestamps) and a verification URL. The verify page lets anyone upload a PDF to check its hash against the audit record — the file never leaves the browser.

**Admin setup:** Configure a Salesforce Site, assign the Guest Signature permission set, set an Org-Wide Email Address, and customize email branding — all from the Signatures tab in the Command Hub. An automated setup checklist shows green/red status for each requirement. See the [UserGuide](UserGuide.md) for step-by-step instructions.

### Query Builder

The query builder accepts full SOQL statements with unlimited nesting depth. Paste a query like:

```sql
SELECT Name, Industry,
    (SELECT FirstName, LastName, Account.Name FROM Contacts),
    (SELECT Name, Amount,
        (SELECT Quantity, Product2.Name FROM OpportunityLineItems)
    FROM Opportunities WHERE StageName = 'Closed Won')
FROM Account
```

The builder parses the query, displays the field tree with parent lookups highlighted, and generates copy-paste merge tags for your template. Outer `SELECT` / `FROM` clauses are stripped automatically — DocRush always runs against a specific record.

**Tips:**

- Test your query in Developer Console or tools like [Salesforce Inspector](https://chromewebstore.google.com/detail/salesforce-inspector-reloaded/hpijlohoihegkfehhibggnkbjhoemldh) before pasting.
- Use AI to help build complex queries — Agentforce, ChatGPT, Gemini, and Claude can all generate valid SOQL with nested relationships.
- Subqueries support WHERE, ORDER BY, and LIMIT clauses.
- Parent lookups (e.g., `Account.Name`, `Product2.Family`) work at every nesting level.

### Automation

Six Flow invocable actions ship with the package:

| Flow Action                          | Class                          | Use In                                                      |
| ------------------------------------ | ------------------------------ | ----------------------------------------------------------- |
| Generate Document                    | `DocGenFlowAction`             | Record-Triggered Flows, Screen Flows                        |
| Generate Bulk Documents              | `DocGenBulkFlowAction`         | Scheduled Flows, bulk processing (sort order, WHERE filter) |
| Generate Document (Auto Giant Query) | `DocGenGiantQueryFlowAction`   | Records whose child-row count is unpredictable              |
| Create Signature Request             | `DocGenSignatureFlowAction`    | Guided signing from a Flow — returns signing URLs           |
| Write Back Signer Form Fields        | `DocGenFieldWritebackService`  | Retry/custom flows (writeback is automatic)                 |
| Send Existing Document for Signature | `DocGenSignaturePdfFlowAction` | **Deprecated** — use Create Signature Request               |

Templates can be addressed by **API Name** instead of Id, so a Flow survives a template rebuild. Three further helpers (`DocGenSignatureValidator`, `DocGenSignatureSubmitter`, `DocGenSignatureFinalizer`) support custom signing UIs. Full signatures and worked recipes in [UserGuide § 11](UserGuide.md#11-flow-automation-cookbook) and [§ 12.4](UserGuide.md#124-flow-invocable-actions-full-signatures).

You can also call `DocGenService.generateDocument` directly from Apex, or feed a template from your own class through the [`DocGenDataProvider` interface](UserGuide.md#125-docgendataprovider-interface--custom-data-source) — computed values or external data, no query builder involved.

### Generating & Bulk Generation

From a record page, choose **Save to Record**, **Download**, or **Save & Download** — the last generates once and does both, with no size limit on either half.

Bulk generation runs the same templates across thousands of records: enter a filter condition, pick a **sort order** (any field, including a field on a related record), and submit. Real-time progress tracking in the app, and generated PDFs can be merged into a single combined download.

---

## What Works in PDF vs DOCX

| Feature                                        | PDF                          | DOCX                           |
| ---------------------------------------------- | ---------------------------- | ------------------------------ |
| All merge tags and formatting                  | Yes                          | Yes                            |
| Bold, italic, underline, colors, font sizes    | Yes                          | Yes                            |
| Tables with borders, shading, column widths    | Yes                          | Yes                            |
| Template-embedded images                       | Yes                          | Yes                            |
| Dynamic images from record fields (`{%Field}`) | Yes                          | Yes                            |
| Rich text field formatting                     | Yes                          | Yes                            |
| Rich text images                               | Yes                          | No — use `{%Field}` image tags |
| Barcodes and QR codes                          | Yes                          | Yes                            |
| Charts (`{Chart:…}`)                           | Yes                          | Yes                            |
| Clickable hyperlinks                           | Yes                          | Yes                            |
| Page numbers in headers/footers                | Yes                          | N/A (Word handles natively)    |
| Cover page (no header on page 1)               | Yes                          | N/A (Word handles natively)    |
| Custom fonts (Calibri, branded, etc.)          | No — falls back to Helvetica | Yes — preserves original fonts |

---

## PDF Font Support

Salesforce's PDF engine supports these fonts:

| Font                 | CSS Name             | When It's Used                                                |
| -------------------- | -------------------- | ------------------------------------------------------------- |
| **Helvetica**        | `sans-serif`         | Default for all text                                          |
| **Times**            | `serif`              | If explicitly set in template                                 |
| **Courier**          | `monospace`          | Fixed-width text                                              |
| **Arial Unicode MS** | `'Arial Unicode MS'` | Symbols, checkmarks, and CJK / Greek / Cyrillic / Hebrew text |

Custom fonts from your Word template (Calibri, Cambria, branded typefaces) **fall back to Helvetica** in PDF output. If custom fonts matter, generate as DOCX — Word preserves the original fonts.

### Symbols and non-Latin text need Arial Unicode MS — by name

This one is worth knowing before it costs you an afternoon. Characters like ✓ ✔ ☑ ☐ ✗ ● ★ → √ ≤ ≥, and any Chinese, Japanese, Korean, Greek, Cyrillic or Hebrew text, render as **nothing at all** under the default fonts — no glyph, no empty box, no warning. The paragraph simply comes out short.

Set the font explicitly and they draw correctly, in regular, bold and italic:

```css
font-family: 'Arial Unicode MS';
```

The Canvas designer's **Symbols** control inserts them with the font already attached, so this is handled for you there. Wingdings and other symbol fonts are still not available at all.

---

## What PDF Can't Do

These are Salesforce platform limitations, not DocRush bugs:

| Not Supported            | Why                                                                                                  | Workaround                                                                  |
| ------------------------ | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Custom fonts             | `Blob.toPdf()` only has 4 built-in fonts                                                             | Generate as DOCX                                                            |
| `@font-face` CSS         | Not supported by the PDF renderer                                                                    | Generate as DOCX                                                            |
| Text boxes and shapes    | Word drawing objects aren't converted to HTML                                                        | Use tables for layout                                                       |
| SmartArt, Word charts    | Word's own graphics aren't rendered in the HTML conversion                                           | Use DocRush's `{Chart:…}` tag, or insert as an image                        |
| Wingdings / symbol fonts | Not among the engine's fonts — glyphs render as empty boxes                                          | Checkbox glyphs auto-translate; use Unicode symbols in `'Arial Unicode MS'` |
| CSS Grid / Flexbox       | The PDF renderer supports CSS 2.1 only                                                               | Use tables                                                                  |
| JavaScript               | Ignored by the renderer                                                                              | N/A                                                                         |
| Even/odd page headers    | Not currently supported                                                                              | Same header on all pages                                                    |
| Multiple section headers | One header/footer set per document                                                                   | Use page breaks, not section-specific headers                               |
| Multi-column layouts     | CSS columns not supported by the PDF engine                                                          | Use tables for column layouts                                               |
| PowerPoint → PDF         | The platform can't convert `.pptx` to PDF                                                            | Render PPTX natively, or author the deck in Word/HTML                       |
| E-signatures (QES)       | SES signatures are built-in; Qualified Electronic Signatures (EU eIDAS) require a certified provider | Use built-in SES for most use cases                                         |

---

## Governor Limits

| Limit                     | Details                    | How DocRush Handles It                                            |
| ------------------------- | -------------------------- | ----------------------------------------------------------------- |
| **6 MB heap (sync)**      | Single document generation | DOCX uses client-side assembly; PDF uses zero-heap image pipeline |
| **12 MB heap (async)**    | Bulk batch generation      | Batch size 1 = fresh heap per record                              |
| **~3 MB PDF save**        | Saving PDF to a record     | Download has no size limit                                        |
| **4 MB Aura payload**     | Saving DOCX to a record    | Download works for any size                                       |
| **100 SOQL queries**      | Per transaction            | Multi-level queries use 1 SOQL per relationship depth             |
| **50,000+ child records** | Giant datasets             | Auto-detected, processed async with cursor pagination             |

---

## Architecture

```
Template (.docx/.xlsx/.pptx)
    ↓
Decompress → Merge XML tags → Recompress
    ↓                              ↓
  DOCX/XLSX/PPTX              PDF path:
  (client-side ZIP)     DocGenHtmlRenderer → Blob.toPdf()
```

| Class                         | Role                                                                 |
| ----------------------------- | -------------------------------------------------------------------- |
| `DocGenService`               | Core merge engine — tags, loops, images, aggregates, barcodes        |
| `DocGenHtmlRenderer`          | DOCX XML → HTML for PDF rendering                                    |
| `DocGenDataRetriever`         | Multi-level SOQL with query tree stitching                           |
| `BarcodeGenerator`            | Code 128 + QR code generation (pure Apex)                            |
| `DocGenController`            | LWC controller — template CRUD, generation endpoints                 |
| `DocGenBatch`                 | Batch Apex for bulk document generation                              |
| `DocGenGiantQueryAssembler`   | 2,000+ child-row path — chunked assembly, parent-tag resolution      |
| `DocGenChartBucketResolver`   | Chart aggregation — in-memory and SOQL `GROUP BY` fallback           |
| `DocGenSignatureController`   | Signing page — token validation, PIN verification, signature capture |
| `DocGenSignatureService`      | Typed-name stamping, PDF generation, verification certificate        |
| `DocGenSignatureEmailService` | Branded signature request and PIN emails with OWA support            |
| `docGenPdfMerger.js`          | Client-side PDF merge engine (pure JS)                               |
| `docGenZipWriter.js`          | Client-side DOCX/XLSX assembly (pure JS)                             |

---

## Version

| Version   | Notes                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------ |
| **1.0.0** | First DocRush release, as an unlocked package. Based on Portwood v3.65.0. Functionality unchanged. |

The release history of the upstream project is in [CHANGELOG.md](CHANGELOG.md). Those entries use Portwood's version numbers and name.

---

## Support

Questions, bug reports and feature requests: [rushidesai7355@gmail.com](mailto:rushidesai7355@gmail.com)

## Contributing

Contributions are welcome. Clone to green tests is three commands:

```bash
npm install          # prettier + the QA harness
npm run org:new      # creates and fully configures a scratch org
npm run qa           # runs every suite and writes a report
```

No Salesforce org yet? `npm run qa -- --offline` runs every suite that doesn't need one.

**Before you write code,** read [`.claude/skills/`](.claude/skills/README.md). It packages the things that make this codebase hard to change and aren't visible from the code — the PDF engine is CSS 2.1 and silently ignores `flex`/`grid`/`calc()`, merge tags resolve through several paths that don't share code, and a whole class of bug only appears in a real package install. If you use Claude Code they load automatically; otherwise they read as plain Markdown.

Full setup, architecture map, and PR guidelines in [CONTRIBUTING.md](CONTRIBUTING.md). Priority rubric in [TRIAGE.md](TRIAGE.md).

## Security

### How Access Is Enforced

| Layer                      | Mechanism                                                                                                                             |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Object CRUD**            | `DocGen_Admin` / `DocGen_User` permission sets — labeled **DocRush Admin** / **DocRush User** (platform-enforced)                     |
| **Field-level security**   | Same permission sets (platform-enforced)                                                                                              |
| **Record sharing**         | Admin-context classes use `with sharing`; signature classes use `without sharing` with access gated by cryptographic token validation |
| **Standard objects**       | `USER_MODE` + `Security.stripInaccessible()` (code-enforced)                                                                          |
| **Signature guest access** | `SYSTEM_MODE` with 64-char SHA-256 token + email PIN verification                                                                     |

No user can access DocRush data without an explicitly assigned permission set. Signature guest users can only access records matching their validated cryptographic token.

### E-Signature Security

| Control            | Implementation                                                                       |
| ------------------ | ------------------------------------------------------------------------------------ |
| Token generation   | `Crypto.generateAesKey(256)` + SHA-256 hash (64-char hex)                            |
| Token expiry       | 48 hours from creation                                                               |
| PIN verification   | 6-digit code, SHA-256 hashed (plaintext never stored), 10-min expiry, 3 attempts max |
| Consent            | Explicit checkbox with audit trail entry                                             |
| Document integrity | SHA-256 hash of final PDF stored on audit record                                     |
| Tamper evidence    | Field history tracking on all audit fields                                           |
| IP capture         | Server-side via `X-Forwarded-For` / `True-Client-IP` headers                         |

### Static analysis

The upstream project reported clean Salesforce Code Analyzer results for its own releases. Those results were not re-run for DocRush, so run `sf code-analyzer run` yourself before relying on them. Rule exceptions are documented in [`code-analyzer.yml`](code-analyzer.yml).

Found a vulnerability? See [SECURITY.md](SECURITY.md).

## License

Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).

---

Maintained by Rushi Desai. Based on [Portwood](https://github.com/Portwood-Global-Solutions/Portwood) by Portwood Global Solutions (Apache-2.0).