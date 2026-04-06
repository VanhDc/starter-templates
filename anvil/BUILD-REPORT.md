# BUILD REPORT — ANVIL

## Reference Site
- **Name:** Darknode
- **URL:** https://www.darknode.army/en
- **Award:** CSSDA WOTD Winner
- **Tech Stack:** Webflow, GSAP + ScrollTrigger, custom JS animations, canvas frame sequence

## Creative Direction
- **Concept:** ANVIL — Championship Motorsport Racing Team
- **Niche:** Premium motorsport / racing
- **Color Palette:** Deep navy-black (#0A0C12) base, bright red (#F90000) accent, cool white (#EEF2F9) text
- **Fonts:** Space Grotesk (headings), Geist Mono (body/data)
- **Mood:** Dark, aggressive, precision-engineered — like a Formula 1 pit wall at night

## Animation Techniques Preserved
All 12 major techniques from Darknode faithfully re-implemented:

1. **Preloader** — blur(30→0px), percentage counter 0→100, translateY slide-up, opacity fade
2. **Grid Square Reveal** — 30×17 grid, ScrollTrigger scrub:1, priority sort (distance + random + sine wave)
3. **Crosshair Cursor** — Custom cursor with coordinate display, padStart formatting, mousemove tracking
4. **Spotlight Effect** — CSS custom properties --mouse-x/--mouse-y, radial-gradient, background-attachment:fixed
5. **Cursor Trail** — DOM element spawning on mousemove, scale(0.6) + opacity:0 after 10ms timeout
6. **Dot Grid Mask** — mask-image with radial-gradient following cursor, 120ms idle timeout for fade
7. **Marquee** — innerHTML duplication for seamless loop, scroll-speed-responsive, direction-aware reversal
8. **Skew Buttons** — lerp function, requestAnimationFrame loop, RGB color interpolation, skewX + counter-skewX on text
9. **Scroll Text Reveal** — ScrollTrigger onEnter/onLeaveBack, staggered classList.add('visible')
10. **Showcase Crosshair Lines** — getBoundingClientRect center calculation, line width 0→100% on hover
11. **FAQ Accordion** — classList toggle, maxHeight animation with smooth transition
12. **Footer Grid Animation** — Scroll-triggered, priority-sorted opacity toggle on grid cells

## Sections (8 total)
1. Hero — fullscreen background image, crosshair cursor, grid overlay, scroll indicator
2. About — spotlight + cursor trail + dots mask effects, split layout
3. Values — 3 sticky-scroll cards (Precision, Strategy, Legacy) with images
4. Goal — Large scroll-reveal text with crosshair cursor
5. Showcase — Car image with crosshair line animation + info blocks
6. Team + Marquee — Team photo + continuous scroll marquee banner
7. CTA — Skew-animated buttons (contact + apply)
8. FAQ + Footer — Accordion FAQ, grid-animated footer with live clock

## Gemini Image Prompts
All images generated with Gemini Nano Banana Pro (sync mode, 16:9, 2K):

1. `hero.jpg` — "cinematic photo of a red racing car speeding on a racetrack, motion blur on background, golden sunset light, dramatic motorsport photography"
2. `precision.jpg` — "close-up of carbon fiber racing car suspension and brake assembly, red anodized aluminum parts, precision engineering detail, workshop lighting"
3. `strategy.jpg` — "race engineer at pit wall with multiple telemetry screens showing performance data, headset on, dark garage with red accent lighting"
4. `legacy.jpg` — "vintage 1960s racing car on starting grid, black and white photograph with selective red color on the car, heritage motorsport atmosphere"
5. `car.jpg` — "sleek red and black formula racing car in wind tunnel testing, blue smoke showing aerodynamic flow, studio lighting, carbon fiber detail"
6. `team.jpg` — "motorsport racing team group photo in modern factory, engineers wearing dark uniforms with red accents, professional team portrait"

## External Dependencies
- Lenis (smooth scroll) — CDN
- GSAP + ScrollTrigger — CDN
- Iconify — CDN
- Google Fonts: Space Grotesk, Geist Mono
