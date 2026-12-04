# Black Belt redesign — vgorla99.github.io

Branch: `feature/black-belt-redesign`

## Concept
"Black Belt Builds": BJJ black belt discipline → production software.
Belt black + gi white, one accent (IBJJF belt-bar red). The nav is the belt: 4 tape stripes fill as you scroll.

## Tasks
- [x] Shared `assets/site.css` + `assets/site.js` (nav, belt stripes, DE/EN toggle, form, quiz)
- [x] Screenshots of live work → `assets/work/*.webp` (desktop + mobile)
- [x] `index.html`: hero, path 2022–2026, products (OktaHub, Original Fighting, PetApp, DianaOS), partner marquee, contact
- [x] `services.html`: hero, live proof (5 sites), 3 ways to work, architecture/security/integrations, quiz with replies, process, FAQ, WhatsApp + call CTAs. No prices. DE + EN.
- [x] Small fixes: photo path (was photo.jpg, file is photo.png → now assets/vitor.webp), duplicate Clerk chip (marquee replaced), DE phone placeholder, timeline to 2026, dead pet links
- [x] Verify: 320/360/390/768/1024/1440, DE/EN, quiz flow, stripes, no console errors, no horizontal overflow
- [x] Commit

## Open (needs Vitor)
- [x] WhatsApp wired (+49 159 06448571); "Book a call" replaced by WhatsApp call-back request (no booking tool)
- [x] PR #1 merged to main (4f1b748), live on vgorla99.github.io
- Update the Original Fighting row to "Live" + link once originalfighting.de launches
- [x] Automaten Zitzmann replaced by Auto Zitzmann (autozitzmann.com, WordPress + Elementor)
- [x] Motion & depth: parallax background (glows, tatami floor, spotlight, grain), giant section words, 3D scroll reveals, phone parallax, pointer tilt; all off with reduced motion
- [ ] Ask Vitor: delete unused assets/work/zitzmann*.webp and photo.png?
- [x] Quiz: stronger buttons (radio dot), fixed double-border bug (`.opt span` matched inner language spans), progressive rule: Q1 unlocks Q2 unlocks Q3; re-click deselects and clears/locks later questions
- [x] Steppers (path, ways, process): desktop selection follows the mouse; mobile pins heading + list and snaps card by card, then releases
- [x] Mobile audit: every link/button inside the viewport, tap targets ≥ 24px (logo, footer, text links enlarged), menu works at 390 and 360
- [x] Hero umlauts (GRÜNDER) no longer clipped by the line reveal; double-tap zoom disabled on iOS (pinch zoom still works)

---

# Creator Kit offer: vgorla99.github.io

Branch: `feature/creator-kit-offer`

Sell setup help and support for Creator Kit. The kit itself stays free on GitHub. Prices in EUR, checkout on Gumroad.

| Tier | Price | Includes |
|---|---|---|
| Free | €0 | the kit on GitHub |
| Try it yourself | €29 | PDF install + use guide, brand templates, 30 days email support (no call) |
| Setup with you | €99 | one live call (~90 min): install + brand setup together |
| Done for you | €290 | install + brand setup done, first reel and carousel delivered |
| Monthly support | €49/month | fixes, monthly content-plan review |

## Tasks
- [x] `creator-kit.html`: own page for the Instagram bio link (hero, how it works, prices, FAQ, WhatsApp). Services keeps a one-line teaser
- [x] `services.html`: Creator Kit section after #ways (DE + EN), 4 paid cards + free GitHub line, Gumroad buttons
- [x] Nav link "Creator Kit" on services and home (desktop + mobile)
- [x] `index.html`: Creator Kit row in "What I'm building"
- [x] `tasks/gumroad-products.md`: product texts to paste into Gumroad
- [x] Verify 360/390/768/1440, DE/EN, no console errors, no overflow
- [ ] PR (Vitor merges after the Gumroad links are real)

## Open (needs Vitor)
- [ ] Create the 4 Gumroad products with the permalinks in tasks/gumroad-products.md, or send the real links
- [ ] Make the €29 PDF guide and brand templates
