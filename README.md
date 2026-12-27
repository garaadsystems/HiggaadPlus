# HiggaadPlus

**An open-source spelling and grammar checker for Somali.**

*HiggaadPlus waa mashruuc il furan oo lagu dhisayo higgaad-saxe iyo naxwe-saxe af-Soomaali ah.*

> **Status: early research and development.** There is no usable release yet. The [roadmap](#roadmap) shows what is planned, and [Contributing](#contributing) explains how to help.

## Why HiggaadPlus?

*Higgaad* means "spelling" in Somali. The *Plus* stands for going further: grammar, punctuation and clear explanations.

About 24 million people speak Somali, across Somalia, Somaliland, Djibouti, Ethiopia, Kenya and the diaspora. Yet students, teachers, journalists and public offices write it with almost no proofreading support. The main open Somali spell checker we found is a word list last updated around 2011, with no grammar support.

## What makes Somali hard to check

| Error type | Correct | Common mistake | What the checker needs |
|---|---|---|---|
| Vowel length | *duul* (fly) | *dul* (on top) | Context, because both are real words |
| Dropped long vowel | *waxaan* | *waxan* | A list of common function words |
| Doubled consonant | *kalluun* (fish) | *kaluun* | Rules for which consonants can double |
| Word joining | *ka mid ah* | *kamid ah* | Rules for particles that stand alone |
| Glottal stop | *da'* (age) | *da* | Words that need the apostrophe |

Some spellings vary freely, such as *-ay* and *-ey* endings. HiggaadPlus aims to accept both rather than mark one as wrong.

These examples are illustrations, pending review by a Somali linguist.

## How it will work

HiggaadPlus is designed in layers. Simple, predictable layers run first, and the model handles only what they cannot.

1. **Word list:** finds unknown words and suggests likely corrections.
2. **Rules:** fix word joining, punctuation and other predictable errors.
3. **Context ranking:** uses nearby words to choose the best suggestion.
4. **Transformer model:** corrects errors that depend on the whole sentence.
5. **Confidence check:** shows a correction only when the evidence is strong, and otherwise offers a soft suggestion.

The first three layers are designed to work offline.

## Roadmap

- [x] Start the baseline research
- [ ] Publish a written spelling standard
- [ ] Build the word-form pipeline and publish the first reviewed word list
- [ ] Build the offline checker, with rules and automated tests
- [ ] Release a free Telegram bot
- [ ] Train and evaluate the first transformer correction model
- [ ] Publish accuracy and false-alarm results

Possible later work includes a browser extension, an Android keyboard and support for Maay.

## Research

HiggaadPlus builds on our research project, **"Somali Spell Checking and Grammar Correction Using Transformers"**, which is under way. It provides the baseline for the correction model and for how we measure accuracy.

## How we will measure quality

A checker that marks correct Somali as wrong will be switched off, so false alarms are our key measure. Targets for the first release:

| Measure | Target |
|---|---|
| Correct words wrongly flagged | Under 3% |
| Misspelled words found | 80% |
| Correct fix is the first suggestion | 70% |

These are goals, not results. We will publish measured results when the test sets are ready.

## Scope and language standard

The first version covers Standard (Maxaa) Somali. Maay needs its own word list and should be led by Maay speakers, so it is planned as separate work.

No single authority enforces Somali spelling. We will document our choices openly, accept common variants and welcome corrections from every region.

## Contributing

You do not need to be a programmer to help.

- **Somali speakers, teachers and editors:** review words, report wrong examples and suggest spelling rules.
- **Linguists:** help with word formation, grammar rules and the spelling standard.
- **Developers:** work on the data pipeline, checker, tests and bot.
- **Researchers:** help with datasets, models and evaluation.

To start, open an issue describing what you would like to work on. For a language issue, include the sentence, the correction you expect and a short reason.

Please do not submit private messages, or text you do not have permission to share.

## Privacy

HiggaadPlus will store users' text only if they opt in. Names, phone numbers and ID numbers will be removed before anyone reviews it.

## Licence

- **Code:** [Apache License 2.0](LICENSE)
- **Word lists and datasets:** planned as CC BY-SA 4.0, to be confirmed with the first data release

## Acknowledgements

HiggaadPlus is informed by earlier work on Somali and other low-resource languages, including:

- [SomaliWeb v1](https://arxiv.org/pdf/2605.18232), a cleaned Somali web corpus
- [Somali lemmatization corpus](https://aclanthology.org/2026.africanlp-main.17), presented at AfricaNLP 2026
- [Somali language spell checker](https://extensions.openoffice.org/en/node/2727) by Mohamed I. Mursal
