# Rosetta: Neural Machine Translation

Build a transformer translator from scratch, then compare it to a fine-tuned MarianMT checkpoint. Covers subword tokenization, BLEU/COMET evaluation, and decoding-strategy tradeoffs.

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Building a translator from scratch is the clearest way to understand the transformer, and comparing with a mature model shows the gap.

| | |
|---|---|
| **Input** | A sentence in one language |
| **Output** | its translation |
| **Category** | NLP Generation |
| **Difficulty** | Advanced |

## Planned work

1. **Choose and clean**
2. **Subwords**
3. **Transformer from scratch**
4. **Fine-tune MarianMT**
5. **Compare decoding**

The end product: a translation web demo.

## Data

One language pair from OPUS, Tatoeba or WMT14. Web-crawled pairs include misalignments and duplicates.

- <https://opus.nlpl.eu/>
- <https://tatoeba.org/en/downloads>
- <https://www.statmt.org/wmt14/translation-task.html>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd rosetta-neural-machine-translation
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, PyTorch, sentencepiece, transformers, COMET

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
