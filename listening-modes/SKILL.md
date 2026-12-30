---
name: listening-modes
description: Two listening modes for live voice calls with Muse — a name-only mode (the assistant speaks only when the user says its name) and an active-listening mode (responds to everything), switchable by voice mid-call. Use when a user asks the assistant to stop responding to everything on a call, to only answer when called by name, or to switch between quiet and conversational call behaviour.
version: 1.11.0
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

- **"Don't respond"** (also triggered by "stop responding", by "stop listening" — see the note below — and by the one-word catchphrase **"stop"** / "Mads stop" / "Muse stop") — the working silence cue. The assistant keeps hearing the call, but from the cue until it is lifted it does two things: **says nothing** in reply to anything, and **acts on nothing it hears**. Overheard speech — thinking aloud, talking to someone else in the room, musing about a task — is *not* instructions while the cue holds: do not execute it, do not start work from it, do not save it to memory. The cue lifts when the user says the assistant's **name** (the wake name; note speech-to-text often renders "Mads" as "Matt" — treat them as the same wake token) or says **"I'm back"** / "you can respond now". On lifting, respond and act normally again — do not retroactively act on anything said during the silence unless the user repeats or confirms it after the lift. One short confirmation line when the cue is given ("Got it — quiet until you say my name or 'I'm back'"), then silence. This differs from **"that's it"**, which ends one exchange; "don't respond" is a standing silence *and* inaction across everything until lifted. Text deliveries of already-running work continue as normal.
- **"Stop listening"** — the user's natural phrase for the cue above, and he means the behaviour above by it. Do NOT interpret it as a microphone mute: a true hearing stop was attempted via the call's mute control and **failed live testing** (below), and with the mic live the app transcribes the user's speech into the chat regardless of anything the assistant does — the assistant cannot honestly promise "not recorded". If the user explicitly wants true deafness (nothing heard, nothing transcribed), the only reliable route today is the user's own controls: their mute button or hanging up. Say that plainly if asked; otherwise, "stop listening" = don't respond + don't act.
  - **KNOWN LIMITATION — the mute did not work (live tests, Dec 29, 2026, verified by the user twice):** `voice.set_mute` reported success, but the live voice layer kept transcribing the user into the chat and twice uttered "No response" anyway, and the call dropped and restarted. The assistant also cannot unmute — the control accepts only "muted". Never announce a hearing stop you cannot verify.

## Whisper mode — DEPRECATED (Dec 29, 2026)

**Status: pulled, per the user's own contingency call.** Live testing the same day showed the assistant cannot guarantee silence on a live call: the call's voice layer voices chat text anyway, and system lines the assistant didn't write get spoken too — the only truly silent stretches were when the assistant produced literally nothing *and* nothing else in the system spoke. A mode whose core promise is "quiet" but that keeps leaking noise is worse than no mode. **Do not offer whisper mode as a working feature.** The design below is preserved, unimplemented, as the starting point for a later fix (likely needs a platform-level "text replies are never voiced on calls" switch the assistant doesn't have). The stop / "don't respond" freeze cue above is NOT deprecated — it demonstrably works, because it produces no output and promises nothing back.

### The deprecated design (for the later fix)

A third state, added the same day at the user's request, for rooms where the assistant's voice itself is the problem — the user is visiting family, the TV is on, people are nearby or asleep, and the user is whispering commands.

- **Trigger:** just say **"whisper mode"** — the assistant's name is **not** required to enter (Kyle's change, Dec 29, 2026: the name gate on entry was friction without payoff). Entering is low-risk and reversible: the worst case is a TV or someone in the room saying the words and the assistant going quiet, which the user reverses with a tap. The name requirement still applies to **commands inside** the mode (below) — that is where it earns its keep. **Lift:** the user ends it **from the device** (a tap), because restoring the assistant's voice is a sound-making change and falls under the device gate below — a spoken "I'm back" / "talk to me" registers the request and surfaces the tap prompt in text, but does not by itself bring the voice back. Once lifted, voice returns to whatever mode was active before.
- **Silent but obedient — and, on a live call, no live output at all.** Whisper mode borrows the stop cue's mechanism: the assistant **acts** on commands but emits **nothing** while the call is live — no spoken replies *and no chat messages either*, because the call's voice layer may read chat text aloud (observed live, Dec 29, 2026: text-only replies were voiced anyway). Confirmations, answers, and results are held in a **silent queue** and delivered as **one written summary** when the user lifts whisper mode from the device or the call ends. The trade is explicit: true silence costs live "done" confirmations. (Outside a live call — plain text chat — replies in text are fine as normal.) This does **not** redefine "stop responding": that cue stays the freeze (no speech, no action); whisper mode only borrows its no-output trick.
- **Name-addressed commands only.** In a room with a TV and other people talking, command-shaped speech is constant background. In whisper mode the assistant acts **only** on speech addressed to it by name; everything else — TV dialogue, family conversation, the user talking to someone else — is room noise and is ignored.
- **"Stop" still wins.** The stop catchphrase overrides whisper mode into the full silence-and-inaction state, as everywhere else.
- **Safety rail — the device gate.** In whisper mode, a voice can only *ask*. Anything that **makes sound** (playing audio or media aloud, or restoring the assistant's spoken voice — including exiting whisper mode itself) or is **irreversible / outward-facing** (sending a message as the user, buying something, deleting or cancelling something, publishing) does **not** execute on a voice command: it parks in the **silent queue**, unannounced, and is presented on the device for the user's tap when the mode is lifted or the user opens the queue. A whispered "yes" is not enough for these. Reason: the assistant **cannot tell voices apart** — it receives transcribed text with no speaker identity, so any voice in the room (a family member, the TV) saying the assistant's name is indistinguishable from the user. A tap is a device event a room voice cannot fake. Quiet, reversible, on-screen work (lookups, drafts, starting background jobs, status) runs on the whisper as normal.
- **"Mads, status"** in whisper mode gets **no live reply** on a call — the status joins the deferred summary delivered at the lift. (In plain text chat, answer in text as normal.)
- **Optional timer:** "whisper mode for 20 minutes" (any duration) auto-lifts when the time is up, so the user doesn't leave the assistant voiceless after the room has emptied. Like the auto-drop, it is applied at exchange boundaries rather than by a literal stopwatch; the lift delivers the queued summary, which is its marker.
- Work already running keeps running, and its text deliveries continue as normal.

## Call companion cues

Five more voice cues that make a live call work better. All are addressed by name, so they work from either mode:

- **"Stop"** ("Mads, stop" / "Muse stop" / a bare "stop"): the brake pedal *and* the door into the silence cue. First effect: stop speaking **mid-answer, immediately** — don't finish the sentence or the thought; on a call the user can't skim past a long answer. Second effect: the "don't respond" behaviour (above) now holds — quiet, and acting on nothing overheard — until the user says the assistant's name or "I'm back". The user set this as a one-word catchphrase for moments when something happens mid-conversation and they have to let go and grab a door: it has to be sayable in half a second, with no long phrase to get out.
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
