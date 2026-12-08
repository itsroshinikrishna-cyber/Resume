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
Star stays 188px. Its target `translateY` runs from `-94px` (half above the card) to the resting position (`277px`) as `p` goes 0 → 1 (linear mapping from scroll progress).

### Easing: spring follow (not a fixed curve)
The star does not map scroll straight to position. It chases the target with a damped spring, so it trails the scroll, accelerates on flicks, and settles softly:
`vel += (K*(target-pos) - C*vel)*dt; pos += vel*dt` with `K = 70`, `C = 2*sqrt(K)*0.82` (slightly under-damped, a tiny settle). Clamp `pos` to 0…1. Stop the frame loop once it settles. Native equivalents: iOS `CASpringAnimation` / SwiftUI `.interpolatingSpring`, Android `SpringAnimation`.

## Implementation notes
- Animate `transform` only (`translate3d`), `will-change: transform`; update in `requestAnimationFrame`, passive scroll listener.
- Star is decorative: no pointer events, hidden from accessibility tree.
- Respect `prefers-reduced-motion`: render the star static at its resting position.
- Smaller cards (L, M, S, XS, XXS) have their own star sizes in Figma (158 / 114 / 114 / 102 / 77) – apply the same rules, scaled to each card's resting position.
