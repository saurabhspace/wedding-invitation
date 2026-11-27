# Saurabh & Simran — Wedding Invitation

A static invitation for **2–4 December 2026** at our home in Village Behlaog, Theog, Shimla. The theme uses a charcoal textured background, gold calligraphy, ornate frames and jewel-like floral dividers. The home section uses the supplied hillside photograph.

## Page and assets

- `index.html` — invitation, supplied couple portrait, dates, timeline, home photograph, directions, confirmed family details and per-day WhatsApp RSVP.
- `assets/styles.css` — responsive English/Hindi typography, dark texture, lamp flame and reduced-motion styles.
- `assets/app.js` — lamp entrance, scratch/tap date reveal, English/Hindi toggle, countdown, guest steppers, WhatsApp drafts, optional map, sharing and RSVP decline confirmation.
- `assets/images/couple.webp` — optimized copy of the supplied portrait; the source upload is unchanged.
- `assets/images/home.webp` — optimized supplied home photograph, preserving the complete 1536 × 645 panorama.
- `assets/images/brass-diya.webp` and `gold-divider.webp` — original generated decorative assets optimized for the page.
- `assets/decor/entrance-gate.svg` — original ornamental gate with cool and golden lighting layers; ten small side lamps are drawn in HTML/CSS.
- `assets/decor/ornate-frame.svg` and `midnight-texture.svg` — original page graphics. Earlier artwork remains available in the repository.
- `assets/calendar/*.ics` — individual all-day dates and a combined three-day reservation.

## Home photograph

The supplied photograph is shown in a gold double frame with a dark mat, preserving its full panoramic view. It is lazy-loaded, and the photo and caption link both open the larger image in a new tab. The original upload is unchanged.

To replace it later, update `assets/images/home.webp`, the intrinsic width/height and descriptive alt text in `index.html`, and both English/Hindi captions if needed. Update the photo cache key in its image source and both full-photo links.

## Confirm details before changing them

The confirmed Hindi spelling of Behlaog is **बेहलावग**. Keep it consistent in the invitation and its translations.

Ceremony names and timings now follow the provided printed invitation card (2–4 December 2026); the bilingual programme is shown in the timeline and calendar descriptions. All times are IST. The card lists the groom’s parents as Sushma and Shriram Sharma, bride’s parents as Nisha and Vinod Sharma, and venue as Village Behlaog, P.O. Bagari, Tehsil Theog, District Shimla. Unfinished family messages, the unconfigured song and the optional synthesized soundtrack have been removed from the guest-facing website.

The countdown now leads to **2 December 2026 at 08:30 IST**, the first listed ceremony (Sarvarambh). `CELEBRATIONS_START`, its accessible label, countdown note and translations agree.

Calendar entries reserve whole days and include the printed ceremony timetable in their descriptions; durations have not been invented. The combined event uses `DTSTART:20261202` and exclusive `DTEND:20261205` to include 2–4 December. Keep UIDs stable and update DTSTAMP when editing calendar events. Device import behavior varies.

## RSVP and external links

`RSVP_NUMBER` in `assets/app.js` is the WhatsApp recipient. Keep it consistent with visible telephone links. The form collects 0–30 guests on each day and starts at zero guests for all dates; counts include the person replying. All-zero counts require explicit confirmation before opening a decline draft. The message opens as a draft, and is sent only when the guest presses send in WhatsApp. Nothing is stored by the website.

The user-supplied Google Maps destination is `https://maps.app.goo.gl/5CuLgdrWjD6mnpYo6?g_st=ac`. The generic village-area embed was removed so guests do not mistake an approximate village search for the precise location. The decorative location teaser remains, followed by the direct Google Maps button. Confirm the map pin reaches the intended home entrance on a phone before distributing.

Sharing uses the device share sheet when supported, otherwise clipboard copying or a selectable-link dialog. Open Graph metadata points to the existing couple photograph for link previews. Preview generation depends on the receiving app and its cache. Share the deployed URL, not a preview URL.

## Interactions and accessibility

The entrance is enabled only by JavaScript; without JavaScript the invitation is readable. A tap lights the central wick immediately, warms the gate and side lamps after 420 ms, reveals the names after 1.4 seconds, then opens the invitation after 3.8 seconds. The same lit gate stays behind the welcome. Reduced-motion visitors open the invitation immediately; changing that preference during the sequence also completes the entrance and clears its timers. Date cards support scratching, tapping and keyboard activation. Native number fields remain editable as an alternative to guest +/- controls. English is the default language. Unfinished music controls have been removed. Reduced-motion preferences suppress animated transitions, flicker and section reveals.

## Preview and hosting

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`. For GitHub Pages choose **Settings → Pages → Deploy from a branch → main → / (root)**. No build step or backend is needed. Publish all referenced files. Bump the corresponding CSS/JS `?v=` versions in `index.html` when changing either asset.

Google Fonts and optional Maps require internet access; local font fallbacks are provided. Public hosting exposes invitation content, portrait and contact details.
