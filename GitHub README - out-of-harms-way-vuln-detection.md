# Out of Harm's Way: Learning-Based Vulnerability Detection and Repair

Can a pretrained code model tell **which** security weakness a piece of code has, and suggest a fix? This project builds and evaluates a two-stage pipeline:

1. **Detect:** a GraphCodeBERT model flags 30 CWE vulnerability types (plus `safe`) in a code snippet, as a multi-label problem.
2. **Repair:** a CodeT5+ model generates a suggested fix for the detected weakness.

The most useful result so far is not a headline number but a lesson: **under heavy class imbalance, aggregate metrics can look strong while rare vulnerability types are barely learned.** That is the focus of the next stage.

| Resource | Link |
|---|---|
| Live demo | [Code Security Risk Analyzer](https://huggingface.co/spaces/ayshajavd/code-security-analyzer) |
| Detection model | [ayshajavd/graphcodebert-vuln-classifier](https://huggingface.co/ayshajavd/graphcodebert-vuln-classifier) |
| Repair model | [ayshajavd/codet5p-vuln-fixer](https://huggingface.co/ayshajavd/codet5p-vuln-fixer) |
| Dataset | [ayshajavd/code-security-vulnerability-dataset](https://huggingface.co/datasets/ayshajavd/code-security-vulnerability-dataset) |
| Training notebooks | [ayshajavd/vuln-classifier-training-notebooks](https://huggingface.co/ayshajavd/vuln-classifier-training-notebooks) |

## Pipeline

```
source code ──► GraphCodeBERT classifier ──► per-class thresholds + temperature ──► detected CWEs
                (31 labels, ASL loss)          (tuned on validation split)              │
                                                                                         ▼
                                       CodeT5+ fixer ◄── code + top CWE ──────────── risk report
                                       (220M)                                    (CWE → OWASP 2021)
```

## Data

A combined dataset of **175,419 code samples** in several languages, built from public sources:

- BigVul (C/C++ functions from real CVEs) and a CWE-enriched BigVul / PrimeVul subset
- Code Vulnerability Labeled Dataset (Python, JavaScript, Java, PHP, Go)
- CyberNative vulnerable / secure code pairs

Each sample carries multi-label targets over **30 CWE types + `safe`**. The label distribution is extremely skewed: in the test split there are 15,655 `safe` labels, while many CWEs have fewer than 10 examples and three (CWE-276, CWE-434, CWE-918) have none.

## Detection model

| | v1 (baseline) | **v2 (current)** |
|---|---|---|
| Base model | CodeBERTa-small (6 layers, ~84M) | **GraphCodeBERT-base (12 layers, ~125M)** |
| Loss | class-weighted BCE | **Asymmetric Loss** (`gamma_neg=4, gamma_pos=0, clip=0.05`) |
| Training | single phase | **two phases:** bottom 8 layers frozen (4 epochs, lr 1e-4), then full fine-tuning (≤9 epochs, lr 2e-5, early stopping) |
| Decision rule | one global threshold | **per-class thresholds** tuned on validation + **temperature scaling** (T = 0.616) |
| **Test macro-F1** | 0.116 | **0.476** |

Other v2 test metrics: micro-F1 0.943, weighted-F1 0.945, `safe` F1 0.982, macro precision 0.482, macro recall 0.528.

Selected per-class test F1: CWE-89 SQL injection 0.79 · CWE-190 integer overflow 0.77 · CWE-94 code injection 0.71 · CWE-119 buffer errors 0.71 · CWE-200 information exposure 0.70 · CWE-362 race condition 0.70 · CWE-79 XSS 0.59 · CWE-20 input validation 0.57.

## Repair model

CodeT5+ (220M) fine-tuned on **7,374** vulnerable → fixed pairs (994 validation, 941 test), filtered from the dataset above.

| Test metric | Value |
|---|---|
| BLEU | 81.0 |
| ROUGE-L | 0.788 |
| **Exact match** | **1.4%** |

High BLEU with very low exact match means the generated code is mostly a near-copy of the input: surface-similarity metrics overstate how often a real fix is produced. A proper evaluation needs functional or security checks of the patched code.

## Limitations

- **Rare classes:** seven CWE types score F1 = 0; three of them have no test examples at all, and zero-support classes distort the macro average.
- **Imbalance-dominated metrics:** micro and weighted F1 mostly reflect the `safe` class.
- **Context:** inputs are truncated to 512 tokens.
- **Data quality:** public vulnerability datasets have known label noise and possible near-duplicates across splits; cross-project generalisation is untested.
- **Repair:** BLEU / ROUGE do not measure whether a fix is correct or secure.

This is a research prototype, not a replacement for code review or static analysis tools.

## Next research questions

1. How should multi-label vulnerability detection be evaluated when many classes have very few or zero test examples?
2. Does the detector generalise across datasets and projects (train on one source, test on another)?
3. How much do duplicates between training and test data inflate the reported scores?
4. Can repair be evaluated by whether the patched code still compiles and no longer triggers the weakness?

## Reproducing

The training code is published as four notebooks (exported as `.py`) in [vuln-classifier-training-notebooks](https://huggingface.co/ayshajavd/vuln-classifier-training-notebooks):

1. `notebook1_classifier_phase1.py`: frozen-layer training with Asymmetric Loss
2. `notebook2_classifier_phase2.py`: full fine-tuning with early stopping
3. `notebook3_thresholds_calibration_eval.py`: per-class thresholds, temperature scaling, test evaluation
4. `notebook4_fixer_training_v3_FINAL.py`: CodeT5+ repair model

Trained on Kaggle GPUs (NVIDIA T4).

## Author

**Ayesha Javed**, BS Software Engineering, COMSATS University Islamabad (Lahore).
Hugging Face: [ayshajavd](https://huggingface.co/ayshajavd)

> Not to be confused with [Out_of_harms_way](https://github.com/ayshajaved/Out_of_harms_way), my earlier Google Solution Challenge web app on digital-safety awareness.

## License

Apache-2.0, matching the published models.
