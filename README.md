# english_dictation
Word-by-word dictation

## Guided learning flow and AI evaluation

Before the four learning steps, the app shows a vocabulary preview grouped in three CEFR columns: Beginner (A1-A2), Intermediate (B1-B2), and Advanced (C1-C2). Learners can return to edit the passage or continue to full-passage listening. The learning flow then provides local summary matching, vocabulary selection and example sentences (up to 8 words), and sentence-by-sentence dictation. Learners can skip each preparation step and skip individual dictation sentences. Dictation allows 10 listens per sentence; an additional manual listen resets the exercise to Step 1. Hints per sentence are capped at half the sentence's word count, rounded down.

Dictation keeps punctuation and symbols visible in their original positions while leaving letter/number groups blank (for example, `I'm` renders as a blank, apostrophe, and another blank). These fragments are checked together as one word; Tab moves between fragments before checking the word.

The summary step extracts up to three salient sentences as a reference and compares content-word overlap with the learner's summary using an F1 score. This is a local lexical estimate, not semantic or translation-aware AI evaluation; the UI explains that limitation. A 50% score unlocks the next step, and learners may also skip the comparison.

Vocabulary cards read words with browser speech synthesis first, then fall back to dictionary audio if available; playback errors are shown in the card. After a learner submits an example, the local checker shows grammar/context estimates, usage patterns based on the dictionary part of speech, and a dictionary example selected for relevance where available. Checks run entirely in the browser without an AI endpoint. The heuristic checks capitalization, terminal punctuation, sentence length, a basic subject/verb pattern, target-word occurrence (including common inflections), and overlap between content words in the example and the source sentence containing the target word. This is intentionally a lightweight fallback, not a full grammar parser or semantic model; learners can skip the vocabulary step if the estimate is not appropriate.
