# Warisan Kita — Roadmap

## ✅ Milestone 0 — MVP (done)
Scope: prove the core loop works — scan/tap → AR object appears → see cara bermain.

- `index.html` — landing page with a QR code + "Buka dalam AR" link for Congkak.
- `ar-congkak.html` — marker-based AR scene (A-Frame + AR.js, Hiro marker), placeholder 3D
  Congkak board built from primitives (board, holes, beads), with a toggle panel for
  Sejarah + Cara Bermain.
- One game only, no backend, no hosting yet — runs from local files / any static server.

**How to try it now:** run a static server in this folder (e.g. `python3 -m http.server 8000`),
open `index.html` on a phone on the same network, print or display the Hiro marker
(linked on the page), and point the camera at it.

---

## Milestone 1 — Real 3D model + more games
- Replace placeholder shapes with an actual modeled/textured Congkak board (Blender → `.glb`),
  loaded via `<a-asset-item>` / `a-entity gltf-model`.
- Add 2–3 more games from the original list (Batu Seremban, Gasing, Wau) as separate AR pages,
  each with its own marker or switch to **image tracking** (marker = photo of the real board/toy
  instead of the abstract Hiro pattern — much better UX).
- Add simple loading state / error state if camera permission is denied.

## Milestone 2 — Real hosting + real QR
- Deploy to GitHub Pages or Netlify/Firebase Hosting (already in your tech stack) so the site has
  a permanent public URL.
- Generate QR codes that point to the **live** URL, not localhost — print-ready versions for
  physical signage/booths.
- HTTPS is required for camera access on real devices — hosting solves this automatically.

## Milestone 3 — Content & navigation
- Build the full landing page layout from your infographic: hero, "Senarai Permainan" grid,
  per-game Sejarah + Cara Bermain content pulled from a single content file/CMS instead of
  hardcoded HTML (so non-devs can edit text later).
- Add a simple game list/menu page instead of one card per game manually.

## Milestone 4 — Data & interactivity (Firebase)
- Wire up Firebase (per your tech stack) for:
  - Analytics (which games get scanned most).
  - Optional quiz feature from the infographic ("Kuiz" nav item).
  - Optional admin panel to add/edit games without touching code.

## Milestone 5 — Polish for public/real-world use
- Test across real devices (iOS Safari + Android Chrome — WebXR/camera behavior differs).
- Add onboarding hint animation ("point camera here") and graceful fallback for
  devices/browsers that don't support AR (show a 3D viewer or video instead).
- Performance pass on 3D models (poly count, texture size) for slower phones.
- Accessibility pass (alt text, captions for Cara Bermain, readable contrast).

---

### Notes
- Marker-based AR (current MVP) was chosen over markerless WebXR for reliability — it works
  consistently across more phones/browsers with less code, matching the A-Frame + AR.js stack
  in your tech diagram. Markerless can be explored later as a Milestone 4/5 enhancement if
  device support is good enough by then.
- "Bape ye" (pricing) question from your team chat: cost mainly depends on Milestone 1
  (how many real 3D models get made) and Milestone 4 (backend/CMS complexity) — MVP itself is
  effectively free (static hosting, open-source libraries).
