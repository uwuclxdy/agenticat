# Terminal Accessibility

There is no WCAG equivalent for terminals. GitHub's engineering team looked for one and said so:

> While standards like the Web Content Accessibility Guidelines (WCAG) provide a clear path for making web and graphical applications accessible, there is no equivalent, comprehensive standard for the terminal and CLIs. The W3C offers some high-level guidance for non-web software, but it stops short of prescribing concrete techniques.

So nothing here is a conformance floor. It is documented practice from people who shipped fixes, plus one detailed practitioner account. Weigh it as evidence, not as a rule you can cite.

## Cursor Discipline

A screen reader follows the cursor, so a cursor that jumps around the screen to repaint distant regions produces noise instead of information.

**Do:**
- Let the cursor be hidden, or pin it to the one list or field the end user is working in.
- Keep it there. A cursor that leaves to repaint a timer and comes back has already cost the read.

## Animated Indicators Are the Common Failure

A cursor-redraw spinner announces every tick to a speech-synthesis screen reader.

**Do:**
- Use a static text line naming the action, updated rarely, instead of a per-tick redraw.
- If you want the animation for sighted end users, gate it behind the accessible-mode opt-out.

**Don't:**
- Ship a cursor-redraw spinner or a live elapsed-time counter as the only progress affordance.

## What You Cannot Fix From Inside the App

An end user inside `tmux` splits may get jumbled output no matter what your app does (a practitioner report: terminator's per-pane GUI widgets avoid it; QT terminals are reported as not accessible at all). Worth knowing before attributing a report to your own code.
