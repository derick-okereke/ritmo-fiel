# Animation recommendations

The brand idea is **rhythm and pulse**. Every animation should feel like a beat, not a flourish. Keep it light on phones.

## 1. Page load (about 1.2s total)
- **Logo bars** rise one after another like an equalizer starting up. Stagger 80ms. Ease-out.
- **DECEMBER** slides up 20px and fades in, 500ms, after the bars.
- **Hook line** fades in 300ms later.
- **Calendar cells** stagger in left to right, row by row, 25ms apart, scale from 0.9 to 1 and fade in.

## 2. Always-on, subtle
- **Pulse rings:** 3 thin circles scale from 0.3 to 3.4 while fading from 90% to 0 opacity, 9s loop, offset 3s each. Centre them behind the title. This is the signature motion.
- **Logo equalizer:** bars gently scale between 55% and 115% height, 1.2s loop, 150ms offsets.
- **Optional:** a very slow parallax drift (±10px) on the rings with scroll.

## 3. Interaction
- **Day hover or focus:** lift 3px, scale to 1.04, 150ms.
- **Day tap, flashcard open:** the overlay fades in 250ms while the card flips in on the Y axis (from -80deg to 0, scale 0.8 to 1, 450ms, cubic-bezier(.2,.9,.3,1.2)). Add a short "beat" scale on the tapped day (1.0, 0.94, 1.0 over 200ms) before opening.
- **Chips inside the card** pop in one after another, 40ms stagger, 200ms each.
- **Close:** reverse of the flip, 250ms.
- **Optional:** swipe left or right on the card to move to the previous or next event day.

## 4. Scroll
- Sections reveal with a 24px slide up and fade, triggered at 20% visibility, once only.
- A sticky mini-header appears after the hero with the logo bars only.
- The equalizer strip under the title can react to scroll speed (taller bars when scrolling faster). Nice to have.

## 5. Optional extras
- **Countdown ribbon** at the top: "3 days to Sleepover" using the next upcoming event. Number ticks with a quick vertical flip.
- **Grain** overlay with a very slow shift (1 to 2%) for a filmic feel.
- **Sticker pills** (games) wobble ±2° on hover.

## Rules
- Respect `prefers-reduced-motion`: turn off rings, equalizer loops and parallax. Keep simple fades only.
- Animate `transform` and `opacity` only, for smooth 60fps on mid-range phones.
- Keep total animation JS small. CSS first. GSAP or Framer Motion only if a timeline is needed for the load sequence.
- No animation longer than 600ms for any interaction.

## Suggested libraries
- CSS keyframes and the Web Animations API cover almost everything above.
- **GSAP** (ScrollTrigger) for the load timeline and scroll reveals, if wanted.
- **Framer Motion** if the site is built in React (shared layout animation makes the day-to-card transition smooth).
