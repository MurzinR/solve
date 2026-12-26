# Blast radius

Adapted from Lancetnik's blast-radius, itself adapted from Lauren Tan's pstack.

Find what the change breaks somewhere else, beyond the diff. Listing the callers is not the job: anyone can grep those in a second. The job is the breakage that grep won't show.

## Don't trust your own writeup

A blast-radius writeup that sounds right is worthless, because it reads as convincing whether or not it is true. Find the one or two facts the change's safety depends on, and prove them by running code.

### How sure are you

Take each of those facts as far down this list as is cheap, and say where it stopped:

1. You said so. Worthless on its own.
2. You pointed at the line: a real `file:line`, or the library's own source.
3. You showed the bad case can't happen, by walking the failure step by step and showing it doesn't get there.
4. You ran it: a script or test that calls the real code and fails loudly if you're wrong.
5. You reproduced it in the running app.

Step 4 is usually one small script that imports the same library the app ships and calls the exact function you're worried about. Run it from outside the repository, or in a disposable copy, and never leave files behind. If you change code to prove a point, do it in a disposable copy and check that the copy's sources are the ones imported (an editable install points back at the original).

## Steps

1. **Read the change**: the diff against `BASE`, the symbols it adds, changes and deletes, and what it now does differently, including the part the diff doesn't spell out.
2. **Find the one fact it's safe because of.** Most changes that look risky are safe because of a single fact, like "this call only drops cache entries that are already dead". If that fact holds, most of the risky cases clear at once. Spend your time here, not on a long list of maybes.
3. **Look where grep stops.**
   - Read the source of the library you call, and check its pinned version and any local patch.
   - Work out when things run: ordering, teardown, async scheduling.
   - Follow what a symbol search misses: the JSON an API returns, a DB column, a wire format, another language reading the same bytes, a feature flag, an environment variable, a CLI flag that scripts depend on, code three hops downstream.
4. **Be honest about each risk.** Give it a real chance of happening and a real cost if it does. Keep the risks you confirmed, and list the ones you checked and cleared separately. Cite a real `file:line`. A search that finds nothing is still an answer. Never make up a caller or an API.
5. **Prove the one fact.** Write a script or test that runs the real code, run it, and paste what happened.

## What to hand back

- **The one fact it's safe because of**: state it, say which step you got it to, and show the proof. If you couldn't prove it, write *unproven*.
- **Risks**: for each, how it breaks, the `file:line`, how likely and how bad it is, and how to check it. Paste the proof for the ones that matter.
- **Cleared**: what you checked, and why it's fine.
- **Cheapest catch**: the smallest test or reproduction that would catch the real bug, including any script you wrote.
