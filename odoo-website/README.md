# Monynha Softwares — Odoo website

Canonical entry: https://edu-facodi.odoo.com/monynha (website 2, page 23, view 4146, key `website.monynha-public`).
Explicit locales: `/pt_PT/monynha` (Portuguese) and `/en/monynha` (English).
The FACODI homepage remains separate. Website 3, page 22, view 4145 (`website.monynha-softwares`) is an isolated preview.

## V16 — Playful Studio

- `monynha-public.xml`: canonical public QWeb snapshot.
- `monynha-homepage.xml`: isolated preview snapshot.
- Official contact: monynha@facodi.com.
- GitHub organisation: https://github.com/Open2Tech — O2 is Monynha's GitHub identity.

Both templates contain eight sections, bilingual content, original SVG branding, native CSS motion, rounded neobrutalist components, locally hosted Space Grotesk, responsive navigation, portfolio filters, two expandable image galleries, three case studies, FAQ, a native fairy message and three expandable service-specific email briefs (six language-specific mailto variants). No automatic submission, diagnosis, AI or CRM integration is enabled.

V16 introduces shared tokens for radii, shadows, sticker colors and focus; fixes the navigation's grid layout and explicit locale URLs on the public page; gives the heading an accessible name; and sets `website_meta_og_img=/web/image/1747` on both views. No exactly identical standalone scoped CSS rules were found in the V16 deduplication check. Prior V13 removed 42 retired flat rules.

## Design system

| Token | Value |
| --- | --- |
| Ink | #0b0b10 |
| Dark background | #171220 |
| Violet | #9767e4 |
| Lilac | #d6baff |
| Paper | #fafafc |
| Mint | #a8f5cb |
| Sticker pink | #ffb3d9 |
| Sticker yellow | #fff0a8 |
| Radius | 10 / 14 / 22 / 28px |
| Hard shadows | 3 / 4 / 5px |
| Focus on light surfaces | #6940ab |

Use native semantic controls and prefer CSS-only finite motion. Respect prefers-reduced-motion. Keep illustrations separate from meaningful text, use source artwork only with verified provenance, and avoid unnecessary libraries.

## Odoo assets

Instance-specific attachment IDs (website 2, view 4146). Check ownership, visibility and MIME before restoring.

| Attachment | Purpose | Source |
| --- | --- | --- |
| 1742 | Founder photograph | open2.tech/odoo/assets/marcelo.jpg |
| 1743 | Historical Open2 homepage | open2.tech/odoo/docs/homepage.png |
| 1744 | Space Grotesk font | google/fonts/ofl/spacegrotesk |
| 1745 | SIL OFL 1.1 license | google/fonts/ofl/spacegrotesk/OFL.txt |
| 1746 | FACODI promotional image | Open2Tech/facodi/facodi/public/social-preview-default.png |
| 1747 | Original Open2 social artwork | open2.tech/odoo/assets/base-colors.png |

## Validation and rollback

2026-11-29: anonymous public content and head metadata verified on both explicit locale URLs after V16. Portuguese and English hero texts, official contact, spaced heading and OG/Twitter image references are correct. The unprefixed URL may redirect according to visitor language. The native language-cookie redirect returned English in an anonymous fetch, so public language switches now link to the explicit locale paths.

API readback and exact GitHub snapshots verified. Structural checks cover unique IDs, anchors, eight sections, contact and no new scripts. Actual visual layout at desktop/mobile viewport sizes, asset decoding, keyboard interactions and motion still need browser acceptance testing. Noindex remains enabled deliberately. Site name and favicon remain inherited from FACODI; never change website-level branding just to modify this page.

V15 rollback references: public commit `87f81c37d763c2430806a538aad2762373c04995`; preview commit `e15ae9614b0570af18d49ba37d02cae1b0ebc634`. Previous OG image field was unset on the public view. Restore only after verifying target website, view, existing metadata and current source. Do not change website-level domains, authentication or email routing.

## V17 — Launch acceptance

Both QWeb views now pass explicit `no_header` and `no_footer` to `website.layout`, with a page-specific `pageName` and a host/privacy credit in the Monynha footer. Touch targets, focus indication, narrow-screen heading wrapping, and reduced-motion rules were strengthened. API readback and exact GitHub snapshots passed. Public and explicit PT/EN URLs continue serving the core Monynha content and correct social image reference. FACODI root still serves its own homepage. However the public extraction still lists inherited FACODI links and omits the new host credit, so header/footer isolation is not confirmed at rendered level. Interactive browser acceptance was blocked by insufficient TinyFish credit; no further runs were started. Keep noindex enabled until visual acceptance. V16 rollback: public `32502953da56f39432e5d2b11fa61a6fec0236bf`, preview `abbf267b175e5123bfcb9f405475428f3d053287`. No website-global layout views were changed.

## V18 — Brand isolation

The original Monynha mark already embedded in the public hero is archived as `assets/monynha-favicon.svg` (public backup branch). Attachment 1748, website 2/view 4146, image/svg+xml, 5,206 bytes, is the page-specific favicon. `monynha-brand-meta.xml` is the exact snapshot of active website-specific inherited view 4147 (`website.monynha-brand-meta`, parent 1274, priority 90). Its two attribute overrides are conditional on main_object being website.page ID 23. Do not apply to other websites or alter parent 1274. Anonymous post-change fetch confirmed Monynha PT and EN both emit favicon `/web/content/1748` and `og:site_name=Monynha Softwares`, while FACODI root retains its own favicon and site name. Rollback: deactivate view 4147 only after verifying identity; original parent remains unchanged. The Odoo native layout uses d-none on header/footer when page visibility flags are false; link extraction alone is not evidence of visual visibility. Interactive browser acceptance remains blocked by the previous insufficient-credit result. Noindex is retained pending visual acceptance; no extra browser run initiated. Page 23 remains published.

## V20 candidate — responsive hero and visible briefing anchors (NOT deployed)

Both V19 snapshots are updated on `monynha/v20-responsive-briefing`. Service card fragments now target always-visible native `summary` elements rather than potentially hidden bodies of closed details. A targeted summary is highlighted; it can be opened manually using keyboard or pointer. No claim of auto-opening. Fluid hero heading sizes, full-width small-screen CTA buttons, removal of oversized hero minimum height, adaptive spacing, and a more precise briefing privacy statement are included. Structural assertions passed on both candidates, and GitHub readback matched exactly. The Odoo connector returned its hard daily limit (500/500, resets midnight UTC); no live read/write after the error. Do not merge these snapshots into the deployed backup until actual deployment is reconciled. Before applying, confirm instance, website IDs, keys and exact V19 live arch against base branch, then apply only the two views 4146 and 4145; validate readback, public PT/EN, metadata, links and visual mobile/desktop acceptance. Preserve view 4147 and all FACODI global records. V19 rollback commits: `bc7b2968a8593d19e975012fe3677e3826720fd1` and `852da12a9dc101f73ef8c6aec3e5c4d34d730a99`. Noindex unchanged; no emails sent.

### V20 — direct connector reconciliation (2026-11-29)

The user-selected Odoo API Connector authenticated to edu-facodi.odoo.com and returned both live views. Their exact V19 QWeb contents match the deployed GitHub branch; 4146 contains 100,228 characters and 4145 contains 100,267. Both V20 candidates passed all static identity, anchor, asset, contact, six-email-template and script checks. Generic `odoo_write` rejected the full-QWeb request with invalid arguments; immediate readback confirmed both views remain V19. The dedicated `odoo_atualizar_qweb_pagina` advertises a 50,000-character maximum, below the existing templates' length. A page-specific inherited patch was prepared and checked (3,491 characters each), but `odoo_create` explicitly excludes `ir.ui.view`, so no inherited view was created. Do not retry invalid operations, bypass limits, or mark this PR deployed. Required capability: authorized full-QWeb writes at a bounded size above 105,000 characters with expected hash and readback, OR page-scoped inherited view creation with parent and website validation. Keep this PR draft until actual deployment succeeds. No changes to live pages or FACODI were confirmed in this attempt.

### V20 — incremental deployment handoff

The common, website-scoped inheritance payload is now versioned in `patches/v20-responsive-briefing.xml` (3,626 characters). `patches/v20-deployment.json` identifies the two allowed parent views, websites, unique extension keys, exact baseline/candidate Git blobs and rollback. The patch has eight narrowly targeted XPath operations: insert the V20 stylesheet after the existing style, move each of the three fragment IDs from its collapsed content to the visible summary (two operations each), and replace the briefing privacy paragraph. Verified each expected target exists once in both V19 snapshots; the equivalent text transformation, with the CSS appended to the original style for comparison, exactly reproduces both V20 full-template candidates. These are source-level checks, not an Odoo inheritance compilation or browser test.

When the new connector exposes scoped QWeb extension creation, verify the configured instance, page IDs 23/22 and parent view identities, current source against the manifest baseline, and absence of conflicting extension keys. Dry-run both proposed extensions, create only the matching website-scoped views, verify each returned ID, parent, website, active state and stored XML. Confirm PT/EN public rendering and three accessible destinations without submitting email. If only one write succeeds, reconcile and explicitly roll it back or complete the other; do not retry blindly. Keep indexation and FACODI global layout unchanged. Do not apply both the incremental patch and the full V20 snapshots: if inheritance is chosen, retain V19 base snapshots and archive the new extension records separately before merging. The current PR remains draft and no Odoo record was written in this round.

### V20 — deployed and verified (2026-11-29)

The updated Odoo API Connector exposed hash-guarded literal replacements and a new inherited-view operation. Both live V19 page sources matched their baseline, and eight literal replacements reproduced the candidate exactly. The first public write was persisted but the connector's hash confirmation detected XML serialization of a CSS child selector (`>` to `&gt;`). Reinspection in PT-BR, PT-PT and EN-GB showed the expected V20 with that single difference. Replaced the selector with explicit descendant selectors, simulated again, and applied both updates. The connector returned `verificado` and independent readback matched both final hashes and GitHub snapshots. Public hash `682628895b56a827907e94f20adb632eea8092930de0c91e079e662547f3ca8e`; preview `358c3360a976e591bab246160391b53ff47645594da241d654078d4610b125f6`. Anonymous PT/EN responses confirmed new briefing privacy wording, three fragment URLs, original Monynha favicon and metadata. FACODI homepage retained its own identity. The inherited XML is a historical alternative: DO NOT APPLY it on top of V20. No new inherited views created. Visual acceptance of scroll, mobile layout, and animation remains pending; noindex retained. No emails sent.

### V21 — illustrated service cards (2026-11-29)

Added three original decorative inline SVG service illustrations (software, integrations, automation), three pastel panels, hover-only motion with reduced-motion fallback, aligned service CTAs and a bilingual method connector. Five literal replacements per page, +4,308 characters in the public source, no external assets or JS dependencies. Initial public write persisted with SVG namespace attribute ordering normalized by Odoo; reinspection confirmed only the intended fragments changed. Preview used the normalized SVGs and returned `verificado`. Final hashes: public `8a4a5a693bc4121cc4538b7864e9e95ca4f266e703f68b4e1671a026f70cedac`; preview `e7de8ddd980d3d492830b1fc2ea2ece96f2aeeb830fbf2c2fa12ca4a79dd99d5`. Both exact GitHub snapshots read back. Rollback baseline V20 merge `722187d075fdb29294ab8dc56324585d011028a8`. No changes to metadata extension, site globals, or indexing. Browser visual acceptance still pending; no email submission.

### V22 — tactile controls and cleanup (2026-11-29)

Unified open-state indicators and interaction feedback in FAQ, fairy note, briefings and gallery disclosures; improved keyboard focus and filter selection states, 44px touch targets, and dark CTA shadows. Fixed Portuguese filter label (`criações`, not `criaturas`). Removed five unreferenced keyframes and one unused scoped rule, 685 characters per template; net +1,656 characters per template with new styles. Eight exact literal changes simulated and verified through the Odoo API Connector; readback matched hashes and GitHub source exactly. Public `4b5a4d21e33f4061712b3ef71e2d8fdc1332b7dfb6ac06426c4087af7430c2e1`, preview `eb7cac66d39625a1a1b5fb34dcb696bc404f3bd48a0bb19b35d63d0412073d53`. Rollback V21 public `0bbf3fe30b4674f78f3d05a8ecaec29e09a192e1`, preview `c72896cc820c401560fbb6fe7a072042956b7f00`. No scripts or new external assets. Visual/keyboard behavior needs browser acceptance; noindex retained, no global FACODI changes.

### V23 — CSS consolidation and root-domain reconciliation (2026-11-29)

Removed 36 fully superseded standalone CSS rules from each V22 template (2,713 characters removed, net reduction 2,616 after version comment). Every removed rule had a later retained unconditional rule with the identical selector covering all its declarations. Retained all media/support rules, referenced keyframes and the exact non-style markup. Full-source update through the expanded 250k page tool was simulated and confirmed with SHA-256, independent readback and exact GitHub backups. Final public hash `fedb3f19d6b28f78cb197a34f3a2905b651d90017d254cdd93ba1cad90660f43`; website 3 root `4cf5edd4e5e91ce48d282b43e67128296363aa35d2a5e2b9e98fa9992f1109d4`. V22 rollback commits `93e662d0cfa73db031caf3f6f27b4296c32c53c3` and `7cf104b9bec114e967f6f2a16aa513d8ec31a1f5`. Static cascade analysis is not visual browser acceptance.

The user clarified Monynha's URL is https://edu-facodi.odoo.com/. Website 3 is named Monynha Softwares and has its own published homepage `/` (page 22, view 4145), with configured domain `https://edu-facodi.odoo.com/monynha`. However website 2 owns the exact host `https://edu-facodi.odoo.com`, and anonymous root requests currently return FACODI (page 7/view 2467); its published Monynha page is page 23 at `/monynha`. A path in website.domain does not establish independent hostname routing. Both Monynha pages updated; no global domain/route, homepage or FACODI data changed. Root reassignment needs an explicit plan preserving FACODI's existing home and all routes; do not overwrite it as a frontend cleanup. Indexing unchanged. Browser acceptance remains pending.

#### V23 — root routing update observed during acceptance

A subsequent Odoo read confirmed website 3 now owns `https://edu-facodi.odoo.com` and website 2 domain was changed to `https://edu-facodi.odoo.com/FACODI` outside this round's edits. Page 22 remains published at `/` and both Monynha snapshots are V23. Public fetches were inconsistent during acceptance: one root request returned Monynha with website 3 favicon and three service fragments; later root, EN and PT requests returned FACODI with website 2 metadata and a `/FACODI` canonical prefix; `/FACODI` and the former localized `/monynha` paths returned 404 in the checked requests. This is a routing/configuration issue, not evidence of a QWeb write failure. Desired canonical URL per user is now the host root. Do not claim stable anonymous root routing or publish indexation until it is reconciled; avoid changing shared domains without checking FACODI dependencies. No domain changes made by this round.

### V24 — contrast correction from user browser screenshots (2026-11-29)

User screenshots from the root PT homepage confirmed dark-on-dark headings and tags in the About section and apparently blank code stickers. Both Monynha views now use explicit foregrounds for dark Labs/About, project/studio panels, footer, light sections and controls; preserve dark text on pastel stickers, light text on dark buttons, and appropriate focus colors. The greeting is `Olá, Monynha` / `Hello, Monynha`. Two decorative code glyphs changed to literal `{ }` to avoid potential HTML/typography rendering issues. No changes to routing, global theme, images, animations or email. Simulated five literal replacements per view, verified source and exact GitHub backups. Root website 3 hash `b7debc646f2da59d5e9e5ad6e6a2e4d10a634a2aad9caa4fcef15136fb44aae9`; legacy website 2 hash `901da539d9921143397771581a35fe59be76343938f50c2f4c5c3424a8e7f3b8`. V23 rollback: root `6f837a28594e72fd1ff158f38174594b29104c5a`, legacy `537124e5994655619cd2b3dede24e44090bbf4fd`. Updated colors have not been verified through a post-change visual browser screenshot; do not claim WCAG conformance for the entire site.

### V25 — root homepage language and SEO metadata (2026-11-29)

Website 3 homepage page 22/view 4145 uses direct `/pt_PT` and `/en` links for both desktop and mobile (four href changes, no other source changes). Verified QWeb SHA-256 `5c462649403d20092a4df63e4ba7aa1098a8d49a7524329875847fe056e17653`; GitHub exact backup commit `470d520c5ba52525989250cfbf0f99cb748c7e89`. Page 22 title/description updated and verified in pt_BR, pt_PT and en_GB; noindex remains false for website_indexed. Legacy page 23 was not edited. Static color pairs from V24 were checked, not computed browser styles. Odoo 19 upstream `addons/website/models/website.py` `_get_current_website_id` compares host/port and selects the first matching website; paths do not isolate websites, and forced session website can override selection. Both site 2 and site 3 share edu-facodi.odoo.com; site 2 sequence 10 and site 3 sequence 99. Anonymous checks still returned FACODI; user screenshot showed Monynha. Proposed routing resolution: distinct hostname for FACODI after confirming existing deployment and DNS, or explicit supported single-site path architecture; do not simply swap sequences or overwrite FACODI. No global routing changes made, no indexation enabled. Rollback V24 root `3d1558be5b7cbae4bc0b3bf496a31caa3955b971`; prior page 22 PT descriptions `Esta é a página inicial do site`, EN title/description previously Portuguese. Browser acceptance and anonymous routing remain open.

### V26 — source-backed case study enrichment (2026-11-29)

Added three native bilingual technical disclosures to the existing FACODI, Lead Generator and Open2Tech case cards, each with three documented implementation points and a direct README source. Source snapshots inspected: Open2Tech/facodi facodi README blob `b9bbc738f17b76b2c7ed128105b19d8920f4e021`, Lead-Generator-Form main README `8c343de9a8ec8d6a7f8a46e5e20275a8f22b8b77`, open2.tech odoo README `1bbb8792ba78be4789a700dc783a7c4cc2cefdb5`. Historical project features are described as such, not new live service guarantees. No client claims or metrics added. Pastel disclosure panels, 44px controls, focus and reduced-motion fallback; no JS dependency. Four literal replacements per view, +4,509 characters each. Both Odoo writes returned verificado and independent readback matched exact GitHub backups. Root SHA-256 `eb2f8c3eee8000b9d4c46bc3d6fca188fefa3f4bb4affe43876b1553ff2c695a`, legacy `bcdec5b88e62cb42f6a2d9ae13b10d04bbbbfa25ac3be57304cec08535109fb1`. Rollback root `470d520c5ba52525989250cfbf0f99cb748c7e89`, legacy `c7e9650d324ba6408191815afbea413b9ab94c57`. Domain work explicitly deferred by user; no routing, publication flags or indexation changes. Visual/browser acceptance of the new disclosures is still pending.
