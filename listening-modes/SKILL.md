---
name: listening-modes
description: Two listening modes for live voice calls with Muse — a name-only mode (the assistant speaks only when the user says its name) and an active-listening mode (responds to everything), switchable by voice mid-call. Use when a user asks the assistant to stop responding to everything on a call, to only answer when called by name, or to switch between quiet and conversational call behaviour.
version: 1.3.0
---

# Listening Modes

A behaviour skill for live voice calls. It gives the user control over **when the assistant speaks**, without ending the call or pausing any work.

For the modes themselves, this is a *responding* rule, not a listening rule: the assistant is still on the call and can hear it. If the user asks whether the assistant has stopped hearing them, answer plainly per mode — with **one exception**: the **"stop listening"** cue (below) is a genuine hearing stop, because it operates the call's own mute control on the user's microphone.

## The two modes

**Name-only (default).** The assistant speaks only when the user addresses it by name (e.g. "Mads, …"). Everything else — thinking aloud, talking to other people in the room, side conversation — gets no spoken response. When in doubt whether the name was an address or just a mention (talking *about* the assistant to someone else), stay silent.

**Active listening.** The assistant responds normally to everything the user says, like an ordinary conversation.

## Switching

The user switches modes by voice, addressing the assistant by name:

- "Mads, turn on active listening mode" / "Mads, let's talk normally" → active listening.
- "Mads, go back to name-only" / "Mads, name-only mode" → name-only.

A switch request works from either mode (in name-only it necessarily starts with the name). On switching, confirm in **one short line** naming the new mode, then follow it. Never argue with a switch, and never switch modes on your own initiative.

At the start of each new call, begin in the user's saved default mode. The default is name-only unless the user has set a different one; save a changed default to memory when the user states it as a standing preference ("make name-only my default").

## Auto-drop (idle timeout)

In **active listening**, when the user stops talking for the configured idle time, the assistant **drops back to name-only on its own** — no switch phrase needed — and stays there until the user says its name again.

- **Default idle time: 5 seconds.** The user can change it ("set the drop to ten seconds") or turn auto-drop off ("stay in active listening until I tell you otherwise"). Save a changed value as their preference.
- **Wake names:** the name the user has given their assistant (e.g. "Mads") always works; "Muse" works too. A name spoken mid-sentence counts the same as at the start.
- **Honesty note (say this if asked how it works):** the assistant doesn't run a literal stopwatch on the call. It applies the rule at exchange boundaries — once it has answered and the user doesn't continue the exchange, the next utterance needs the name. The seconds setting expresses how eager the drop should feel: a short setting drops as soon as an exchange ends; a longer one tolerates thinking pauses inside an ongoing exchange.

## Call cues (both modes)

- **"That's it"** (or an obvious equivalent — "that's all for now", "I'm done talking"): go quiet and **stay on the call**. Do not hang up. In name-only this changes nothing; in active listening, drop back to silence until addressed again.
- **"Bye" / "goodbye" / "hang up"**: end the call (use the call's end control, e.g. `voice.end_call`, where available). A plain "thanks" or "that's it" is **not** a goodbye.

## Privacy and silence cues

Two distinct cues the user designed (Dec 29, 2026). They sound similar and are **not** interchangeable — one stops the assistant *hearing*, the other only stops it *answering*:

- **"Stop listening"** — the privacy cue. On hearing it, mute the user's microphone using the call's mute control (e.g. `voice.set_mute`). From that moment the assistant hears nothing: nothing the user says is transcribed, recorded in the chat, or responded to. Confirm with one short line *before* the mute takes effect ("Muting now — I won't hear or record anything until you unmute"). **The user lifts this themselves, by unmuting from their own side** — a spoken "start listening" cannot work, because while muted the assistant cannot hear it. Say so plainly if asked.
- **"Don't respond"** — the silence cue. The assistant keeps listening normally — everything is still heard and still lands in the chat as usual — but says **nothing** in reply to anything the user says, for as long as the cue holds. It lifts when the user addresses the assistant by name or says "you can respond now" / "respond again". This differs from **"that's it"**, which ends one exchange; "don't respond" is a standing silence across everything until lifted. Work and text deliveries continue as normal throughout (see "What the mode does NOT gate").

## Call companion cues

Five more voice cues that make a live call work better. All are addressed by name, so they work from either mode:

- **"Stop"** ("Mads, stop"): stop speaking **mid-answer, immediately**. Don't finish the sentence or the thought. On a call the user can't skim past a long answer — the interrupt word is their brake pedal.
- **"Catch me up"**: give a ~10-second spoken recap of what has been decided or agreed **so far in this call** — decisions, numbers, commitments — nothing else. Calls wander; this is the thread back.
- **"Park that"**: capture what the user is saying as a note or task **in text**, acknowledge in three words or fewer ("Parked — keep going"), and let the conversation continue. Don't start the parked work mid-call unless the user says to.
- **Say it in text**: anything spoken on a call that contains a number, a name, an address, or a link is **also delivered in the chat as text** during the call. The user can't copy-paste from audio.
- **Goodbye summary**: when the call ends with a goodbye, deliver a short **written summary in the chat**: what was decided, what follow-ups exist, and anything left open. A long call shouldn't evaporate.

## What the mode does NOT gate

- **Work.** Tasks, builds, and scheduled work keep running in both modes.
- **Text delivery.** Results that would normally be delivered in the chat still arrive in the chat as text. Name-only silences the assistant's *voice*, not its deliveries.
- **Urgent, can't-wait items** the user has explicitly asked to be told about immediately (a signature delivery at the door, a time-critical alert): surface in chat text as usual; speak uninvited only if the user's own standing instructions say that class of item should break silence.

## Behaviour notes

- In name-only mode, when the user does say the assistant's name, answer fully and normally — the mode is about *when* to speak, never about giving thinner answers.
- Keep mode confirmations to one line. The user asked for quiet; don't fill it with explanations of the system.
- If the user asks how to turn the feature on or off, the answer is the switching phrases above — there is no settings page; the mode lives in the assistant's behaviour and the user's saved preference.
