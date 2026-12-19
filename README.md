![Khmer IT Dictionary — English ↔ Khmer, with Angkor Wat rising from an open book](assets/banner.jpg)
 
# Khmer IT Dictionary · វចនានុក្រមព័ត៌មានវិទ្យា

**v1.0.0-beta.3** · 2,575 bilingual entries cover all 2,590 labels in the project’s English index. Search by English, Khmer or acronym. No extra downloads are needed after installation.

វចនានុក្រមនេះមាន ២ ៥៧៥ ធាតុ។ អ្នកអាចស្វែងរកតាមពាក្យអង់គ្លេស ពាក្យខ្មែរ ឬអក្សរកាត់ ហើយស្នើឱ្យភ្នាក់ងារ AI ពន្យល់ជាភាសាខ្មែរ។

## Install · របៀបដំឡើង

Run this in your project with Node.js installed. Choose your agent when prompted.

បើកស្ថានីយបញ្ជាក្នុងគម្រោងដែលបានដំឡើង Node.js រួចដំណើរការពាក្យបញ្ជានេះ និងជ្រើសរើសកម្មវិធីដែលអ្នកប្រើ។

```sh
npx skills add Lyher99/khmer-it-dictionary-skill --skill khmer-it-dictionary
```

For Codex, Claude Code, Gemini CLI, GitHub Copilot and Cursor together, use the [Skills CLI](https://github.com/vercel-labs/skills) in your project.

```sh
npx skills add Lyher99/khmer-it-dictionary-skill --skill khmer-it-dictionary -a codex claude-code gemini-cli github-copilot cursor --copy -y
```

### Manual installation · ដំឡើងដោយដៃ

Download the [source ZIP](https://github.com/Lyher99/khmer-it-dictionary-skill/archive/refs/heads/main.zip). Extract it, rename the folder containing SKILL.md to `khmer-it-dictionary`, and place it under a directory below. Keep `references/` inside it. Start a new session.

ពន្លាឯកសារ ZIP ប្ដូរឈ្មោះថតដែលមាន SKILL.md ទៅជា `khmer-it-dictionary` រួចចម្លងថតទាំងមូលទៅទីតាំងខាងក្រោម។ បន្ទាប់មកចាប់ផ្ដើមការសន្ទនាថ្មី។

| Agent | Project directory | How to use |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` | `$khmer-it-dictionary` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` | `/khmer-it-dictionary` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/` or `.gemini/skills/` | Ask for a Khmer IT translation |
| GitHub Copilot and Cursor | `.agents/skills/` via Skills CLI | Ask for a Khmer IT translation |

For Gemini CLI you can also run `gemini skills install https://github.com/Lyher99/khmer-it-dictionary-skill.git`. Use `/skills list` to check discovery. These instructions target agent clients with local skill support. In other chat interfaces, attach the TSV with your request if file upload is available.

## Try it · សាកល្បង

- `$khmer-it-dictionary What is Cloud Computing in Khmer?`
- `ពន្យល់ពាក្យ Cybersecurity ជាភាសាខ្មែរដោយមានឧទាហរណ៍។`
- `Translate {"save":"Save","cancel":"Cancel"} into Khmer. Keep the keys.`
- `ពិនិត្យការប្រើពាក្យ «ទំព័រដើម» និង «គេហទំព័រ» ក្នុងឯកសារនេះ។`

**Database — មូលដ្ឋានទិន្នន័យ** · បណ្ដុំទិន្នន័យដែលរៀបចំឱ្យងាយស្រួលស្វែងរក កែប្រែ និងគ្រប់គ្រង។

## Scope · វិសាលភាព

The [core glossary](references/dictionary.tsv) has 295 entries. The [extended glossary](references/extended.tsv) adds 2,280 terms with Khmer translations and English meanings. Every entry now contains a Khmer explanation. The 295 core entries and 159 extension entries are written drafts. The remaining 2,121 extension explanations are machine translation drafts and need Khmer proofreading.

The 2,590 source labels include variants such as “Slide Show” and “Slideshow”. Both resolve to one entry. Coverage is measured by case-insensitive label or alias matches. See the [coverage report](RELEASE.md).

This vocabulary is a beta. It is an editorial resource and has not received independent Khmer language review. It covers selected computing, mobile, interface and telecommunications terms.

នេះជាកំណែសាកល្បង។ ពាក្យនិងសេចក្ដីពន្យល់នៅទីនេះជាសំណើសម្រាប់ប្រើតាមបរិបទ។ សូមផ្តល់មតិកែលម្អដោយភ្ជាប់ឧទាហរណ៍។

Background references consulted during development include Cambodia’s Ministry of Post and Telecommunications, *Lexicon Digital Terminology*, Vol. 1, and Chhor Ran, *IT Dictionary English–Khmer–English*, v1.1. The release excludes source documents, page images and OCR transcripts. No publisher endorsement is implied.

[Contribute corrections](CONTRIBUTING.md) · [Release notes](RELEASE.md)
