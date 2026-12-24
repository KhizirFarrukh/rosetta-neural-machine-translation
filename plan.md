# Plan: Rosetta (Neural Machine Translation)

## Objective

**Given:** A sentence in one language.

**Produce:** its translation.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a translation web demo.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: One language pair from OPUS, Tatoeba or WMT14. Web-crawled pairs include misalignments and duplicates.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Choose and clean

Pick a pair, filter by length ratio and language ID, deduplicate.

### Phase 2: Subwords

Train a BPE or unigram tokenizer.

### Phase 3: Transformer from scratch

Attention, masking and training loop written by hand.

### Phase 4: Fine-tune MarianMT

On the same data.

### Phase 5: Compare decoding

Greedy, beam search and sampling.

### Phase 6: Package and write up

- Build the deliverable: a translation web demo.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

Word-for-word dictionary, own transformer, MarianMT, fine-tuned MarianMT.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

BLEU, chrF and COMET on a held-out set, plus manual review.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Masking bugs | Unit-test causality |
| Limited compute | Restrict sentence length and domain |

## Tools

Python, PyTorch, sentencepiece, transformers, COMET

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Choose and clean
- [ ] Phase 2: Subwords
- [ ] Phase 3: Transformer from scratch
- [ ] Phase 4: Fine-tune MarianMT
- [ ] Phase 5: Compare decoding
- [ ] Phase 6: Package and write up
