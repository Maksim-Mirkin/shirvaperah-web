# Smooth infinite gallery design

## Status

Draft for future implementation.

## Interaction model

- Use a controlled gallery track rather than a native overflow loop that rewrites `scrollLeft` during momentum scrolling.
- During a horizontal touch gesture, follow the finger directly with a temporary track offset and no transition.
- On release, calculate the destination from drag distance and velocity, then animate the track to the selected card.
- Represent the infinite position separately from the rendered cards. Recenter the rendered window only after a completed animation, when the visual state is identical.
- Keep arrow and keyboard navigation on the same logical index and use the same settling animation.
- Preserve vertical page scrolling, RTL direction, lightbox activation, and reduced-motion behavior.

## Loading

- Keep the current gallery image preloading strategy as a fallback.
- Ensure the current, previous, and next rendered cards are ready before a settling animation starts.

## Architecture impact

No project-wide architecture change. The feature remains local gallery interaction state and presentation logic.
