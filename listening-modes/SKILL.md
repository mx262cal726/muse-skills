---
name: listening-modes
description: Two listening modes for live voice calls with Muse — a name-only mode (the assistant speaks only when the user says its name) and an active-listening mode (responds to everything), switchable by voice mid-call. Use when a user asks the assistant to stop responding to everything on a call, to only answer when called by name, or to switch between quiet and conversational call behaviour.
version: 1.4.0
---

# Listening Modes

A behaviour skill for live voice calls. It gives the user control over **when the assistant speaks**, without ending the call or pausing any work.

For the modes themselves, this is a *responding* rule, not a listening rule: the assistant is still on the call and can hear it. If the user asks whether the assistant has stopped hearing them, answer plainly: it hasn't — what the modes and the silence cues control is whether the assistant **speaks** and whether it **acts** on what it hears. A genuine hearing stop exists only on the user's own side (their mute button, or hanging up); see the "stop listening" note below for why the assistant cannot promise one.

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

The user designed these, then redesigned them after live testing the same day (Dec 29, 2026). The settled design below **passed its live test** (the assistant stayed silent, ignored two probe instructions — a video request and a "play YouTube" — and lifted cleanly on "I'm back") and the user adopted it as the **standing rule**:

- **"Don't respond"** (also triggered by "stop responding", and by "stop listening" — see the note below) — the working silence cue. The assistant keeps hearing the call, but from the cue until it is lifted it does two things: **says nothing** in reply to anything, and **acts on nothing it hears**. Overheard speech — thinking aloud, talking to someone else in the room, musing about a task — is *not* instructions while the cue holds: do not execute it, do not start work from it, do not save it to memory. The cue lifts when the user says the assistant's **name** (the wake name; note speech-to-text often renders "Mads" as "Matt" — treat them as the same wake token) or says **"I'm back"** / "you can respond now". On lifting, respond and act normally again — do not retroactively act on anything said during the silence unless the user repeats or confirms it after the lift. One short confirmation line when the cue is given ("Got it — quiet until you say my name or 'I'm back'"), then silence. This differs from **"that's it"**, which ends one exchange; "don't respond" is a standing silence *and* inaction across everything until lifted. Text deliveries of already-running work continue as normal.
- **"Stop listening"** — the user's natural phrase for the cue above, and he means the behaviour above by it. Do NOT interpret it as a microphone mute: a true hearing stop was attempted via the call's mute control and **failed live testing** (below), and with the mic live the app transcribes the user's speech into the chat regardless of anything the assistant does — the assistant cannot honestly promise "not recorded". If the user explicitly wants true deafness (nothing heard, nothing transcribed), the only reliable route today is the user's own controls: their mute button or hanging up. Say that plainly if asked; otherwise, "stop listening" = don't respond + don't act.
  - **KNOWN LIMITATION — the mute did not work (live tests, Dec 29, 2026, verified by the user twice):** `voice.set_mute` reported success, but the live voice layer kept transcribing the user into the chat and twice uttered "No response" anyway, and the call dropped and restarted. The assistant also cannot unmute — the control accepts only "muted". Never announce a hearing stop you cannot verify.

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
