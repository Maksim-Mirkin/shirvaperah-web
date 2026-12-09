# Smooth infinite gallery

## Status

Planned — not implemented.

## Goal

Restore an infinite-feeling gallery without the visible jumps, blank cards, or touch conflicts caused by the previous native `scrollLeft` loop.

## Requirements

- **REQ-1:** A horizontal touch drag must move the gallery continuously with the finger.
- **REQ-2:** Releasing after a drag must settle smoothly on the nearest card; a fast swipe may advance more than one card based on its velocity.
- **REQ-3:** Crossing the first or last photograph must not produce a visible jump, blank card, or lost image.
- **REQ-4:** Arrow controls and keyboard navigation must use the same current position as touch navigation.
- **REQ-5:** The gallery must remain accessible, preserve RTL behavior, and keep lightbox activation reliable.
- **REQ-6:** The implementation must not mutate native `scrollLeft` during an active touch gesture.

## Out of scope

- Changing gallery content or image order.
- Changing lightbox zoom or lightbox navigation.
- Adding a server, image CDN, or external carousel dependency.

## Acceptance criteria

- **AC-1:** A fast touch swipe follows the finger and settles without a visible blank frame.
- **AC-2:** Repeated swipes in either direction continue seamlessly beyond both ends.
- **AC-3:** Arrow and keyboard navigation remain smooth and agree with the visible card.
- **AC-4:** The gallery remains usable with reduced motion enabled and with keyboard-only input.
