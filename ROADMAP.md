# Implementation roadmap

Each phase produces something a developer can exercise locally. Start with a small authorized recording and a hand-checked transcript. The first product checkpoint is a playable text-to-media reconstruction in Phase 2.

| Phase | Deliverable | Acceptance exercise |
| --- | --- | --- |
| 1. Offline media compilation | Import local audio, transcribe, align words, save recording metadata and positional indexes, and extract exact words and contiguous phrases. | Reopen the index, retrieve a repeated word by occurrence and play a hand-labeled phrase. Check boundaries against the recording and reject a phrase spanning two utterances. |
| 2. Offline reconstruction | Turn text into candidate intervals, optimize complete paths, apply strict or weighted collection preferences, generate missing sounds, and render one audio track. | Compare the selected path against exhaustive enumeration on a tiny library with competing joins. Listen to the result. Exercise general-only mode, disabled fallback, and each gap action. |
| 3. Real-time reconstruction | Capture microphone audio, recognize incrementally, revise rolling plans, commit and play through speakers. | Replay timestamped input with known partial-transcript revisions, then repeat live. Verify committed audio stays fixed. Report median and tail end-to-end latency, queue depth over time, underruns, and overload behavior. |
| 4. Expressive matching | Extract acoustic and prosodic features, normalize across speakers, add contextual and emotional embeddings, and rank exact matches by delivery. | In blinded listening tests on held-out speakers, compare rankings for the same sentence delivered with different intentions. Compare against lexical-only selection. |
| 5. Advanced behavior | Evaluate contextual substitutions, additional media policies, phrase caches, candidate pruning, improved joins, and performance tuning. | Check protected meanings, compare pruned paths with the exact solver, and measure speed, memory, and listener preference with each change enabled separately. |
| 6. Desktop application | Manage libraries and configuration, package for the selected OS, and send output to a virtual microphone. | Import and relocate a manifest on a clean machine, change preferences, then listen from a separate application using the virtual input. |

Platform choice and distribution terms remain open. Select the first desktop target after the core pipeline sustains playback on representative hardware.
