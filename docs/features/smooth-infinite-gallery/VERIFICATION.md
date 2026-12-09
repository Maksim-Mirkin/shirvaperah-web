# Smooth infinite gallery verification

## Owner review

- [ ] On a real touch device, drag slowly and confirm the track follows the finger without a jump.
- [ ] Perform repeated fast swipes through both ends and confirm there are no blank cards or visible resets.
- [ ] Use the arrows and keyboard to move through the same sequence and confirm the visible card stays synchronized.
- [ ] Verify RTL direction, lightbox opening, reduced motion, and vertical page scrolling.

## Automated checks

- [ ] `npm run typecheck`
- [ ] `npm run build`
- [ ] `npm audit --audit-level=high`
