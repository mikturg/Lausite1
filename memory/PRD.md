# PRD — Lauofgirly Link-in-Bio

## Original problem statement
Single-page, mobile-first "link in bio" site for creator Lauofgirly (linked from Instagram/TikTok bios). Exactly one destination: a single button ("Viens voir"), repeated twice. No social links. All copy in French, `html lang="fr"`. Palette: cream-rose #FFF4F7 bg, powder pink #F7CAD9 surfaces, hot pink #FF4D8D (CTA only), gold #E8B96A accents, deep plum #4A2233 text (no pure black). Elegant script (Great Vibes) for her name, Plus Jakarta Sans otherwise. Intro animation: kiss mark presses in with bounce + tilt, name writes itself in script, fades out — under 3s, tap-to-skip, sessionStorage-gated, respects prefers-reduced-motion. Hero portrait with name overlay, French tagline, breathing/shimmer CTA, irregular 7-photo gallery with lightbox, kiss motif (gallery corner + button hover/tap), minimal footer, French SEO/OG meta. Assets used as-is from the provided zip, flat in `frontend/public/`. Link is a placeholder constant `PRIMARY_URL = "PRIMARY_URL_PLACEHOLDER"` in `src/App.js` — buttons render normally but don't navigate until swapped.

## Architecture
Static single-page React app (`src/App.js` + `src/App.css`); no backend or database usage. Assets served from `frontend/public/`.

## User personas
Mobile visitors arriving from Lauofgirly's Instagram/TikTok bios.

## Implemented (July 2026, v2 — brand landing revision)
- Intro rebuilt as REAL handwriting: name converted to SVG vector paths from the Great Vibes TTF (fontTools script → `src/namePaths.json`), animated via stroke-dashoffset per glyph, left to right, then ink fill; kiss presses in first; under 3s, tap-to-skip, sessionStorage-gated, reduced-motion skips
- Hero full-bleed edge-to-edge, gradient fade into cream at bottom, script name breaking past the image boundary; desktop crop tuned (`lg:h-[94svh] lg:object-[center_12%]`) so her face is never cut
- Gallery cut to 4 photos (g1, g6, g7, g2) as a horizontal swipe strip with peeking next card, uniform 3:4 crop (`object-[center_18%]`), lightbox kept
- Breathing room: large vertical gaps (mt-28/32), thin gold hairline separators, small letter-spaced caps section labels
- Kiss motif restrained: pale oversized watermark behind gallery + one small print in empty corner; removed from button hover and section label
- Button unchanged: "Viens voir", hot pink #FF4D8D, breathing pulse + shimmer, two placements
- French title, meta description, OG/Twitter tags, `lang="fr"`; all assets used as-is

## Verification done (v2)
375px: intro strokes captured mid-write (partial "L", "Lauof"), sequence completes, page appears; strip swipes with peek; both CTAs render. Desktop 1920px: hero face intact, strip and watermark hold up. Button navigation intentionally inert while placeholder is set.

## Implemented (July 2026, v3 — desktop layout + intro pacing fixes)
- Hero responsive restructure: full-bleed kept below 768px; 768–1023px becomes a centred single column with portrait capped at max-w-md; ≥1024px becomes two-column (45% contained portrait at natural 4:5, right column with script name + tagline + CTA vertically centred), cream fills the rest, soft gradients where image meets background
- Desktop gallery: strip capped (max-w-xl/max-w-3xl) so the next card keeps peeking; watermark repositioned fully inside the visible area; stray corner kiss removed — only the pale watermark remains
- Intro pacing: kiss 0.6s + hold, handwriting over ~1.8s with ease-in-out per glyph, 0.4s hold on the finished name, 0.5s fade — ~3.5s total; still skippable, once per session, reduced-motion skips

## Verification done (v3)
Hero checked at 375px (full-bleed, face intact), 768px (centred contained column), 1024px and 1440px (two-column, face and torso never cropped). Strip peek confirmed at every width; watermark fully on-screen; stray kiss gone. Intro measured at ~3.5s total with slower mid-write capture ("Lauofgi"). Note: verified via screenshot tooling — no testing_agent subagent exists in this environment's toolset.

## Implemented (July 2026, v4 — desktop polish round 2)
- Intro investigation: no viewport gating exists; verified playing identically at 1440px fresh session (root cause of the report: sessionStorage persists across reloads in the same desktop tab, so it never replays on that tab — the requested once-per-session behavior; OS-level reduced-motion also skips it by design)
- Desktop gallery: click-and-drag (window-listener based, snap disabled during drag, drag doesn't trigger lightbox), trackpad/wheel horizontal scrolling (hands back to page scroll at strip ends), and arrow controls on both edges (hidden below 768px, auto-hide at strip start/end); mobile touch swipe untouched
- Desktop hero rework: whole block centred as one unit capped at 1100px with normal gap; portrait larger (74svh, natural proportion); name/tagline/button left-aligned as a group, vertically centred against the image; cream gradient fades on right/left/bottom image edges; generous vertical breathing room
- Bug found + fixed during verification: pointer capture was swallowing card clicks (lightbox wouldn't open) — replaced with window-listener drag

## Implemented (July 2026, v5 — intro replay + desktop investigation)
- Investigation (1440px fresh session, instrumented): intro mounts, is fully visible (fixed/z-60/opacity 1/full viewport), no viewport/touch/width gating anywhere, skip does not auto-fire, SVG dashoffset animates at desktop dimensions. Only remaining gate: prefers-reduced-motion — the likely cause on the reporter's desktop OS (Windows animation effects / macOS Reduce Motion / Linux DEs report `reduce`; incognito does not reset OS settings)
- Intro now plays on EVERY page load: sessionStorage flag fully removed; refresh, new tab, return visit and back-navigation all replay the full sequence
- Skip now works via click, tap AND any keypress; skipping affects only that visit
- Page behind the intro is inert + aria-hidden until the intro finishes
- Kiss press animation tightened to 0.6s per spec

## Implemented (July 2026, v6 — gallery curation)
- Removed 4th gallery card (g2.jpg, pink plaid fitting room) — too suggestive for IG/TikTok bio linking; file deleted from frontend/public (confirmed no longer served as an image)
- Strip now 3 cards (g1, g6, g7), same card size/spacing/peek — no layout change needed, 3-card rhythm verified
- SFW audit of remaining images: hero (face-forward selfie, black top), g1 (pink sweatshirt face close-up), g6 (white hoodie, hand over mouth, face-framed), g7 (black tee, tongue out, face close-up) — all face-centred and fully clothed, none flagged

## Implemented (July 2026, v7 — slower intro pacing)
- Intro stretched to ~5.5s: kiss press 0.9s, 0.7s kiss-only hold, handwriting 2.6s (gentler ease-in-out per glyph), 0.7s hold on finished name, 0.6s fade
- Added subtle kiss "breathing" (scale 1↔1.035 over 3.4s loop) during the holds so the screen never feels dead — disclosed to user
- Skip (click/tap/keypress), replay-on-every-load, reduced-motion skip all unchanged

## Implemented (July 2026, v8 — new tagline)
- Tagline replaced with two forced lines: "T'as eu une grosse journée au travail?" / "J'ai la solution pour que tu passes une belle soirée.." (typographic apostrophes, user's double period kept)
- Mobile: block spans with whitespace-nowrap, full-viewport-width container, 13px (reduced from 16px per user's "reduce rather than wrap" rule), leading 1.9; verified single-line at 375px AND 360px
- Desktop: same two lines, text-lg, max-w-md, left-aligned group unchanged

## Implemented (July 2026, v9 — 3D cherries charm)
- cherries.glb (2.6MB, as-is) in frontend/public, rendered via dynamically-imported three.js (`src/components/CherriesCharm.js`): transparent canvas, no frame, warm hemisphere + directional lighting, auto-normalized scale/centering
- Slow 360° Y rotation (~9s/turn), IntersectionObserver pauses the loop offscreen, prefers-reduced-motion renders a static frame, WebGL/model failure fails silently to empty space
- Lazy: dynamic import after mount, fixed-size host div reserves space (zero layout shift, no spinner), page fully usable before load
- Placement: absolute-anchored to an inline-block span wrapping the script name — beside the "y", offset upward over the photo fade on mobile (92px / 112px md), equivalent spot in the desktop text column (124px / 140px xl)
- Footer attribution line (licence-required): "Cherries by siotech2011, licensed under CC BY 4.0" with both links, muted 10px style
- "Viens voir" button placement untouched

## Implemented (July 2026, v10 — cherries cropping fix + reposition)
- Cropping root cause: camera distance was fitted to the model's frontal bounding box (1.7 units vs ~1.66 frustum height) — fixed by fitting against the bounding SPHERE (covers every rotation angle) with 22% padding
- Charm moved out of the name area: now page-centred below the first "Viens voir" button (single shared placement after the mobile CTA block / after the hero on desktop), 120px mobile / 136px md / 150px lg, gallery top margin tightened (mt-32 → mt-16/20) to absorb the added height
- Name spans reverted to plain text; no charm near the name anywhere

## Implemented (July 2026, v11 — cherries size-up + real clipping root cause)
- TRUE root cause of clipping/off-centre (found via live instrumentation): canvas sized once at mount and never resized — when the viewport changed after load (or mount happened at a different breakpoint), the oversized canvas overflowed its box top-left, shifting the model bottom-right and cutting it at the edge. Fixed with a ResizeObserver keeping renderer size matched to the host div
- Camera fit now: pivot-wrapper centring (immune to the GLB's baked node transforms) + bounding-sphere fit with padding tuned from measured silhouette sweep (1.05 → worst margin 65px at every angle)
- Size tripled: canvas 320px mobile / 360px md / 420px lg; fruit renders ~175px wide on mobile (vs ~55px before); surrounding spacing tightened (mt-12) to absorb height

## Implemented (July 2026, v12 — cherries drag + gallery autoplay)
- Cherries spacing tightened (mt-12→mt-4 wrapper, gallery mt-12→mt-4/8) — deliberate ornament, same model size
- Cherries draggable: pointer events (mouse/touch/pen), horizontal drag spins on Y, throw momentum with exponential ease-down blending smoothly into the auto loop (no snap), touch-action pan-y so vertical swipes always scroll the page, reduced-motion users static but draggable
- Gallery autoplay: continuous ~30px/s drift via rAF, 3× duplicated photos with invisible ±setWidth teleport = seamless infinite loop both directions, pauses on hover/drag/wheel/arrow (1.5s grace), stops offscreen (IntersectionObserver) and for reduced-motion; scroll-snap removed (conflicts with drift)
- Gallery now 5 photos: added g5.jpg + g3.jpg (same card size/crop; g2/g4 permanently excluded, g2 deleted from disk); arrows always visible (infinite strip); 15 rendered cards with unique testids

## Implemented (July 2026, v13 — cherries relight + autoscroll re-verify)
- Cherries relit: ACES tone mapping (exposure 1.15), ambient 0.85 + hemisphere 1.5 + warm key 2.6 + pink fill 1.15 from opposite side; materials patched via onBeforeCompile — saturation ×1.4 and brightness ×1.12 on the sampled texture (texture file untouched), roughness capped 0.55, metalness 0. Result: vivid cherry red, fresh green leaf, glossy but not blown highlights
- Gallery autoscroll re-verified end-to-end per restated spec (implementation from v12 unchanged)

## Implemented (July 2026, v14 — autoscroll diagnosis + robustness fix)
- Diagnosis (instrumented, no changes first): loop fires and moves scrollLeft (~31px/s), no transform fighting, scrollSnapType is none (snap removed in v12), pause flags initialise unpaused, IntersectionObserver reports correctly. Remaining causes: (a) prefers-reduced-motion — the marquee intentionally freezes when the OS reports reduce, which is the case on the reporter's Windows machine (animation effects off); this is the specified behaviour, kept. (b) Structural fragility: `scrollLeft += 0.5px/frame` never accumulates on browsers with integer-rounded scrollLeft (older Safari)
- Fix: float position accumulator — JS tracks exact position and writes absolute scrollLeft each frame; manual interactions resync the accumulator. Seamless wrap unchanged
- Verified: 2.16 cycles at 375px and 2.17 cycles at 1440px, 2 wraps each, zero anomalous deltas, band-consistent

## Verification done (v14)
Two full loop cycles watched at both 375px and 1440px with per-1.5s sampling — continuous drift, invisible wraps, no jumps. If the strip appears frozen on a given machine, its OS is reporting reduced motion (Windows: Settings > Accessibility > Visual effects > Animation effects).

## Implemented (July 2026, v15 — drift speed doubled)
- Gallery drift 30 → 60 px/s (measured ~65px/s effective, ~2.2× faster); nothing else touched

## Implemented (July 2026, v16 — compact cherries block)
- Deleted the "UN APERÇU DE MON MONDE" label and its gold hairline from the gallery section (footer hairline CSS retained — footer still uses it)
- Single shared spacing constant CHERRY_GAP (mt-5 lg:mt-6) governs both gaps around the cherries — they can't drift apart; strip's own mt-12 removed
- Desktop hero: dropped min-h-100svh and bottom padding, text column now bottom-aligns with the image so the charm sits exactly one gap under the desktop button too (right column is no longer vertically centred — required for equal gaps)

## Implemented (July 2026, v17 — outro text block + decorative polish)
- Second pink pill removed. Outro section after the strip: script heading "Un aperçu de mon monde", two-line copy, and SECOND_SITE_URL text link (plum, gold underline draws in on hover, placeholder-inert, constant next to PRIMARY_URL at top of App.js). Top pink button unchanged
- Atmosphere layer: film-grain SVG overlay (5% multiply, static), 26s drifting radial-gradient wash, sparse pale kiss/cherry watermark marks drifting slowly (clipped at page edges, behind content)
- Scroll reveals via one IntersectionObserver over [data-reveal] (fade+rise 16px, staggered transition-delays, once-only); footer hairline draws in via scaleX variant
- Hero portrait parallax: transform-only lag max 22px, rAF-throttled scroll listener, reduced-motion gated
- Refined hover/tap: soft springy easing on cards, button brightness, lightbox close, arrows
- All animation transform/opacity only; reduced-motion gets full styling with zero movement

## Implemented (July 2026, v18 — atmosphere visibility overhaul)
- Diagnosis: all effects were in the DOM and running — but (a) the film grain never rendered at all (SVG feTurbulence data-URI produced no paint) and (b) every other value was tuned near-invisible; (c) the reporter's Windows reduced-motion setting additionally gates all motion effects
- REAL BUG FIXED: grain replaced with a bundled PNG noise texture (src/grain.png, 128px tile — absolute /public URLs break css-loader compilation, lesson recorded)
- Intensities raised per "overshoot" instruction: grain opacity 0.22 (measured 5.8× texture over baseline), gradient washes alpha ~0.8 with ±4% drift on 22s cycle, reveals rise 36px over 1.1s, watermarks opacity 0.15 (identifiable kiss + cherry), hairline draw 1.4s, shimmer alpha 0.55, parallax factor 0.12 cap 48px

## Implemented (July 2026, v19 — grain removed entirely)
- Film grain fully deleted: overlay element, .grain-overlay CSS rule, stale comment, and the src/grain.png texture file. Zero "grain" references remain in src/
- Stacking audit: grain was one of several independently z-indexed background layers (all z-0); its removal changes nothing else — content still layers above via main z-[1]; gradient/vignette/bokeh/marks/glows confirmed intact
- Recorded lesson: absolute /public URLs break css-loader — bundle assets via src/

## Implemented (July 2026, v20 — hero seam + clipped watermark fixes)
- Hero fade replaced with multi-stop eased gradients (6 stops bottom, 5 stops sides), fade distance extended (h-2/5 → 62% mobile / 45% desktop, side fades kept); end colour exactly rgba(255,244,247,1) = page bg
- Kiss bg-mark moved fully inside the viewport (left-[-3.5rem] → left-16 — rotation expands bounds ~35px, accounted for); bottom-right kiss right 6%→10% for rotation headroom; neither sits behind name/tagline

## Implemented (July 2026, v21 — overlap root cause + fix)
- Diagnosis (instrumented scroll sampling): the reveal was NOT the cause. The parallax was — the script name is absolutely positioned INSIDE the parallaxed portrait column, so on scroll the name moved at 0.88× page speed while the tagline moved at 1.0×; they closed 12px per 100px of scroll and collided past scrollY≈300. (Contributing: absolute h1 reserves no layout space for its overhang.)
- Fix: parallax now runs only at lg+ where the text lives in its own column (matchMedia min-width 1024 + reduced-motion gate; transform cleared below lg). Mobile tagline block is fade-only (data-reveal="fade"). Nested reveal on the desktop text column removed (was compounding with the header reveal).

## Implemented (July 2026, v22 — hero goes fully static)
- Deleted (not disabled): the parallax useEffect + heroImgColRef, data-reveal on the hero header, data-reveal="fade" on the mobile tagline block. No scroll-driven or entrance transform remains on any hero element; name/tagline/button are fixed document-flow positions
- Kept per spec: intro animation (pre-page), and everything below the hero (cherries spin/drag, gallery autoscroll, gradient drift, shimmer, bokeh, watermarks, reveals on lower sections, footer hairline draw)
- Note: CTA breathing pulse/shimmer (idle, not scroll-driven) intentionally kept in hero; hero-glow has a static centering transform (never animated)

## Implemented (July 2026, v23 — intro name change)
- Intro handwriting name changed to "lauegauths": SVG paths regenerated from the Great Vibes TTF with the same fontTools pipeline (real glyph outlines, stroke-dashoffset animation unchanged, same timing/kiss/skip). aria-label updated. Hero name remains "Lauofgirly"
- /tmp generator + font were wiped by a pod restart; recreated on the fly (output persists at src/namePaths.json)

## Implemented (July 2026, v24 — full rename)
- "Lauofgirly" → "lauegauths" (all lowercase) everywhere: hero name (mobile + desktop), footer script + copyright, page title, meta description, OG/Twitter tags, noscript, gallery image alts. Intro SVG paths already regenerated for lauegauths in v23 (real glyph outlines). grep confirms zero old-name occurrences in src/ and public/index.html

## Implemented (July 2026, v25 — background music)
- ambiance.mp3 in public/, MusicToggle component (src/components/MusicToggle.js): fixed bottom-right 44px powder-pink frosted button (z-50, below intro), VolumeX/Volume2 lucide icons read from the audio element's real paused+muted state
- Behaviour: preload="none" (zero fetch until first unmute — verified via performance entries), fade-in to 0.25 over 600ms, fade-out then pause+mute, plain `loop` attribute (no seam fades), choice persisted in localStorage ("lauegauths_music"), returning visitors with "on" resume on first interaction after the intro (gated on intro completion), silent by default everywhere
- Bug found+fixed in verification: rAF timestamps can predate performance.now(), making fade progress negative → IndexSizeError; progress and volume now clamped

## Implemented (July 2026, v26 — autostart music)
- Music now starts on its own: muted autoplay arms the element once the intro finishes; listeners on pointerdown/click/keydown/touchstart/touchend/wheel/scroll all attempt unmute+play, and stay attached if play() rejects (scroll/wheel grant no audio permission) — they detach only after the element's "playing" event confirms real playback; fade-in 600ms to 0.25 on confirmed start
- preload "none" → "auto" so the file is ready at first interaction
- Explicit mute via the toggle saves "off" in localStorage and is never overridden by autostart; manual unmute always works and saves "on"
- Toggle button, loop-without-seam-fade, and audio-element-as-source-of-truth unchanged

## Implemented (July 2026, v27 — music volume 0.25 → 0.15)
- TARGET_VOLUME constant lowered to 0.15; all three fade-in paths (autostart confirm, armed-element unmute, manual toggle) reference the constant; fade-out always ends at 0 and pauses+mutes. grep confirms no 0.25 remains

## Implemented (July 2026, v28 — hero kiss watermark deleted)
- Removed the top-left kiss bg-mark (the one clipped by the hero fade behind the name). Kept: the bottom-right kiss mark and the gallery kiss watermark. Nothing sits behind the script name now except the intentional soft radial glow

## Implemented (July 2026, v29 — new ambiance track)
- ambiance.mp3 replaced in place (new file, 15.28s, 250KB). Audio code untouched: plain `loop` attribute, no fades/ramps anywhere near the seam (volume ramps exist only at user start/stop). All behaviours unchanged: autostart on first interaction, toggle, 0.15 volume, localStorage, preload auto

## Implemented (July 2026, v30 — intro sped up to ~4s)
- Kiss press 0.9s → 0.7s; writing starts at 1.2s (0.4s kiss hold) and draws over 1.9s (same gentle easing, same SVG paths); 0.3s hold; fade starts 3.4s, overlay removed 3.9s. Skip/replay/reduced-motion unchanged

## Implemented (July 2026, v30b — background music fully removed)
- Deleted: MusicToggle.js component, public/ambiance.mp3, the App.js import and usage, all interaction listeners, volume fade code, toggle button. A one-line localStorage.removeItem("lauegauths_music") in App's mount effect cleans the stored preference from returning visitors' browsers — the only remaining trace, intentional
- Dependency check: nothing piggybacked on the music listeners (cherries drag, gallery drag/autoscroll, lightbox all have self-contained handlers — retested)

## Implemented (July 2026, v31 — hero primary button + outro button + copy trim)
- Outro line shortened to "Le reste, c'est ailleurs." (same styling/position)
- Outro text link replaced with a soft-pink pill button (.cta-soft: #F7CAD9 fill, plum text, gold hairline border, subtle shadow, 52px, press state; testid now cta-button-secondary); .second-link CSS deleted
- New primary "Viens me rejoindre" button straddling the hero photo's bottom edge (all breakpoints via the shared image wrapper): hot pink, larger/heavier, pulsing glow halo (3.4s) + inherited shine sweep; positioned via a translate wrapper so the glow animation never fights positioning; mobile hero name moved up (bottom-16, overhang removed) to make room; links to PRIMARY_URL
- Reduced-motion: glow + shine disabled, button fully visible

## Implemented (July 2026, v32 — middle button removed, layout tightened)
- Removed the middle "VIENS VOIR" pill from below the tagline — both the mobile/tablet instance AND the desktop hero right-column instance (caught on desktop verification); the CtaButton component became orphaned and was deleted too
- Shared CHERRY_GAP widened (mt-5/6 → mt-8/10) so tagline→cherries→photos reads even after the removal; closing-section rhythm confirmed (text→button 32px, button→hairline 80px, hairline→signature 40px)
- Bottom soft-pink "Viens voir" stays under "Le reste, c'est ailleurs.", above signature/footer

## Implemented (July 2026, v33 — hero name overlay removed, button moved up)
- Deleted the script "lauegauths" h1 overlaid on the hero photo (mobile/tablet only) + its now-unused .hero-name CSS. Name survives everywhere else: desktop text column, footer signature, page title, meta/OG tags
- "Viens me rejoindre" moved from straddling the bottom edge to centred in the lower-middle of the photo (bottom 18%), same size/fill/glow/shine; soft plum blurred scrim behind it for readability over the photo; tagline follows the photo at normal spacing (no dead space)

## Implemented (July 2026, v34 — live URL connected)
- PRIMARY_URL and SECOND_SITE_URL both set to https://www.lauegauths.com — the hero "Viens me rejoindre" and closing "Viens voir" buttons now navigate for real (new tab, rel noopener noreferrer)
- Placeholder guard onClick handlers deleted — grep for "PLACEHOLDER" across src/ and public/ returns nothing
- Note: the "old destination" was never a real URL — both buttons pointed at placeholder constants, now fully gone

## Verification done (v34)
375px: both rendered anchors read href https://www.lauegauths.com/, target _blank, rel noopener noreferrer; hero button styling/glow unchanged in screenshot.

## Implemented (July 2026, v35 — TikTok accounts row in hero)
- Two TikTok links added under the hero "Viens me rejoindre" button: @lauegauthsss and @lauegauths2 (https://www.tiktok.com/@…), target _blank + rel noopener noreferrer
- User-chosen design: two round pills (42px, cream frosted bg, thin gold border, hot-pink TikTok glyph via inline SVG — lucide has no brand icon), centred directly under the button on the photo (shared flex-column anchor moved from bottom 18% → 10% so the button keeps its visual spot)
- Hover: pill inverts to hot pink with soft glow; tooltip showing the handle appears BELOW the pill (v1 had it above, overlapping the CTA — fixed); tooltip also on keyboard focus
- Entrance: opacity-only fade once the intro finishes (class toggled on showIntro) — zero transform, hero stays fully static per the v22 rule; reduced-motion shows it instantly
- g4.jpg: user explicitly chose to KEEP the file in frontend/public (previous deletion plan cancelled)

## Verification done (v35)
Screenshots at 375/768/1366px after full intro: pills sit cleanly under the CTA, no overlap with the face or text, tagline spacing unchanged. DOM check: both hrefs correct, target _blank, aria-labels with handles. Desktop hover captured: pill turns pink, handle tooltip readable below.

## Implemented (July 2026, v37 — bigger, differentiated TikTok pills)
- Pills redesigned from icon-only circles (42px) to full buttons: TikTok icon + visible handle text (0.76rem, weight 600), padding 0.65rem 0.95rem, ~41px tall × ~149px wide — much larger tap area, still clearly smaller than the 56px main CTA
- Pill 1 (@lauegauthsss): unchanged identity — frosted cream bg, thin gold border, hot-pink icon, plum handle
- Pill 2 (@lauegauths2): warm pink-to-red gradient (135deg, #ff7ba2 → #f0447a → #d92b54), white icon + handle, soft breathing glow (box-shadow pulse 3.4s, no transform), red chili 🌶️ inline next to the handle (was a corner badge); hover wiggle kept
- Hover tooltip removed (handle now visible on the pill — redundant); data-handle attribute and ::after CSS deleted; row gap 0.9 → 0.7rem
- Reduced-motion: spicy glow + chili wiggle disabled, tooltip rule cleanup

## Verification done (v37)
375px mobile: row width measured 328px (fits with ~23px margins), pills sit under the CTA without touching face or tagline. DOM check: pill 1 text "@lauegauthsss" with plain class, pill 2 "@lauegauths2🌶️" with spicy class. Desktop hover + row close-up captured — gradient, glow and chili crisp.

## Implemented (July 2026, v38 — hero social group: spacing, label, red chili)
- Gap between "Viens me rejoindre" and the TikTok group widened (gap-4 → gap-6, measured 24px)
- New centred label above the pills: "Mes seuls comptes TikTok" (exact wording) — 0.72rem plum at 72% opacity, letter-spacing 0.08em, nowrap; grouped with the row in a new .tiktok-social wrapper that keeps the intro-fade behaviour (testids: tiktok-social, tiktok-label; tiktok-row kept on the links row)
- Chili fixed: emoji replaced by a hand-drawn SVG chili (ChiliIcon — deterministic red #E63428 pod + green stem, 13px, tilted 12°) inside a 20px cream badge circle so it stays clearly red on the spicy gradient; wiggle kept (rebased to 0° since tilt now lives on the SVG); reduced-motion updated for the renamed fade wrapper

## Verification done (v38)
375px + 1366px screenshots and group close-up: 24px button→label gap measured in DOM, exact label text confirmed, chili crisp and red, no overlap with face or tagline, row still fits (328px incl. label 166px centred). Fixed a self-inflicted JSX brace error (insert landed inside TikTokIcon) before verifying.

## Implemented (July 2026, v39 — hero social group spacing + label prominence)
- Button → TikTok group gap doubled: gap-6 → gap-12 (measured 48px)
- Label sits closer to the pills: .tiktok-social gap 0.6 → 0.45rem (measured 7px)
- Label more prominent: 0.72 → 0.8rem, weight 500 → 600, color rgba(74,34,51,0.72) → 0.92; letter-spacing/nowrap/centring unchanged
- Verified at 375px + 1366px: button still clear of the face, nothing overlaps the tagline below

## Implemented (July 2026, v40 — TikTok refresh + wishlist pill)
- First TikTok account swapped: @lauegauthsss → @lauegirly (https://www.tiktok.com/@lauegirly); @lauegauths2 link unchanged
- Spicy styling fully removed: no more gradient/glow/chili — both pills identical (white-cream bg, pink icon, dark handle); ChiliIcon component, .tiktok-pill--spicy, .tiktok-chili, spicy-glow and chili-wiggle keyframes, reduced-motion entries all deleted
- Pills shrunk: padding 0.65/0.95 → 0.45/0.8rem, handle 0.76 → 0.7rem, icon 18 → 15px, softer shadow — light and secondary
- New wishlist pill under the row: gift icon (lucide Gift, 13px, hot pink) + 2 forced lines ("Si tu veux me faire plaisir et illuminer ma journée 🥹" / "voici ma wishlist de trucs qui me rendraient full heureuse 😍"), "wishlist" bold hot pink; cream bg, thin #F7CAD9 border, 18px radius, 0.6rem text; links to the Amazon.ca wishlist (new tab); fades in with the social group
- Bug found+fixed in verification: the absolute container's shrink-to-fit width forced the wishlist text onto 3 lines — container now w-full; each line span measured at exactly 1 rendered line (375px + 1366px)
- Container anchor bottom 10% → 8% to absorb the added pill height

## Implemented (July 2026, v41 — TikTok restore, CTA decorations, group lowered)
- TikTok pills restored to their pre-v40 state: larger padding (0.65/0.95rem), handle 0.76rem, icon 18px, original shadows; @lauegauths2 back to pink-red gradient + breathing glow + cream-badge red chili (spicy/chili CSS, keyframes, ChiliIcon component and reduced-motion entries all restored). ONLY kept change: first pill is @lauegirly → https://www.tiktok.com/@lauegirly
- CTA decorations added around "Viens me rejoindre" (inside the relative button wrapper, siblings of the anchor so the shimmer's overflow:hidden can't clip them): two white 3-stroke sparkles at the top corners + two white outline hearts at mid-sides; drop-shadow for legibility over the photo, gentle staggered twinkle (2.8s, opacity+scale, delays 0/0.7/1.2/1.9s); aria-hidden, reduced-motion disables the twinkle
- Whole hero group lowered: container bottom 8% → 3% — on 375px mobile her face/lips are fully clear of the button; wishlist pill bottom sits 18px above the photo's bottom edge, tagline untouched
- Wishlist pill byte-identical to v40 (2 forced lines verified again: [1,1] rendered)

## Implemented (July 2026, v42 — CTA decorations matched to user's reference)
- Replaced v41 decorations with the user's exact SVGs: sparkle = 36×24, 3 strokes (white, 2.5px, round caps) — top-left rotated -20°, top-right rotated 20° (symmetric glyph, mirror is a no-op); hearts = 28×26 outline path (white, 2px, round joins)
- Placement per spec (measured in DOM): sparkle bottoms ~7px above the button's top edge, slightly overlapping the corners (top -18px, left/right -8px; rotation lives on the inner svg so the twinkle scale on the wrapper never fights it); hearts vertically centred, 15px outside the button's edges (left/right -42px, top calc(50% - 13px))
- Drop shadow updated to the specified 0 1px 4px rgba(0,0,0,0.25); soft staggered twinkle kept
- Button itself: 2px white border + outer glow 0 0 24px rgba(255,78,141,0.55) — set as a STATIC box-shadow on .cta-hero (so reduced-motion users keep the glow) and as the base state of the cta-hero-glow keyframes (peak 0 0 44px/.65)
- Verified against the reference screenshot at 375px and 1366px: size/position/thickness/spacing of sparkles and hearts match, face fully clear, wishlist unchanged

## Implemented (July 2026, v43 — CTA decorations removed)
- All v41/v42 decoration work reverted: 4 deco spans deleted from JSX; .cta-deco, sparkle/heart positioning rules and cta-twinkle keyframes deleted from CSS; .cta-deco removed from the reduced-motion list
- Button restored to its pre-decoration state: no border, no static box-shadow, original cta-hero-glow keyframes (base 0 0 22px/.35, peak 0 0 48px/.6)
- Kept as-is per instruction: restored TikTok pills (@lauegirly white + @lauegauths2 spicy with chili), wishlist pill, lowered group position (bottom 3%)
- Verified at 375px: zero .cta-deco nodes in DOM, border 0px, original breathing glow measured mid-animation, pills + wishlist intact, face fully visible

## Implemented (July 2026, v44 — CTA decorations restored, subtle outline, button lowered)
- Decorations restored identical to the v42 reference match: user's exact sparkle SVG (36×24, white 2.5px strokes) above both top corners rotated ±20°, user's exact heart SVG (28×26, white 2px outline) centred on each side; positions re-measured: sparkles ~7px above the button's top edge overlapping the corners, hearts 15px outside the edges; drop-shadow 0 1px 4px rgba(0,0,0,.25); staggered twinkle kept; .cta-deco back in the reduced-motion list
- Button outline SUBTLE this time per instruction: 1px rgba(255,255,255,0.7) border (not the previous 2px solid) and a gentler glow (base 0 0 18px/.45, peak 0 0 34px/.55 — down from 24px/.55 and 44px/.65); static base shadow kept for reduced-motion
- Button moved lower/closer to the label: hero container gap-12 → gap-6 (measured button→label gap 24px); container anchor unchanged (bottom 3%)
- Verified at 375px and 1366px against the reference screenshot: sizes, positions, spacing and stroke thickness match; face fully clear; wishlist and TikTok pills untouched

## Implemented (July 2026, v45 — second TikTok pill white again, wishlist +15%)
- @lauegauths2 back to the identical white style as @lauegirly (white bg, pink icon, dark handle), same kept size; spicy variant, chili badge, ChiliIcon component, spicy-glow/chili-wiggle keyframes and their reduced-motion entries all deleted
- Wishlist pill ~15% bigger: font 0.6 → 0.69rem (measured 11.04px), Gift icon 13 → 15px, padding vertical 0.5 → 0.58rem, gap 0.4 → 0.45rem, max-width 100vw-16px → 100vw-8px so the forced 2-line layout still holds at 375px
- Verified at 375px + 1366px: pills byte-identical styles (computed background/color equal), zero chili in DOM, wishlist renders exactly 2 lines ([1,1] measured), decorations and everything else untouched

## Implemented (December 2026, v46 — wishlist link swap)
- WISHLIST_URL changed from the Amazon.ca list to https://throne.com/lauegauths (still target _blank); text, design and everything else untouched
- Verified in the rendered page: href is exactly https://throne.com/lauegauths, opens in a new tab

## Backlog
- P1: Custom OG image (absolute URL) once domain is final
- P2: Optional analytics events on CTA taps

## Implemented (July 2026, v36 — "spicy" chili badge on second TikTok pill)
- The @lauegauths2 pill now carries a small chili badge: 17px cream circle (thin gold border, soft shadow) overlapping the pill's top-right corner, 🌶️ at 10px, tilted 8° (emoji explicitly requested by user); cute wiggle animation on pill hover/focus, disabled under prefers-reduced-motion
- Tooltip for that pill reads "@lauegauths2 🌶️" (data-handle); aria-label extended to "TikTok @lauegauths2, compte épicé" for screen readers
- First pill (@lauegauthsss) byte-identical — verified via DOM check (no .tiktok-chili inside link 1) and close-up capture

## Verification done (v36)
375px mobile hero + desktop hover screenshots + element close-up: badge crisp and subtle, no layout shift, first pill untouched, tooltip with chili readable below the hovered pill.

## Credentials
None — no auth in this app.
