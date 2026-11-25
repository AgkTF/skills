# Plan: Add timers to recipe steps

- Branch: feat/step-timers
- Status: draft

## Approach

When a recipe step mentions a duration, such as "simmer for 20 minutes", the step shows a timer
button. Several timers can run at the same time, and each one shows the name of its step. Timers run
in the page and stop when the tab closes.

## Changes

- `steps/parse.ts`: find durations in the text of a step
- `timers/store.ts`: keep the running timers and their remaining time
- `timers/TimerBar.tsx`: show the running timers at the bottom of the recipe
- `recipe/Step.tsx`: show the timer button next to a duration

## Decisions

- **Parse durations from the text**: existing recipes work without any edits. The alternative is a
  duration field on each step, which needs a migration.
- **Play one short sound when a timer ends**: the cook is often away from the screen. The
  alternative is a visual alert only.

```ts
type Timer = {
  stepId: string;
  label: string;
  endsAt: number;
};
```

## Risk tier

B: the timers change how each recipe step is displayed, but no stored data changes.

## Verification

| Acceptance criterion | Check |
| --- | --- |
| "Simmer for 20 minutes" shows a timer button | Unit test of the parser |
| Two timers can run at the same time | Browser test with two steps |
| The sound plays when a timer ends | Manual check on a phone |

## Out of scope

- Notifications when the app is closed
- Timers shared between devices
