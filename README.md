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
