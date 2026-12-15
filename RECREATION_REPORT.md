# Integrated Building Certification recreation pilot

Status: local build passed; local visual review failed; real WWS draft not imported; visual review pending; not accepted.

Source: https://www.integratedbc.com.au/
Routes: `/`, `/services`, `/about-us`, `/contact`.
The About query anchors `wSection_12`, `wSection_9`, `wSection_8`, `wSection_7` remain linked and have corresponding IDs. The local compatibility script applies scrolling; native WWS anchor handling remains unverified.

## Build and content

Astro 7.5.1, Tailwind CSS 4.3.5 and @tailwindcss/vite 4.3.5 are pinned with the existing dependency lock; Node 24.24.0 was used. Four static pages built successfully. Shared header/footer and route-keyed `src/cms/content.json` hold the editable copy, links and image paths. No generated WebWave DOM/CSS was copied into the implementation.

Original content coverage, local routes/assets, horizontal overflow and broken image checks passed at 390, 640, 768, 1024 and 1440 px. Twenty full-page original-vs-local pairs were generated; these are interim evidence, not actual WWS evidence. QA recorded 20 failing findings across the matrix (not 20 failing pairs). No manual visual polish loop was run.

## Visual findings

- At 1440 px the source uses roughly 1200 px of content; the WWS contract caps this build at 1024 px. Desktop spacing, text wraps and image crops differ.
- Desktop hero and partners cards use normal flow rather than the original overlap. The home mobile hero/image order, intro order, image crops, title size and visible navigation differ materially.
- The original tablet layout remains stacked at 1024 px; this build has side-by-side sections there. Services height differs by -36.3%, About by -17.4%, Contact by -41.3% at that width.
- Further full-page height failures: home 640 (+11.4%) and 768 (+19.5%); services 390 (+10.7%) and 640 (+12.1%); About 640 (+11.5%); Contact 390 (-15.4%).
- Full-page height at 1440: home 2773 -> 2879; services 1515 -> 1663; About 3174 -> 3283; Contact 1378 -> 1372. Pixel difference only measures the common area and does not establish acceptance.

## Offline native renderer findings (not an actual draft)

The real converter generated 20 static smoke captures at 1280/768/390 and source widths 1440/1024. Loader checks found no broken images, raw expressions or horizontal overflow. Visual inspection of native home/mobile still shows system-font substitution, rounded button changes, missing tick icons beside benefit labels, and large spacing/order differences. These are unresolved failures; loader success does not establish asset completeness or visual fidelity. Native interactions and actual deployed import remain unverified.

## Assets and integrations

27 original images, inline SVG icons, fonts and one map poster are local under `public/assets/`. `PUBLIC_ASSET_PROVENANCE.json` records the public origin or original page and SHA-256 for every included asset. Montserrat 400 and Ubuntu 400/500/700 use plain family names and repository font files; WWS registration/font rendering remains to verify.

The enquiry fields and required flags are preserved. Email and phone use semantic input types. The Send button is intentionally non-submitting and the form has no service endpoint; no form was submitted. Native WWS form routing/validation is not verified. The original map is a captured public poster with attribution and an external map link, not a live map embed. No tracking, booking or payment integrations were added.

## Required remaining proof

The real reviewed converter was run read-only at importer commit `bff733f9df8ae11f30deb16f43d1c6024742d39e` (clean importer). All four routes converted, with zero blockers and zero missing images after fixing nullable metadata and required-attribute source syntax. Pre-report source snapshot hash: `f2177f35cb167798fd82213c63c88b31da671cf4e454aa5687e6c636943571c2` (same application code, before this report was appended). The final commit and complete snapshot hash are recorded in the external `recreation/ingestion/integratedbc/report.json`; Markdown participates in that hash, so embedding its own final hash here would change it. Status: **needs-review**, not import ready. Font registration and unsupported selectors/interaction states require native renderer review. Artifacts: `report.json`, `canvas.json`, native preview and screenshots are retained in the pilot evidence. Offline previews do not prove a real draft import or interactions. Import only this repository into one new unpublished WWS QA draft using the real GitHub import UI. Reopen that same draft, verify assets and editable headline/image save/reopen, and capture all four routes full-page at 390, 768, 1024 and 1440. Also check native WWS desktop/tablet/phone content columns (1024/640/390). Compare actual WWS images with the original public WebWave captures. Do not substitute local/offline previews or publish a site for this proof.

GitHub remote verification, real draft import, actual visual review and acceptance are separate gates. No completion claim is made.
