# Neural Machine Translation

**Project name:** Rosetta
**Category:** NLP Generation
**Difficulty:** Advanced

## Overview

Build a transformer translator from scratch, then compare it to a fine-tuned MarianMT checkpoint. Covers subword tokenization, BLEU/COMET evaluation, and decoding-strategy tradeoffs.

## Motivation

Building a translator from scratch is the clearest way to understand the transformer, and comparing with a mature model shows the gap.

## Problem definition

- **Input:** A sentence in one language
- **Output:** its translation

## Data

One language pair from OPUS, Tatoeba or WMT14. Web-crawled pairs include misalignments and duplicates.

- <https://opus.nlpl.eu/>
- <https://tatoeba.org/en/downloads>
- <https://www.statmt.org/wmt14/translation-task.html>

## Approach

- **Choose and clean:** Pick a pair, filter by length ratio and language ID, deduplicate.
- **Subwords:** Train a BPE or unigram tokenizer.
- **Transformer from scratch:** Attention, masking and training loop written by hand.
- **Fine-tune MarianMT:** On the same data.
- **Compare decoding:** Greedy, beam search and sampling.

**Models compared:** Word-for-word dictionary, own transformer, MarianMT, fine-tuned MarianMT.

## How success is measured

BLEU, chrF and COMET on a held-out set, plus manual review.

## Challenges

- Masking bugs.
- Limited compute.

## Deliverable

A translation web demo.

## Technology

Python, PyTorch, sentencepiece, transformers, COMET

## Possible extensions

- Back-translation to add training data.
