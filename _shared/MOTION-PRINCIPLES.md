# Motion principles

Apply these when building or revising any UI interaction or animation.

## Feedback and moments
- Confirm success with a pause. Don't just show "Saved". Hold a beat so it lands.
- Expand the same element. On success, grow the element the user just touched. Never swap it for a new one, so the eye never loses it.
- Exaggerate feedback to emphasize the moment.
- Secondary action: add a small flourish that backs up the main action.
- Peak-end rule: people remember the best part and the ending, so invest in those moments.

## Transitions
- Crossfade icons with a blur. Overlap the outgoing and incoming icons and animate opacity and blur together. A hard swap looks like a glitch. A blur reads as a morph.
- Reveal with masks. Use clip-path or mask wipes for entrances. Fades are fine, but a wipe feels like a real entrance.
- Origin awareness: things grow out of where the mouse clicked or the finger tapped, not from an arbitrary center point.
- Staggering: bring elements in one after another, not all in unison.

## Physics and character
- Rubber banding: pull past the end and it stretches, then springs back on release. A hard stop feels broken. Resistance feels real.
- Squash and stretch: things squish on impact and stretch in motion.
- Anticipation: add a small wind-up or charge-up that signals an animation is coming.
- Follow-through: details keep moving a beat after the main element stops.
- Slow in, slow out: use ease-in/ease-out (or springs), not linear, so motion feels less robotic.
- Arcs: move along curved paths, not straight lines.
- Solid drawing: give flat things depth and volume through shading or interaction.

## Focus and restraint
- Stage the focus. If everything is loud, nothing is. Dim the rest.
- Von Restorff effect: the one element that looks different is the most salient. Use that deliberately.
- Frequency of use: the more often something is used, the less it should animate.
- Interruptible motion: let people change their mind mid-animation, for example by cancelling a button press. Never lock the UI until an animation finishes.

## UX laws
- Fitts's law: bigger, closer targets are easier to click or tap. Avoid tiny, distant controls.
- Hick's law: more choices mean slower decisions. Cut menus and options.
- Doherty threshold: respond within 400ms or it feels broken. Show immediate feedback (optimistic UI, skeleton, progress).

## Timing
- Keep UI animations under 300ms.
- Keep high-frequency actions much shorter (about 150ms or less), or skip the animation.
- Reserve longer, more expressive motion for rare moments such as success confirmations and onboarding.

## Implementation hints (starting points, tune to taste)
- Animate transform and opacity where possible. Use CSS filter: blur() for icon morphs and clip-path for mask reveals.
- Use spring physics for rubber banding, expand effects and follow-through.
- Set transform-origin from the pointer or tap coordinates for origin-aware growth.
- Use animation APIs that can be cancelled or reversed mid-flight, such as springs or the Web Animations API.
- Respect prefers-reduced-motion by falling back to a simple fade or no animation.
