# Research foundations and open experiments

These references identify techniques and candidates. No B³ models, dependencies, benchmarks, or listening tests have been run.

## Techniques to reuse

- Hunt and Black (1996), *Unit Selection in a Concatenative Speech Synthesis System Using a Large Speech Database*, combines a target cost with a concatenation cost and searches sequences with pruned Viterbi decoding. B³ adapts the idea to variable-length, multi-speaker excerpts. Use exact dynamic programming on small graphs as the reference for beam search. [Original paper](https://www.cstr.inf.ed.ac.uk/downloads/publications/1996/Hunt_1996_a.pdf)
- Positional inverted indexes support phrase queries by comparing offsets. Attaching word times to postings turns a phrase match into a playable interval. Forced alignment supplies the time estimates by matching recognized text to recorded speech. [Stanford IR text](https://nlp.stanford.edu/IR-book/html/htmledition/positional-postings-and-phrase-queries-1.html) · [WhisperX](https://github.com/m-bain/whisperX)
- Prosodic hierarchy describes grouping and prominence. ToBI (Tones and Break Indices) provides annotation conventions for accents and boundaries. Use annotated examples to evaluate rhythm and joins. Discourse analysis gives a wider context for interpretation, such as whether a reply contradicts an earlier statement. [Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/) · [Example prosody annotations](https://groups.inf.ed.ac.uk/switchboard/annotations.html)
- eGeMAPS, the extended Geneva Minimalistic Acoustic Parameter Set, offers an engineered acoustic baseline. Speaker normalization can compare pitch excursions relative to a speaker's usual range. Evaluate the baseline separately from learned expressive embeddings. Valence, arousal, and dominance describe estimated pleasantness, activation, and control. These labeled outputs and a model's hidden representation serve different comparisons. [Feature-set paper](https://doi.org/10.1109/TAFFC.2015.2457417) · [openSMILE](https://github.com/audeering/opensmile) · [Dimensional speech emotion model card](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim)
- Contextual semantic embeddings score candidate senses in surrounding text. Streaming ASR supplies successive hypotheses while speech continues. Evaluate timestamp support and revision behavior for the specific recognizer and model. [Sentence Transformers](https://www.sbert.net/) · [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)

## Candidate implementation stack

Evaluate Python, SQLite, and NumPy for the first local pipeline. Try FFmpeg for decoding and interval access, WhisperX for offline alignment, and sherpa-onnx for streaming recognition. Compare PortAudio or its Python sounddevice binding for capture and playback. Try openSMILE, Sentence Transformers, and a pretrained wav2vec2 emotion model in the expressive phase. Consider FAISS only if numerical reranking becomes a measured bottleneck. Tauri is a later desktop option. [FFmpeg](https://ffmpeg.org/) · [FAISS](https://github.com/facebookresearch/faiss)

Before selection, record the exact package, model revision, supported languages, OS, runtime, hardware needs, offline availability, and applicable code, model, and redistribution terms. Check a clean local install and offline replay. For example, the candidate emotion checkpoint lists CC BY-NC-SA 4.0. Review its suitability for the intended distribution separately from the software license. [Model card](https://huggingface.co/audeering/wav2vec2-large-robust-12-ft-emotion-msp-dim)

## Experiments that decide the design

| Open question | Comparison and decision evidence |
| --- | --- |
| Can aligned dialogue be cut cleanly? | Hand-label starts and ends in clean, noisy, musical, overlapping, and multi-speaker material. Report median and tail absolute boundary errors, missing alignments, clipped consonants, and bleed by condition. |
| Is isolation worthwhile? | Render identical source intervals from original and isolated tracks. Blind-rate intelligibility and artifacts and record preprocessing time. |
| Which features transfer across speakers? | Record identical sentences with angry, defeated, enthusiastic, sad, and sarcastic deliveries. Hold speakers out of calibration. Compare listener rankings with normalized acoustic features, dimensional estimates, and pretrained embeddings. Report listener disagreement. |
| What feature resolution is worth storing? | Compare frame, phoneme, word, phrase, and utterance representations on ranking quality, latency, and bytes per hour. Compare pooled features with direct phrase inference and cached direct inference on the same intervals. |
| When does indexing or search become expensive? | Grow corpus size and include frequent words. Time SQLite posting lookup, adjacency checks, reranking, and decoding separately. Compare top-k and beam pruning with exhaustive paths on small cases for cost regret and missed coverage. |
| How should costs and joins be tuned? | Vary one normalized cost weight at a time. Blind-rate fidelity, expressiveness, intelligibility, and audible joins. Repeat with trimming, short fades, loudness matching, and bounded duration adjustment individually toggled. |
| When is a substitution safe? | Have reviewers judge grammatical fit and preserved meaning on ambiguous words, idioms, negation, entities, quantities, and modality. Track harmful replacements and abstentions separately. |
| Can streaming keep up? | Replay microphone input with revisions and long runs of slow source clips. Log committed errors and capture-to-speaker median, p95 and p99 latency, inference, retrieval and optimizer times, queue growth, underruns, and discontinuities on named consumer hardware. |
| Can users move libraries? | Import an authorized local manifest, move its root, verify identities, and rebuild the index. Keep media acquisition independent of retrieval. Review terms before any distribution decision. |
| Which desktop platform first? | Once playback is stable, compare virtual input integration and packaging on target macOS, Windows, and Linux machines. Test device discovery, permissions, and reception in a second application. |

No acceptance thresholds or performance claims have been established. Use the offline prototype to collect baselines before choosing models, budgets, or a supported OS.
