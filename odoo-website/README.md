# Monynha Softwares — Odoo website

Canonical public URL: https://edu-facodi.odoo.com/monynha (website 2, page 23, view 4146, key `website.monynha-public`). English: `/en/monynha`. The FACODI homepage remains separate. Website 3, page 22, view 4145 (`website.monynha-softwares`) is an isolated preview.

## V13 — Playful Studio

- `monynha-public.xml`: canonical public QWeb snapshot.
- `monynha-homepage.xml`: isolated preview snapshot.
- Official contact: monynha@facodi.com.
- GitHub organisation: https://github.com/Open2Tech — O2 is the Monynha Softwares GitHub identity.

Both templates have eight sections, PT/EN content, rounded neobrutalist components, original SVG branding, local typography, responsive navigation, portfolio, case studies, FAQ and a native expandable fairy message. The AI/automatic diagnostic wizard was removed in V8. Contact is direct via email; no automatic submission or CRM integration is enabled.

Motion is CSS-only and includes reduced-motion support. V13 removes 42 flat rules exclusively targeting retired markup (5,432 characters per template); the public QWeb source is 82,576 characters after adding the new interaction. This is a source-size comparison, not a network or Lighthouse measurement.

## Odoo assets

These are existing public assets associated with website 2 and view 4146. IDs are instance-specific; check ownership and MIME type before restoring on another instance.

| Attachment | Purpose | Source |
| --- | --- | --- |
| 1742 | Founder photograph | open2.tech/odoo/assets/marcelo.jpg |
| 1743 | Historical Open2 homepage screenshot | open2.tech/odoo/docs/homepage.png |
| 1744 | Space Grotesk variable font | google/fonts/ofl/spacegrotesk |
| 1745 | SIL OFL 1.1 license | google/fonts/ofl/spacegrotesk/OFL.txt |

## Validation and rollback

API readback confirms both views and snapshots match. Structural checks cover anchor destinations, unique IDs, SVG references, eight sections, contact policy and absence of new scripts. Browser rendering, anonymous asset responses, keyboard interaction and language switching still require verification. Public page is published but indexing remains disabled pending browser validation. The preview and public snapshots differ in template key and locale destinations.

Restore only after checking website, view identity and current content. V12 rollback references: public commit `8b596be170bd932399c8f2ab8ff7455c93891366`; preview commit `22c47202b458dde08e45b63af3a5df4a35b664bb`. Never overwrite global homepage views. Do not change website-level domains, authentication, or email routing.

Next: visual acceptance and real portfolio imagery with provenance; avoid adding speculative functionality or unnecessary frontend weight.
