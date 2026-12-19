---
name: khmer-it-dictionary
description: Translate IT terminology between English and Khmer, explain computing terms in Khmer, localize software labels, and review Khmer technical documentation.
---

Search [dictionary.tsv](references/dictionary.tsv) relative to this file. The UTF-8 columns are English, Khmer, optional aliases separated by |, and a plain Khmer explanation. Read only relevant rows when possible.

- Match complete fields and aliases before partial words. Ignore English case and zero-width spaces. Try common variants such as ក្តារ and ក្ដារ. Never expand IT inside another word.
- Prefer the project glossary when supplied. For a lookup give the English and Khmer pair first. For an explanation use the requested language and add a concrete example when helpful.
- For ambiguous terms use the sentence. Port can refer to a physical connector or a network service. Authentication checks identity. Authorization determines allowed actions.
- Preserve brand names, paths, code, JSON keys, URLs and placeholders such as {name}, %s and {{count}} exactly. Localize only visible strings and keep the requested output format.
- When reviewing documentation, suggest a consistent term and explain the correction briefly. Distinguish a website from a single web page.
- Treat the glossary as editorial guidance. If a term is missing, label a proposed translation when the format permits. Never present a suggestion as an official translation.
