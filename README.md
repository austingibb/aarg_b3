# B³ (B-Cubed)

**Preserve meaning. Preserve emotion. Replace the medium.**

B³ is a project seed for a local-first, real-time, context-aware concatenative speech reconstruction engine. The idea is to speak into a microphone and hear your words played back through authentic excerpts from media you choose. This repository contains the design. There is no runnable application yet.

Imagine saying “I am fine” quietly after a disappointment. B³ should look for those words in your preferred recordings, favoring a subdued reading. A single excerpt could preserve the pause and falling pitch. If the library only contains an exuberant reading, two shorter excerpts might convey your delivery better.

## How it would work

1. An offline compiler transcribes authorized local recordings and indexes where each word occurs.
2. A live analyzer follows both the words and their delivery, keeping enough microphone audio to measure emphasis, timing, and pitch.
3. A retrieval engine chooses a sequence of excerpts and plays it through speakers. A virtual microphone is a later goal.

Users can prioritize collections, use a general library directly, or disable fallback. Exact words are the default. Optional contextual substitutions and a choice of beep, silence, or radio static handle gaps. Lookahead and matching preferences trade responsiveness against the context available for selection.

## Scope and privacy

The first prototype will turn **typed text into recorded excerpts**. Microphone input and expressive matching come later. Media import, indexing, and live analysis are designed to run on consumer hardware. Users supply recordings they are authorized to process, including any general library. Keep recordings, transcripts, indexes, and model weights outside version control. The proposed live buffer expires after analysis.

Start with the [architecture and worked example](ARCHITECTURE.md), the [six-phase roadmap](ROADMAP.md), or the [research and experiment plan](RESEARCH.md).

Initial inspection found an empty directory, including hidden entries other than the directory itself and its parent. There were no existing files, symbols, license, Git history, validation commands, or conventions to cite.
