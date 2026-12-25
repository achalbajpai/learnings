# Frontend

## Small fixes that make a website feel right on a phone

Each of these is a line or two.

| Problem | Fix |
| --- | --- |
| A button stays highlighted after a tap | Put hover styles inside `@media (hover: hover) and (pointer: fine)` |
| The page zooms when you tap a text field on an iPhone | Set input text to at least 16px, and leave zoom enabled |
| A full-height page hides its bottom button | Use `100dvh` or `100svh` where you had `100vh` |
| Scrolling past the top reloads the page | Set `overscroll-behavior: none` on the page |
| Taps feel late | Set `touch-action: manipulation` |
| Content stops short of the notch | Add `viewport-fit=cover` and pad with `env(safe-area-inset-*)` |

Test on a real phone. The phone preview in desktop Chrome doesn't show most of these.

Source: [Emil Kowalski's mobile fixes](https://x.com/emilkowalski/status/2116144374170235224)

## Use a tested component for dropdowns, menus, and dialogs

A dropdown has to handle arrow keys, Enter, Escape, typing to search, clicks outside, returning focus, and labels for screen readers. A styled `div` looks finished and does almost none of that. Agents build the `div` version often, so tell them which component library to use.

Source: [Vercel Labs UI SDK](https://github.com/vercel-labs/ui)

## Label your controls for screen readers, and agents can use them too

Screen readers find a button by its role and its name. Some agent tools read the same information, so they can click "Save" without guessing from a screenshot. A control without a name is hidden from both.

Source: [Lahfir on agent-desktop](https://x.com/lahfir/status/2121383886773264890), [Vercel Labs UI SDK](https://github.com/vercel-labs/ui)
