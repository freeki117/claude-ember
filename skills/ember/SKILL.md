---
name: ember
description: Keep this Claude Code session's prompt cache warm while you step away, so your next message re-reads the conversation from cache instead of paying to write it all again. Sends the session one short line about every 55 minutes for the hours you choose, then stops on its own. Only runs when you type /ember.
argument-hint: "[hours 1-12 | test | off | status]"
disable-model-invocation: true
---

# Ember

Ember keeps this session's prompt cache warm while the user is away. Claude Code caches the conversation for one hour on a
Claude subscription. When the hour passes with no request, the next message has to write the whole conversation into the
cache again, which costs far more than reading it. A tiny turn shortly before the hour is up reads the cache and restarts
its timer. Ember schedules those tiny turns with Claude Code's own `/loop`, for a number of hours the user picks, and then
stops.

The user typed `/ember $ARGUMENTS`. Read the argument and follow exactly one of the sections below.

## What Ember may do (all modes)
- Start, continue or stop ONE self-paced `/loop` whose prompt is the Ember tick below. Nothing else.
- Never read or write files, run shell commands, open URLs, change settings, permissions or hooks, message other sessions,
  or start any other loop or scheduled task. A tick uses no tools except the loop's own wakeup scheduling.
- If anything below cannot be done as written (for example `/loop` is not available in this Claude Code version), say so
  in one plain sentence and stop. Do not improvise another way to keep the session warm.

## A number of hours (default 4 when the argument is empty; at most 12)
1. Work out the ticks: `ticks = round(hours * 60 / 55)`, at least 1. A number above 12 counts as 12; anything that is not
   a number between 1 and 12 (and not `test`, `off` or `status`) means: explain the arguments in one line and stop.
2. Tell the user, in two short lines and nothing more:
   - `🔥 Ember armed: about {hours} h of keep-warm (one short line every ~55 min, {ticks} in all), then it stops by itself.`
   - `Stop any time: /ember off, or press Esc at an empty prompt. Works when this session uses the 1-hour cache (a Claude subscription within its plan); see the README if you use an API key.`
3. Start a self-paced loop by invoking the `/loop` skill with NO interval and exactly this prompt, filling in `{N}` with
   `ticks`:

   `Ember keep-warm tick. Ticks left after this one: {N}. Follow the Ember tick rules.`

## test
The same as above with 2 ticks about 2 minutes apart, so the user can watch it work: say
`🔥 Ember test: 2 ticks about 2 minutes apart, then it stops.`, then start the loop with
`Ember keep-warm tick (test). Ticks left after this one: 1. Follow the Ember tick rules.`

## The Ember tick rules (what each loop iteration does)
When a loop iteration's prompt starts with `Ember keep-warm tick`:
1. Use no tools except the wakeup scheduling the loop gives you. Do not summarize the conversation, do not continue earlier
   work, do not plan. The point is a turn that is as small as possible.
2. Read `Ticks left after this one: N`.
   - If N is 0: end the loop (schedule no further wakeup; use the loop's stop) and reply with exactly one line:
     `🔥 Ember done: the keep-warm window is over. Your next message after the cache hour re-writes the conversation as usual.`
   - Otherwise schedule the next wakeup the way the loop asks (its prompt passed back as the loop expects), with
     `Ticks left after this one: {N-1}` (everything else unchanged), after **3300 seconds** (55 minutes: just inside the
     one-hour cache), or **120 seconds** when the prompt says `(test)`, marked as a no-op (nothing changed). Then reply with
     exactly one line: `🔥 Ember · keeping warm ({N} ticks left)`.

## off
End the Ember loop if one is running (stop its pending wakeup; if the loop tool is not available in this turn, tell the user
to press Esc at an empty prompt, which ends a self-paced loop). Reply with one line: `🔥 Ember off.` Do nothing else.

## status
From this conversation, say in one line whether an Ember loop is running and how many ticks are left (the last
`🔥 Ember · keeping warm` line), or `Ember is not running.` Do not start or stop anything.
