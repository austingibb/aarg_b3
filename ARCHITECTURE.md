# B³ architecture

This is a proposed design. The product requires local playback of recognizable source excerpts, lexical fidelity by default, and configurable library selection. Model choices, scores, and timing budgets need experiments.

```mermaid
flowchart LR
    M[Authorized media] --> C[Offline compiler]
    C --> I[(Positional index and features)]
    C --> A[(Seekable audio)]
    Mic[Microphone] --> L[Live analyzer]
    L --> S[Retrieval and sequence selection]
    T[Typed text prototype] --> S
    I --> S
    S --> R[Interval renderer]
    A --> R
    R --> Q[Playback queue]
    Q --> O[Speakers or future virtual microphone]
```

## Compile once, retrieve intervals on demand

Import a portable manifest of collection IDs, relative paths, source titles, and authorization notes. Resolve files locally and verify a content fingerprint on import or relocation. Decode a seekable audio track, optionally isolate dialogue, transcribe, force-align the transcript to the waveform, segment utterances, extract features, and publish the index. Keep original audio or independently decodable chunks with offsets into a common recording timeline. Decode from a seek point and trim to sample boundaries. A changed source requires realignment before its index can be used.

| Proposed record | Fields and meaning |
| --- | --- |
| Recording | ID, media collection ID, source title and type, audio location, fingerprint, duration, sample rate, transcription metadata including language and model versions |
| WordOccurrence | ID, recording ID, speaker ID if known, utterance ID, word position within recording, original and normalized text, start and end timestamps, alignment confidence, acoustic and contextual feature references |
| Feature block | Recording and interval, temporal resolution, extractor version, normalization parameters, values or local storage reference |
| Candidate | Input token range, source recording and interval or placeholder action, match type, collection tier, target score components, boundary features |

Use the same language-aware normalization for indexed and input text. Preserve original spellings and distinctions such as negation. Store half-open intervals in decoded sample frames, converting to seconds for display. Keep unaligned words in positional order and exclude spans with missing boundaries.

A positional inverted index maps each normalized word to postings of the form `(recording_id, word_position, start, end)`. In “Don't worry about me, I am fine,” suppose **I** occupies 1.30–1.45 s, **am** 1.45–1.60 s, and **fine** 1.60–2.10 s. “Fine” retrieves the last interval directly. For “I am fine,” intersect postings at offsets 0, 1, and 2 in the same recording. Read **[1.30, 2.10)** once, preserving the timing inside the phrase. Reject spans crossing a speaker or utterance boundary or exceeding the allowed silence between words. Flag ambiguous speaker boundaries for conservative segmentation.

A recording of n words has n(n+1)/2 contiguous spans. Storing one posting per word keeps the positional data linear. SQLite indexes on normalized word and on recording plus position are a starting point. Cache frequent phrase features by interval and extractor version within a size budget. Measure decode seeks, postings scanned, bytes per recorded hour, and peak memory before adding infrastructure.

## What was said and how it sounded

Keep time-aligned annotation layers. Phonemes and syllables can describe pronunciation and local stress. Words carry identity, contextual sense, and emphasis. Prosodic phrases describe rhythm and intonation. Syntactic phrases, clauses, and sentences describe grammar and meaning and may cross prosodic boundaries. Utterances supply evidence of intent and expression, while discourse tracks shifts across utterances. The first index needs only words, recording times, and utterance boundaries.

| Representation | Proposed comparison |
| --- | --- |
| Semantic context | Compare learned embeddings of the source and input textual contexts for compatible senses of exact words. |
| Expression | Compare utterance-level speech embeddings or labeled estimates of valence, arousal, and dominance. Treat defeat or sarcasm as uncertain listener judgments. Hidden embedding coordinates have no assigned emotional labels. |
| Prosody and rhythm | Compare aligned contours of fundamental frequency, pitch variability, relative intensity, speaking rate, pauses, stress, and duration. Normalize voiced pitch and intensity relative to speaker baselines where available. |
| Acoustics at joins | Compare short frame windows for energy, spectrum, background sound, and voice quality. Preserve intentional changes of voice. |

Use independent distances and weights. Handle unvoiced frames and unavailable features explicitly. Typed input has no measured vocal delivery, so omit those terms and rescale available weights consistently across candidates. Test phrase-level inference against temporal pooling before caching either. A mean of word embeddings may lose the turn in pitch or meaning that matters.

## Retrieval policy and sequence selection

Generate exact whole-phrase, contiguous subsequence, and individual-word edges up to the phrase limit. Empty preferences select the general library directly when enabled. Disabling general access leaves only eligible preferred collections. Under **weighted** selection, enabled collections compete using preference costs. Under **strict** selection, exhaust preferred coverage first. One proposed implementation compares complete paths by uncovered token count, then by tokens requiring lower-priority tiers, then by ordinary costs. This prevents a general-library phrase from displacing available preferred words solely to save a join.

Search all eligible exact matches before allowing any substitution for an uncovered token. Synonyms require explicit opt-in, compatible grammar and contextual sense. Protect negation, entities, quantities, modality, and idioms. If equivalence is uncertain or all collections are unavailable, use the configured beep, silence, or static for the gap.

For “I am fine but I need some time,” a single eight-word edge competes with paths such as [I am fine] [but I need] [some time]. Each edge advances from input boundary i to j, with j greater than i. A path covers all tokens exactly once. Among paths meeting the policy, minimize the sum of target costs and adjacent join costs.

```text
best(edge) = target(edge) + min over predecessors p ending at edge.start
                            of (best(p) + join(p, edge))
```

Use a zero-cost start sentinel offline or the last committed clip boundary live. Store the best predecessor per ending edge and backtrack from the cheapest terminal edge. Retaining only the cheapest prefix per token position can discard a slightly costlier prefix with a much better next join. This dynamic program is exact for the enumerated graph with pairwise joins. Top-k retrieval or beam search trades that guarantee for speed.

Scale component distances on calibration data before weighting them. Target costs cover semantic, emotional, prosodic and duration mismatch, media preferences, recording quality, alignment uncertainty, segmentation, substitutions and gaps. Charge per-token mismatch over the consumed span so changing segmentation alone cannot hide errors. Join costs cover abrupt changes in loudness or background, clipping, timing, incompatible contours and fragmentation. Speaker change itself incurs no automatic penalty. A longer excerpt saves joins but still needs to fit the target.

## Live analysis, commitment and rendering

Capture timestamped PCM in a bounded ring buffer. Feed the same samples to streaming recognition and parallel acoustic analysis. Associate partial tokens, available word times, confidence, expressive features, and rolling linguistic context with a hypothesis revision ID. Keep unstable tokens, stable tokens, the uncommitted plan, committed segments, and queued playback frames distinct.

On revision, invalidate affected uncommitted edges and replan the rolling window from the committed boundary. Commit a stable prefix when lookahead expires or an endpoint closes it. For unresolved words at the deadline, use the configured gap action. Record late corrections for evaluation and resume after the committed input time. Playback proceeds in order and committed audio is immutable.

Read selected intervals, resample to a common output format, pad or trim boundaries, normalize loudness if enabled, and optionally apply short crossfades, silence reduction, or radio effects. Limit fades around consonants. Generate missing sounds locally. Decode ahead on a worker and feed ready frames to the device callback.

Bound the queue in output frames. Compare planned output duration with elapsed input time. Under sustained growth, favor shorter eligible takes, trim surplus silence, then try bounded time adjustment. If these cannot sustain playback at the queue ceiling, signal overload and resynchronize at an utterance boundary with an explicit discontinuity. Test the fidelity cost of this last resort. Monitor underruns as well as buildup. Fast (0.5–1 s), balanced (1–2 s), and expressive (2–4 s) buffering are experimental targets. Device, recognition, search, and decode delays add to buffering.

## Replaceable component contracts

| Component | Inputs → outputs |
| --- | --- |
| Compiler | Manifest and extractor versions → versioned recording inventory, aligned postings, features, rejected-record report |
| Analyzer | Timestamped PCM → revision-tagged token spans, stability and available delivery features |
| Retriever | Token window, delivery features, policy, index version → eligible edges with provenance |
| Optimizer | Edges, previous boundary, weights and timing budget → ordered edges and cost breakdown |
| Renderer | Committed edges and output format → PCM blocks with durations for the playback queue |

## Illustrative configuration

All numerical defaults below are illustrative and unvalidated. Explicit lookahead overrides the mode preset. Exact matching takes precedence when synonyms are enabled. The weights illustrate soft ranking after eligibility checks.

```yaml
media:
  preferred_collections: []
  fallback_to_general_library: true
  preference_policy: weighted
matching:
  preserve_exact_words: true
  allow_contextual_synonyms: false
  maximum_phrase_words: 12
  missing_word_action: beep
weights:
  semantic_context: 0.20
  emotional_similarity: 0.25
  prosody: 0.15
  media_preference: 0.15
  transition_quality: 0.15
  duration_similarity: 0.10
streaming:
  lookahead_ms: 1500
  latency_mode: balanced
audio:
  normalize_volume: true
  smooth_transitions: true
  radio_effects: false
```

## Design limits

Local postings avoid per-word internet searches and unpredictable network delay. Semantic-only retrieval can change the message. Text-only live analysis loses delivery, and absolute pitch confounds expression with speaker physiology. Greedy per-word or longest-first selection ignores the total cost of a path. Cloud storage, a custom-trained model, and a vector service add complexity before there is a measured need. Coverage ultimately depends on the user's library. Overlap, noisy alignment, missing expressive takes, and recognition revisions can all be audible. The [research plan](RESEARCH.md) describes how to test these limits.
