# Project memory

## Product intent & audience

- Digital Nikkah (Islamic marriage) invitation web app.
- Audience: wedding guests receiving a shareable link; hosts are the couple/family customizing it.
- Guest-facing flow: elegant intro card → event details, countdown, and invitation content on scroll.
- Venue section now includes a marriage-hall photo card; tapping it opens the location in Google Maps.

## Brand personality & voice

- Elegant, romantic, ceremonial; traditional Islamic wedding aesthetic with a premium feel.
- Bilingual experience with EN/Tamil toggle — copy should stay respectful and formal-warm.

## Visual design & UX direction

- Established palette: plum/deep purple background with gold accents (gold-on-plum theme).
- Geometric Islamic pattern background; gold dust/particle ambient effects already present.
- Ornamental/gold-framed typography; centered, invitation-style layouts.
- Mobile-first, scroll-based guest experience; sections separated by decorative rules (currently "✦").
- Venue photo styled as a gold-framed card acting as the map trigger (whole card tappable).
- Couple names must not clip on small screens — responsive name sizing applied, including Tamil script.
- Suggested (not yet built) upgrades proposed to user:
  - Floral/arch motif in a gold-framed hero.
  - Envelope/fold-out 3D opening animation on intro card tap.
  - Countdown as gold-ringed medallions with subtle shimmer on tick.
  - Hand-drawn floral/lattice SVG ornamental dividers.
  - Slow-drifting lantern/crescent glowing background accents.
  - Slide-up + fade scroll-reveal animations for headings/text (currently opacity-only).
  - Sheen sweep across couple names on load.
  - Background nasheed with mute/unmute toggle.
  - "Our story"/engagement photo gallery section.
  - Polished WhatsApp/social share preview card (styled og image).
- Top-priority picks recommended: couple photos, animated opening, countdown medallions.

## Decisions, constraints & rationale

- Prioritized enhancements by visual impact per guest first impression (hero, opening moment, countdown).
- Animations should stay subtle/refined to match the ceremonial tone — avoid flashy or heavy effects.
- Venue photo → map-open pattern chosen because the exact supplied hall image wasn't available as a project file; a verified wedding-venue photo is used as a placeholder.
- A lightweight syntax check for the embedded page script was added since no type-check command is configured.

## Open questions & assumptions

- Awaiting user's choice on which suggested enhancements to implement.
- Assumed single-event (Nikkah) page; event date/time and venue details exist in app but not yet captured here.
- Exact marriage-hall photo asset should be replaced with the user's real image when provided.
- Music file availability unconfirmed.
- Share-card (og:image) support depends on hosting setup — not yet verified.
- Exact Google Maps link/venue coordinates not captured here; confirm the correct destination URL.