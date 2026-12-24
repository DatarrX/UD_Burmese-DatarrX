<div align="center">

# UD_Burmese-DatarrX

**A Burmese-Centric Universal Dependencies (UD v2) Treebank**

[![UD Validation](https://img.shields.io/badge/UD_Validation-Level_1--3_Passed-brightgreen?style=flat-square)](https://universaldependencies.org/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-blue?style=flat-square)](https://creativecommons.org/licenses/by/4.0/)
[![Documentation](https://img.shields.io/badge/Docs-ud.datarrx.org-informational?style=flat-square)](https://ud.datarrx.org)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559515.svg)](#citation)

</div>

---

## စီမံကိန်းအကျဉ်းနှင့် ကြိုးပမ်းမှုနောက်ခံ (Project Overview in Burmese)

**UD_Burmese-DatarrX** သည် မြန်မာဘာသာစကား (Burmese/Myanmar) အတွက် နိုင်ငံတကာ Universal Dependencies (UD v2) စံနှုန်းနှင့်အညီ တည်ဆောက်ထားသော Gold Annotated Treebank တစ်ခု ဖြစ်ပါသည်။ ကွန်ပျူတာဘာသာဗေဒ (NLP) နယ်ပယ်တွင် မြန်မာစာ၏ ပင်ကိုသဒ္ဒါသဘောတရားများ (ဥပမာ : ပုဒ်နှင့် နောက်ဆက်ပစ္စည်း တွဲစပ်မှု၊ အပြော-အရေး ကွဲပြားမှု၊ ကတ္တားနှစ်ထပ် Topic-Comment ဝါကျများနှင့် မျိုးပြပစ္စည်းစနစ်) မပျောက်ပျက်စေဘဲ နိုင်ငံတကာစံဘောင်အတွင်း တိကျစွာ အသုံးချနိုင်ရန် ရည်ရွယ်၍ **ခန့်ဆင့်ဟိဏ်း (Khant Sint Heinn)** ၏ ဦးဆောင်ရေးသားပြုစုမှုနှင့်အတူ **DatarrX Foundation** မှ တစ်နှစ်ကျော်ကြာ ပူးပေါင်းအားထုတ် တည်ဆောက်ခဲ့ခြင်း ဖြစ်ပါသည်။

ဆရာကြီးမောင်သာနိုး၏ *ဗမာစာ ဗမာစကား*၊ ဆရာကြီးဦးသောင်းလွင်၏ *နည်းသစ်မြန်မာသဒ္ဒါ* နှင့် မြန်မာစာအဖွဲ့၏ *မြန်မာသဒ္ဒါ* ကျမ်းများကို အခြေခံကိုးကားကာ နေ့စဉ်သုံးအပြောစကားများမှစ၍ ဂန္ထဝင်အရေးအသား၊ ဥပဒေ၊ ဆေးပညာ၊ နည်းပညာနှင့် ကိန်းဂဏန်းအချက်အလက်များအထိ စုံလင်စွာ စုဆောင်းစိစစ်ခဲ့ပါသည်။ ယခုအခါ ပထမဆုံးမှတ်တိုင်အဖြစ် **စံပြဝါကျ ၁,၀၀၀ တိတိ** ကို UD Validator Level 1, 2, 3 စစ်ဆေးမှုများတွင် အမှား (၀) ခုဖြင့် အောင်မြင်စွာ ထုတ်လွှင့်နိုင်ခဲ့ပြီး Official Universal Dependencies Repository သို့ တင်သွင်းနိုင်ရန် ဆက်လက်ကြိုးပမ်းလျက် ရှိပါသည်။

---

## Summary

**UD_Burmese-DatarrX** is a gold-standard Universal Dependencies (UD v2) treebank for the Myanmar (Burmese) language. Led and authored by **Khant Sint Heinn** in collaboration with the **DatarrX Foundation**, this resource is the result of more than a year of joint effort to establish a Burmese-centric morphosyntactic framework that respects the agglutinative and analytic nature of Burmese without forcing foreign grammatical categories onto the language, while maintaining full compliance with international UD v2 standards.

Rather than duplicating lengthy annotation rules inside this repository, the complete and continuously updated annotation guidelines, linguistic tests, and CoNLL-U examples are published on our official documentation website:

**[https://ud.datarrx.org](https://ud.datarrx.org)**

### Data Packaging & Usage

All **1,000 gold-annotated sentences** are currently packaged in **`my_datarrx-ud-test.conllu`**. Users and researchers are welcome to use the dataset as provided for evaluation, or freely split it into `train`, `dev`, and `test` partitions according to their own experimental or application requirements.

---

## Corpus Statistics & Tag Inventory

The corpus covers both **spoken** and **written** Burmese across three social registers (`normal`, `intimate`, `high`), including everyday conversation, classical prose, legal texts, medical texts, numerical expressions, and English code-switching (`Lang=en`).

### Overview

| Metric | Count |
| :--- | :---: |
| **Sentences** | 1,000 |
| **Syntactic Words (Tokens)** | 10,959 |
| **Multi-Word Tokens (MWTs)** | 37 |
| **Code-Switched Tokens (`Lang=en`)** | 202 |

### Style & Register Distribution

| Category | Subtype | Sentences | Percentage |
| :--- | :--- | :---: | :---: |
| **Style** | `spoken` | 555 | 55.5% |
| **Style** | `written` | 445 | 44.5% |
| **Register** | `normal` | 772 | 77.2% |
| **Register** | `intimate` | 116 | 11.6% |
| **Register** | `high` | 112 | 11.2% |

### Tag Inventory Summary

Across the 1,000 sentences, the treebank actively uses the following tag sets:

* **Universal POS Tags (`UPOS`) : 16 tags used** *(out of 17 UD v2 categories; `X` is reserved in the guidelines for truncated or unclassifiable fragments)*  
  `ADJ`, `ADP`, `ADV`, `AUX`, `CCONJ`, `DET`, `INTJ`, `NOUN`, `NUM`, `PART`, `PRON`, `PROPN`, `PUNCT`, `SCONJ`, `SYM`, `VERB`
* **Dependency Relations (`DEPREL`) : 44 relations used** *(32 base relations + 12 subtypes)*  
  `acl`, `acl:relcl`, `advcl`, `advmod`, `amod`, `appos`, `aux`, `case`, `cc`, `ccomp`, `clf`, `compound`, `compound:dir`, `compound:svc`, `conj`, `cop`, `csubj`, `csubj:outer`, `det`, `discourse`, `discourse:sp`, `dislocated`, `fixed`, `flat`, `flat:name`, `iobj`, `mark`, `nmod`, `nmod:poss`, `nsubj`, `nsubj:outer`, `nsubj:pass`, `nummod`, `obj`, `obl`, `obl:agent`, `obl:tmod`, `orphan`, `parataxis`, `punct`, `reparandum`, `root`, `vocative`, `xcomp`
* **Morphological Features (`FEATS`) : 16 feature categories used**  
  `Aspect`, `Deixis`, `Evident`, `ExtPos`, `Modal`, `Mood`, `NounType`, `NumForm`, `NumType`, `Number`, `Person`, `Polarity`, `Polite`, `PronType`, `Tense`, `Typo`

---

## Validation

This release has been verified against the official Universal Dependencies validation suite (`validate.py` with `--lang my`) and passes **Levels 1, 2, and 3 with 0 errors**:

* **Level 1 (CoNLL-U Format):** Strict 10-column tab-separated format, UTF-8 encoding, and 100% `# text` / `SpaceAfter=No` reconstruction fidelity.
* **Level 2 (UD Specification & Tree Structure):** Valid UPOS/DEPREL inventories, single `root` per sentence, no cycles, and valid MWT formatting.
* **Level 3 (Universal Syntax & Topology):** Compliant UPOS-DEPREL-topology constraints (`leaf-clf`, `nsubj:outer` for topic-comment constructions, `ExtPos` on `fixed` expressions, and proper punctuation attachment).

We are actively preparing this resource for formal submission to the **Official Universal Dependencies Repository**.

---

## Benchmarks & Validation

All experiments below were run on **`my_datarrx-ud-test.conllu`** (1,000 sentences, 10,959 syntactic tokens) to measure tag/dependency consistency and out-of-domain generalization. Because the training and evaluation scripts are not bundled in this repository release, the experimental setup and evaluation scope are documented below.

### Setup & Methodology

* **Model & Framework:** Stanza (`stanza.models.tagger` and `stanza.models.parser`), BiLSTM tagger + Biaffine dependency parser, trained from scratch with `--no_pretrain` (no pretrained word embeddings or transformers).
* **Hyperparameters:** `--batch_size 500`, `--max_steps 1500`, `lang=my`, shuffled with `random.seed(42)` for the 5-fold CV and learning-curve splits.
* **Pipeline:** Gold-tokenized input (except Section 4); end-to-end inference (predicted `UPOS`/`UFeats` fed into the parser).
* **Scoring:** Stanza's built-in evaluation was used for dev checkpoint selection; final reported test metrics (`UPOS`, `UFeats`, `UAS`, `LAS`) were computed with a custom token-level Python evaluator using exact string matching on syntactic tokens (excluding MWT range lines and empty nodes). `AllTags` counts exact match on both `UPOS` and `UFeats`.

### 1. In-Domain 5-Fold Cross-Validation

5-fold split of the 1,000 sentences (`700 Train / 100 Dev / 200 Unseen Test` per fold, `seed=42`).

| Fold | Test Tokens | UPOS | UFeats | UAS | LAS |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Fold 1 | 2,203 | 94.19% | 97.91% | 89.33% | 82.75% |
| Fold 2 | 2,240 | 94.55% | 98.17% | 89.06% | 82.72% |
| Fold 3 | 2,117 | 94.95% | 97.64% | 87.06% | 81.67% |
| Fold 4 | 2,240 | 95.49% | 97.81% | 91.03% | 86.03% |
| Fold 5 | 2,159 | 94.86% | 98.33% | 88.65% | 83.46% |
| **Mean ± Std** | **10,959 (total)** | **94.81% ± 0.48%** | **97.97% ± 0.28%** | **89.03% ± 1.42%** | **83.33% ± 1.64%** |

*Additional single-split reference (`800 Train / 100 Dev / 100 Test`, 1,059 test tokens):* Stanza (`--no_pretrain`) scored `95.94%` UPOS, `98.39%` UFeats, `89.80%` UAS, and `84.23%` LAS. A baseline spaCy `xx` efficiency pipeline (`morphologizer`, `parser`) on the same split scored `92.69%` UPOS, `97.25%` UFeats/Morph, `83.93%` UAS, and `76.22%` LAS.

### 2. Learning Curve

Fixed `200`-sentence test set and `100`-sentence dev set (`seed=42`); training size increased from `100` to `700` sentences from the remaining pool.

![Learning Curve](assets/learning_curve.png)

| Train Sentences | UPOS | UFeats | UAS | LAS |
| :---: | :---: | :---: | :---: | :---: |
| 100 | 85.20% | 94.78% | 76.31% | 64.73% |
| 200 | 89.33% | 96.28% | 81.53% | 72.49% |
| 400 | 91.42% | 97.91% | 86.79% | 78.30% |
| 600 | 93.33% | 98.05% | 86.88% | 80.25% |
| 700 | 94.28% | 98.32% | 89.47% | 83.61% |

From 100 to 700 training sentences, scores increased monotonically by `+9.08 pts` (UPOS), `+3.54 pts` (UFeats), `+13.16 pts` (UAS), and `+18.88 pts` (LAS).

### 3. Out-of-Domain Evaluation (Gold-Tokenized, 50 Sentences)

A separate Stanza model (`--no_pretrain`, trained on `900 Train / 100 Dev`) was tested on **50 unseen sentences** (**644 syntactic tokens**) sampled from `kalixlouiis/myanmar-written-spoken-text-pairs` (25 written/spoken sentence pairs, filtered to exclude exact sentence overlap with `my_datarrx-ud-test.conllu`, `random_state=42`). The 50 sentences were annotated prior to inspecting model outputs; all gold labels were stripped before inference so only gold tokens were supplied to the pipeline.

| Setting | Sents | Tokens | UPOS | UFeats | AllTags | UAS | LAS |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| In-Domain 5-Fold CV (`700 Train`) | 1,000 | 10,959 | 94.81% | 97.97% | — | 89.03% | 83.33% |
| Gold-Tokenized OOD (`900 Train`) | 50 | 644 | 90.37% | 98.14% | 89.44% | 85.25% | 75.78% |
| *Difference (OOD − CV)* | — | — | *-4.44 pts* | *+0.17 pts* | — | *-3.78 pts* | *-7.55 pts* |

* **Higher-F1 relations on OOD:** `case` (`96.1%`, 99/104), `det` (`94.9%`, 47/50), `root` (`94.0%`, 47/50), `mark` (`91.4%`, 37/37 recall), `aux` (`86.9%`, 83/92), and `punct` (`83.6%`, 51/66).
* **Lower-F1 / zero-F1 relations on OOD:** `obl` (`72.5%`), `nmod:poss` (`63.6%`), `acl:relcl` (`62.5%`), `ccomp` (`61.5%`), `advcl` (`57.1%`; over-predicted 24 vs. 11 gold), `obj` (`53.7%`), `nsubj` (`48.8%`), `compound` (`42.9%`), `advmod` (`39.0%`), `compound:svc` (`28.6%`), `nmod` (`28.6%`), and `amod` (`22.2%`). Seven low-support relations had `0.0%` F1 (`15` gold tokens total: `conj` 4, `nsubj:pass` 2, `csubj` 2, `cop` 2, `cc` 2, `iobj` 2, `obl:tmod` 1).
* **Frequent confusions:** `UPOS` — `ADJ→NOUN` (9), `VERB→ADJ` (5), `NOUN→ADJ` (5), `NOUN→ADV` (4), `VERB→ADV` (4), `NOUN→VERB` (4), `PUNCT→PART` (3). `DEPREL` — `amod→compound` (8), `ccomp→advcl` (6), `compound→nmod` (5), `nsubj→obl` (5), `obj→advmod` (4), `compound:svc→advmod` (4), `compound→nsubj` (4). There were also `43` head-only attachment errors (correct `DEPREL`, wrong `HEAD`).

### 4. Raw-Text Diagnostic (Same 50 OOD Sentences)

To test behavior without gold tokenization, the same 50 raw sentences were pre-tokenized using a rule-based syllable breaker (`MM-Syllable`) paired with longest-match recombination (up to 6 syllables) against the 2,344-word corpus vocabulary (`train_900` + `dev_100`). Output tokens were manually reviewed token-by-token to separate segmentation errors (`SEG_ERR`) from tagging/parsing errors on correctly segmented tokens (`OK`).

| Style | Total Seg. Tokens | Segmented `OK` | Seg. Rate | UPOS (on `OK`) | LAS (on `OK`) | Exact Match (on `OK`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Written (25 sents) | 411 | 267 | 64.96% | 95.51% (255/267) | 58.05% (155/267) | 57.30% (153/267) |
| Spoken (25 sents) | 403 | 266 | 66.00% | 96.24% (256/266) | 59.02% (157/266) | 58.65% (156/266) |
| **Overall (50 sents)** | **814** | **533** | **65.48%** | **95.87% (511/533)** | **58.54% (312/533)** | **57.97% (309/533)** |

*Exact Match* checks simultaneous agreement on `UPOS`, `DEPREL`, `HEAD`, and `FEATS`. Over-splitting out-of-vocabulary compounds expanded the 644 gold syntactic tokens into 814 predicted tokens, causing cascading head-attachment errors even on adjacent `OK` tokens.

### Limitations & Notes

* **No bundled scripts or checkpoints:** Training, splitting, segmentation, and scoring scripts, as well as trained Stanza/spaCy models, are not included in this repository release. Exact reproduction of splits and metrics requires reconstructing the pipeline described above.
* **No pretrained models or multi-seed runs:** All scores reflect `--no_pretrain` models and a single random seed (`42`); variance across seeds and performance with multilingual pretrained transformers (e.g., XLM-R, mBERT) have not yet been measured.
* **Corpus scale & rare constructions:** With 1,000 sentences (`700` training sentences per CV fold), low-frequency dependency relations are underrepresented, contributing to `0%` F1 on several rare labels in OOD testing.
* **Evaluator difference:** Final test metrics were computed with a custom exact-match Python script rather than the official CoNLL-18/UD evaluation script; `AllTags` was not logged during the 5-fold CV run.
* **OOD sample constraints & comparison caveats:**
  * The OOD test set is small (`50` sentences / `644` gold tokens), so a handful of sentences with OOV words or rare structures shift overall `LAS` substantially.
  * The OOD model was trained on `900` sentences versus `700` in 5-fold CV, so the equal-data domain gap may be larger than `-7.55 pts`.
  * The gold-tokenized OOD file uses uniform `# style = normal` metadata, so written vs. spoken scores are not split in Section 3.
  * Error inspection on Section 3 flagged a few guideline/consistency edge cases for future revision (e.g., `ပြီး` as `CCONJ` vs. `SCONJ`, `ပူးပေါင်း` as `ADV` vs. `VERB`, `PUNCT→PART` cases, and `ထံ`/`ဆီမှာ` head conventions).
  * Section 4 excludes `SEG_ERR` tokens from the accuracy denominators (`533` of `814` tokens). Its `UPOS` (`95.87%`) is higher than Section 3 (`90.37%`) because harder OOV words were filtered out as `SEG_ERR` (selection effect), so Sections 3 and 4 should not be compared directly as identical denominators.
* **Inter-annotator agreement (IAA):** Formal multi-annotator IAA scores are not included in `v1.0.0`.

---

## Project Maintainers & Contacts

This project is led and maintained by **Khant Sint Heinn** and **Ah Maung Oo**.  
If you have questions, feedback, bug reports, or would like to collaborate, please open an issue in this repository or contact the maintainers directly:

* **Khant Sint Heinn** *(Lead Author, Standard Architect & Maintainer)* : [kalixlouiis@gmail.com](mailto:kalixlouiis@gmail.com)
* **Ah Maung Oo** *(Technical Reviewer, Automation & Maintainer)* : [ahmaungoo24@gmail.com](mailto:ahmaungoo24@gmail.com)

---

## Contributors & License

* **Lead Author & Standard Architect:** Khant Sint Heinn
* **Technical Contributor:** Ah Maung Oo
* **Organization:** DatarrX Foundation
* **License:** This treebank is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. See [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/) for details.

---

## Citation

If you use **UD_Burmese-DatarrX** in your research or software, please cite it as follows:

```bibtex
@misc{2026udburmesedatarrx,
  title        = {{UD\_Burmese-DatarrX}: A Burmese-Centric Universal Dependencies Treebank},
  author       = {Khant Sint Heinn and Ah Maung Oo},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25559515},
  howpublished = {\url{https://ud.datarrx.org}},
  note         = {1,000 gold-annotated sentences, CC BY 4.0}
}
```
