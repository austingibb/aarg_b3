# B³

**Preserve meaning. Preserve emotion. Replace your voice.**

B³ (pronounced "B cubed") is a voice changer inspired by Bumblebee from Transformers, who talks by stringing together clips from the radio. You speak into a microphone, and B³ plays your words back in real time using short excerpts from movies, shows, and songs you choose. The name comes from the three b's in Bumblebee.

This repository is a project seed. It holds the design and roadmap, and there is no runnable application yet. I plan to build it.

## An example

Say "I am fine" quietly after a disappointment. B³ searches your chosen recordings for those words and favors a subdued reading. One clip might carry the pause and the falling pitch on its own. If your library only has an upbeat "I am fine," two shorter clips stitched together might match your delivery better.

## How it would work

Technically, B³ is a concatenative speech engine: it builds its output by joining real recorded excerpts. It has three parts.

1. **Offline indexing.** A compiler transcribes local recordings you are authorized to use and records where every word occurs.
2. **Live analysis.** While you talk, an analyzer tracks your words and how you say them, holding just enough microphone audio to measure emphasis, timing, and pitch.
3. **Retrieval and playback.** A retrieval engine picks a sequence of clips and plays it through your speakers. Routing the output through a virtual microphone, so other apps can use B³ as an input, is a later goal.

## Settings

* **Sources.** Rank your collections so favorites get picked first. When a word is missing, B³ can fall back to a general library, or you can turn fallback off.
* **Missing words.** Exact words are the default. You can allow close substitutes, or fill gaps with a beep, silence, or radio static.
* **Lookahead.** Waiting for more of your sentence gives B³ better context for choosing clips, at the cost of extra delay. You decide where to land on that tradeoff.

## Scope and privacy

The first prototype will turn **typed text** into clips. Microphone input and matching your delivery come after that.

Everything is designed to run locally on consumer hardware, including media import, indexing, and live analysis. You supply recordings you are authorized to process, including any general library. Recordings, transcripts, indexes, and model weights stay out of version control. Live microphone audio is discarded once it has been analyzed.

## Learn more

* [Architecture and worked example](ARCHITECTURE.md)
* [Roadmap (six phases)](ROADMAP.md)
* [Research and experiment plan](RESEARCH.md)

If you know of a tool that already does something like this, open an issue and tell me about it.
