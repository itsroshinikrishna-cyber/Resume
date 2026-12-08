# Glance card – scroll-driven star (dev spec)

Source: Figma "filler-card-Claude" (Card XL, Star frame). Reference prototypes: `star-card-animation.html` (auto-playing), `star-card-scroll.html` (real scroll). Asset: `star.svg` (188×188, white @ 20% opacity).

Figma note: "The star needs to move from top to bottom as the user scrolls up."

## Card (XL)
- 194×427, radius 24, fill `#FCF0CC`, 1px border `rgba(147,117,254,.1)`, `overflow: clip`
- Star sits behind content, 188×188, resting at `right:-46px; bottom:-39px` (top-left = 51, 277 in card space)
- Text: Manrope Medium 16/24, letter-spacing 0.15

## Scroll progress
`p = clamp((viewportBottom - cardTop) / (viewportHeight + cardHeight), 0, 1)`
0 = card top just entering at the bottom of the viewport, 1 = card bottom just leaving the top. Driven by scroll position (not time); runs backwards when scrolling back.

## Star motion
Star stays 188px. Its target `translateY` runs from `-39px` (cropped by the top edge by the same 39px it is cropped by the bottom edge at rest) to the resting position (`277px`) as `p` goes 0 → 1 (through the ease below).

### Easing
Simple ease-in-out on the scroll progress: `e = p*p*(3-2*p)` (smoothstep), then `translateY = -39 + e*(277+39)`. No spring or physics. Runs backwards when scrolling back.

## Implementation notes
- Animate `transform` only (`translate3d`), `will-change: transform`; update in `requestAnimationFrame`, passive scroll listener.
- Star is decorative: no pointer events, hidden from accessibility tree.
- Respect `prefers-reduced-motion`: render the star static at its resting position.
- Smaller cards (L, M, S, XS, XXS) have their own star sizes in Figma (158 / 114 / 114 / 102 / 77) – apply the same rules, scaled to each card's resting position.
