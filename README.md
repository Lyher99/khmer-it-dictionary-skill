# Khmer IT Dictionary · វចនានុក្រមព័ត៌មានវិទ្យា

**v1.0.0-beta** · 295 English–Khmer entries with short Khmer explanations. The glossary works offline with no extra downloads or scripts. Your agent may still need its usual model connection.

ស្វែងរកពាក្យព័ត៌មានវិទ្យាជាភាសាខ្មែរ ឬអង់គ្លេស អានសេចក្ដីពន្យល់ខ្លីៗ និងពិនិត្យការបកប្រែផ្ទាំងកម្មវិធី។ វចនានុក្រមនេះមាន ២៩៥ ពាក្យ។

## Install · របៀបដំឡើង

Download and unzip the release. Copy the entire `khmer-it-dictionary` folder into one location below. Start a new session.

ទាញយកឯកសារ ZIP រួចពន្លាវា។ ចម្លងថត `khmer-it-dictionary` ទាំងមូលទៅទីតាំងមួយខាងក្រោម រួចចាប់ផ្ដើមការសន្ទនាថ្មី។

| Agent | This project | All projects |
| --- | --- | --- |
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

Check that the copied folder contains SKILL.md and references/dictionary.tsv. Other agents can use the same folder if they support Agent Skills. See [installation paths](https://developers.openai.com/api/reference/cli).

## Try it · សាកល្បង

- `$khmer-it-dictionary What is Cloud Computing in Khmer?`
- `ពន្យល់ពាក្យ Cybersecurity ជាភាសាខ្មែរដោយមានឧទាហរណ៍។`
- `Translate {"save":"Save","cancel":"Cancel"} into Khmer. Keep the keys.`
- `ពិនិត្យការប្រើពាក្យ «ទំព័រដើម» និង «គេហទំព័រ» ក្នុងឯកសារនេះ។`

**Database — មូលដ្ឋានទិន្នន័យ** · បណ្ដុំទិន្នន័យដែលរៀបចំឱ្យងាយស្រួលស្វែងរក កែប្រែ និងគ្រប់គ្រង។

## Scope · វិសាលភាព

This beta uses an independently written [glossary](references/dictionary.tsv). It is an editorial resource and has not received independent Khmer language review. It covers selected computing, mobile, interface and telecommunications terms.

នេះជាកំណែសាកល្បង។ ពាក្យនិងសេចក្ដីពន្យល់នៅទីនេះជាសំណើសម្រាប់ប្រើតាមបរិបទ។ សូមផ្តល់មតិកែលម្អដោយភ្ជាប់ឧទាហរណ៍។

Background references consulted during development include Cambodia’s Ministry of Post and Telecommunications, *Lexicon Digital Terminology*, Vol. 1, and Chhor Ran, *IT Dictionary English–Khmer–English*, v1.1. The release excludes source documents, page images and OCR transcripts. No publisher endorsement is implied.

[Contribute corrections](CONTRIBUTING.md) · [Release notes](RELEASE.md)
