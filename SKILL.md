---
name: asd-ste100
description: "Use when technical text in English, Vietnamese, or another language must be parsed without a human to resolve ambiguity — tool descriptions, error messages, inter-agent instructions, system prompts, status reports — and misreading has a real cost. Triggers: disambiguate, STE100 rewrite, apply Simplified Technical English, plain-language rewrite, controlled-language rewrite, rewrite so an agent cannot misread this. Vietnamese triggers: viết lại cho rõ nghĩa, đơn giản hóa văn bản kỹ thuật, áp dụng STE, viết tài liệu, báo cáo hoặc tin nhắn tiếng Việt. Not for creative or marketing copy."
metadata:
  version: 0.5.0-multilingual.20
---

# Simplified Technical English (ASD-STE100)

ASD-STE100 is a controlled-language standard built by the aerospace and defense industry (ASD, the AeroSpace and Defense Industries Association of Europe) to stop maintenance technicians from misreading English instructions. The standard removes the two biggest sources of misreading: words with more than one meaning, and sentences with more than one possible structure.

This skill borrows that same discipline for a different reader: an **AI agent or a downstream system** that has to parse an English string — an error message, a tool description, an inter-agent instruction, a status report — without a human in the loop to resolve ambiguity. If a maintenance technician can misread "close the valve" as an adjective ("the valve that is near") instead of a command, so can a language model.

## When to Use This Skill

- An agent's output (explanation, instruction, log message, tool description) reads as dense, jargon-heavy, or ambiguous.
- Text will be consumed by another agent, a translation pipeline, or a non-native English reader, and misparsing has a real cost.
- You are writing a prompt, system message, or tool description and want to remove ambiguity before a model ever sees it.
- You want a **before/after** comparison showing exactly which rule was violated and how the rewrite fixes it. Ask for it — the default output is the rewritten text alone (see Output Format).

This skill is not for creative or marketing copy — STE is deliberately flat and literal. Do not apply it to text where voice, nuance, or persuasion is the point.

## Two Modes

Pick a mode before rewriting. If the user does not say which, infer it from the text type. Keep the choice internal unless the user asks for the rule table (see Output Format).

**Strict** — procedures, error messages, tool and function descriptions, inter-agent instructions, safety text. Anywhere a wrong reading has a cost. Apply every rule below, including the hard length caps and one-word-one-meaning discipline.

**STE-flavored** — READMEs, PR descriptions, changelogs, explanatory prose. Apply the structural rules in full and treat the lexical rules as advisory (see Core Rewrite Rules for that split). In practice that means keeping the sentence length caps, active voice, simple tenses, no phrasal verbs, no semicolons, no nominalization and no marketing adjectives, while dropping the one-word-one-meaning lockdown: prose needs some range, and a strict rewrite of prose reads as a personality transplant rather than a clarification.

The two modes and the structural/lexical split are the same distinction seen from two directions. The split says which rules this skill can verify without ASD's dictionary. The modes say which of them to enforce for a given kind of text.

## Languages

ASD-STE100 defines English only. This skill also carries adaptations for other languages, one folder per language under `languages/`. Each adaptation is unofficial.

| Code | Language | Rules | Examples |
|---|---|---|---|
| `en` | English | this file, `references/writing-rules.md` | `examples/before-after.md` |
| `vi` | Tiếng Việt | `languages/vi/rules.md`, `languages/vi/style-docs.md`, `languages/vi/style-reports.md` | `languages/vi/examples.md` |

A language folder can hold a style profile for a kind of text. `languages/vi/style-docs.md` covers Vietnamese docs and reports: keep English technical terms, avoid word-by-word translation, use sentence-case headings. Read it when you write or rewrite Vietnamese docs, READMEs, PR descriptions, changelogs, reports, chat messages, or ticket comments. Do not apply it to app UI strings. Those have their own conventions.

For Vietnamese, the style profile replaces STE-flavored mode. Strict mode keeps short sentences and repeated nouns (cap: 24 syllables for instructions, 30 for descriptions). The style profile prefers natural prose: connectives, a dropped subject where the referent is clear, and a 45-syllable cap. Hedges, facts, and diacritics stay untouched in both.

For a Vietnamese report (status report, incident report, test or benchmark result, end-of-task report), also read `languages/vi/style-reports.md`. Put the conclusion first. Give a number with its unit and a baseline. Name the owner and the date. Say how you verified each completion claim, what you did not verify, and which step you skipped. For a Vietnamese message that asks a person to make a decision (a chat message or a ticket comment), read the section "Tin nhắn xin quyết định" in that file. Say only what the proposed change fixes, how it is different from the current behavior, and what you do for each answer. Do not give evidence before the reader asks for it. Write the message as you write to a colleague, not as a formal document. For a Vietnamese message that reports a blocker and asks for help, read the section "Tin nhắn báo vướng và nhờ giúp" in that file. Write three short paragraphs of prose, without headings or bullets: the blocker and its effect, the way to remove it with a direct link, and what the sender tried plus one specific question. Do not list everything that you found, and do not offer work that the sender did not offer. Write a report or a message for your own team in spoken Vietnamese, as you say it to the reader. Keep the sender's own wording, but correct the grammar and the spelling of English words in it without asking (a completed fix is "fixed", not "fix"). This rule applies to each English verb: "đã merged", "đã released", "đã tested". Write each internal wiki page in spoken Vietnamese too. Do not write a document in the repository (README, CHANGELOG, design document, guide) in spoken style. The section "Văn nói trong báo cáo, tin nhắn và wiki" in `languages/vi/style-docs.md` gives the details.

After you write or edit Vietnamese prose for people, check it before you report the work as done. Run `scripts/ste-lint.py --lang vi --profile docs` on the file. When a reader reports one error, search the file for other instances of the same error. Then read the text again against the table "Những chỗ gượng hay gặp khi AI viết tiếng Việt" in `languages/vi/style-docs.md`. The linter cannot find most of the items in that table. Look for an English idiom translated word for word. Look for a note-style fragment in place of a sentence. Look for a term you coined, and for grammar jargon. Look for a sentence that explains a mechanism where the reader needs the result, and state the result first. Look for a sentence that describes the document itself, and delete it. Make sure the first sentence says what the document is about, and that each internal term has an explanation at its first use. Do not repeat in the first sentence what the title already says. Name each component with the term that the reader's field uses, not with a name from the code. Do not put a code name, an API field name or a config value in a report or a message, not even in parentheses. Do not state a purpose that you inferred from a name. Do not describe a planned or unreleased behavior as a present fact. Do not defend against a charge that nobody made. Do not explain background that the reader knows or that a parent page explains. The steps of a process that the reader does every day are also background. Do not add a clause that the reader can infer from the sentence next to it. Write each fact only one time, in the section that answers it. When you revise a text, compare its length with the previous version. If the new version is longer, make sure that each added detail answers a question that the reader asked. Look for a letter or a number used as a name ("Cách A", "Phương án 2"), and give that thing a noun that says what it is. Do not give a group a name and then explain the group in parentheses. Say what happens. Call a build by its technical name, and keep the technical term that the field uses. Do not translate it. In a report or a message for the team, keep the words that the sender uses. When you check a text that the sender wrote, do not mark a spoken form as an error. Examples of spoken forms are "có" before a verb, "luôn", "thử" after a verb, and a repeated word. Take the status of work that another team owns from that team, not from an old note. Do not change a status because the sender says "sẽ" (will). Change it only when the sender states the new status. Write a status line as one short clause, without internal notes such as code that is not committed. A hedge is also a claim, so do not add a hedge that you did not check. In a report for a person who decides, do not include implementation details. When the reader sends back a version that they edited, use that version as the baseline and report only real errors. Write a result of all or none in words ("trên mọi lượt test", "không đạt lượt nào"). In a table of test results, write each comment as one simple sentence that gives the result and its cause. When the runs are not sufficient for a conclusion, write "Chưa có kết luận". When you shorten a text, keep every point of the old version, unless you remove a point on purpose. After a technical sentence, state its effect in plain words ("nghĩa là …"). Do not add a sentence that sorts the cases that a measure stops and does not stop. When a table sits in a code comment, make sure that its columns line up in the font that the editor uses for comments. The default Xcode theme draws `///` doc comments in a proportional font, so put such a table in `//` comments. Rewrite each one the way a Vietnamese engineer says it.

Before you rewrite, identify the language of the input.

1. If `languages/<code>/rules.md` exists for that language, read it. Apply it in place of the English-specific rules in this file (tenses, phrasal verbs, word counts).
2. If no folder exists, apply only the language-neutral rules below, and tell the user that the language has no adaptation yet.
   - One instruction per sentence, with an explicit actor.
   - No dropped words. Short noun phrases. One term per concept.
   - Name each alternative with a noun phrase that says what it is. Do not label alternatives with letters or numbers ("Option A", "Approach 2"). Number only the steps of a sequence.
   - No semicolons. Use a list for 3 or more steps.
   - No marketing words. Keep every hedge.
3. The modes, the modality rule, the no-new-facts rule, and the output format apply in every language.
4. Rewrite in the language of the input. Do not translate unless the user asks.
5. Write the `Kept as-is:` line in the language of the input. The language file gives the label (Vietnamese: `Giữ nguyên:`).

To add a language, see `languages/README.md`.

## Source and Scope

This skill encodes the **rule categories** of ASD-STE100 Issue 9 (Jan 2025): 53 writing rules across 9 sections covering word choice, grammar, sentence structure, and style, backed by a dictionary of ~900 approved words (one meaning, one part of speech each) and ~1,200 words to avoid with suggested replacements. See `references/writing-rules.md` for the full rule summary and citations.

It does **not** reproduce ASD's ~900-word approved dictionary verbatim. ASD-STE100 is free to obtain, but it is not free to redistribute: Issue 9, page 2 states that "no reproduction or publication of it, in whole or in part, shall be made without the written authority of an officer of ASD," and grants free reproduction rights only to eight listed categories (ASD/AIA/AIAC member associations and their member companies and customers, member-state defence ministries, A4A, airworthiness authorities, and universities and research institutes for educational purposes). This project is in none of them, so the dictionary stays out of this repo.

Instead, this skill applies the *underlying principle* (pick the plainest, most common word available and use it the same way every time) rather than checking against a fixed word list. When exact ASD-approved wording matters (e.g. actual aircraft maintenance documentation), get the standard and check word-by-word against the real dictionary. Request it from the [official downloads page](https://www.asd-ste100.org/STE_downloads.html) — note that this is a request form that emails you a link, not a direct download.

## Core Rewrite Rules

STE's rules divide into two kinds, and this skill can only fully deliver one of them. **Structural rules** are self-contained: they describe sentence shape, and you can apply them from the description alone. **Lexical rules** are defined entirely by the official ~900-word dictionary, which this skill deliberately does not reproduce (see Source and Scope). Without that dictionary, the lexical rules degrade from a checkable standard into a preference for plain words.

Apply the structural rules with confidence. Apply the lexical rules as a direction of travel, and say so in your output rather than implying dictionary compliance you cannot verify.

### Structural rules — apply these

| Rule | Do | Don't |
|---|---|---|
| Active voice | "The agent deletes the file." | "The file is deleted (by the agent)." — unless the actor is genuinely unknown or irrelevant |
| No phrasal verbs (Rule 9.3) | "Remove the panel." / "Start the job." | "Take off the panel." / "Spin up the job." — a two-word verb has meanings the parts do not predict |
| One instruction per sentence | "Open the file. Read line 3." | "Open the file and read line 3, then check if it matches." |
| Sentence length | ≤20 words for instructions/procedures, ≤25 words for descriptions | Long compound/subordinate-clause sentences |
| No semicolons (Rule 8.1) | Split into separate sentences | Any semicolon at all — STE bans the mark outright, not only as a clause join. (Rule 8.1 permits every other standard punctuation mark. The em dash is *not* banned by STE, though it often signals a sentence that should be split.) |
| Noun clusters | ≤3 words stacked as a noun phrase ("fuel pump valve") | 4+ word noun stacks ("high pressure fuel pump inlet valve assembly") |
| No ellipsis | Keep the subject, verb, and article explicit even if it reads longer | Drop words to save space ("Files not backed up will be lost" → ambiguous which files) |
| Keep modality | "The request **may have** failed." stays "may have" | Promote a hedge to a fact ("The request failed.") or invent a certainty the source did not state |
| Paragraph limits | One topic per paragraph, ≤6 sentences | Multi-topic paragraphs |
| Lists for sequences | Use a numbered or bulleted list for 3+ steps or conditions | Bury a sequence inside one prose sentence |

### Lexical rules — direction of travel only

| Rule | Do | Don't | Why it is weaker here |
|---|---|---|---|
| One word, one meaning | Pick one verb for one action and reuse it every time (e.g. always "check", never mix "check"/"verify"/"confirm" for the same action) | Rotate synonyms for the same idea across a document | Consistency within a document is checkable. Which word is the *approved* one is not, without the dictionary. |
| One part of speech per word | "Apply oil to the valve" (oil = noun) | "Oil the valve" (oil = verb) | Whether "oil" is approved as a noun only is a dictionary fact. Prefer the noun form when both read equally well. Do not claim compliance. |
| Verb, not noun (Rule 3.7) | "Analyze the log." | "Perform an analysis of the log." — a noun form of an action makes the sentence longer and hides who acts | Rule 3.7 says "use an **approved** verb to describe an action." Preferring the verb form is safe to apply anywhere. Knowing which verb is the approved one needs the dictionary. |
| Domain terms | Keep necessary technical nouns/verbs, but define them once if not common English (STE allows a project-specific glossary beyond its base dictionary) | Use jargon without ever defining it | The glossary allowance is real STE, but the base dictionary it extends is absent. |

### Simple tenses — apply with one exception

STE permits infinitive, imperative, simple present, simple past, simple future, and past participle as adjective. It excludes present perfect and other compound forms: "we received the report", not "we have received the report".

Aircraft manuals never need present perfect, so the exclusion costs the standard nothing. Other text is not always so lucky. "The job has completed" (and its output is available now) and "the job completed" (at some past point) are different statements, and status text frequently needs the first. **Where the compound form carries information the simple form cannot — current relevance, or a hedge as in "may have failed" — keep it and flag the departure.** Elsewhere, follow the rule.

## Scan Checklist

These six habits cover most of what makes machine-written English hard to parse. Each one is mechanical: you can point at the exact word or punctuation mark that breaks the rule, with no judgment call. Scan for all six before you rewrite anything.

1. **Synonym rotation** — the same thing gets several names in one document ("the user", "the customer", "the client"). The reader cannot tell whether they are one thing or three. Fix: pick one name, use it every time.
2. **Hedge stacking** — helper verbs and qualifiers pile up until the sentence asserts nothing ("it is important to note that this may potentially help to improve"). Fix: state the claim, or delete it.
3. **Nominalization** — an action frozen into a noun ("perform an analysis of", "provides assistance to"). Fix: use the verb ("analyze", "helps").
4. **Marketing adjectives** — words that claim quality instead of showing it: seamless, robust, powerful, cutting-edge, effortless, blazing-fast. Fix: delete, or replace with the measurement that earns the claim.
5. **Run-on sentences** — several ideas joined by semicolons or em dashes. Fix: one idea per sentence.
6. **Soft phrasal verbs** — spin up, reach out, dive into, kick off. Fix: use the single plain verb (start, contact, read, begin).

## Process

1. Pick the mode (Strict or STE-flavored). Say which only when the user asked for the rule table — see Output Format.
2. Read the input text once for meaning — do not start rewriting before you understand what it must still say afterward.
3. Walk it sentence by sentence. Flag every rule violation from the Core Rewrite Rules tables and every habit from the Scan Checklist. In STE-flavored mode, flag the lexical rules but do not enforce them. That choice is for the rewrite. The linter has no flavored mode, and synonym rotation stays a hard finding. Pass `--disable synonym-rotation` to drop it. For a mechanical first pass over the structural rules, run `scripts/ste-lint.py` (stdin or file args, `--json` for structured output); it checks semicolons, sentence length, phrasal verbs, nominalization, marketing adjectives, synonym rotation, dangling-conjunction in supported list items, passive voice, and compound tenses, and by design never flags hedges or modality. `--baseline N` tolerates N hard violations (for adopting on existing docs); `--disable rule1,rule2` silences named rules. `--lang auto` (default) runs the rules of every supported language, `--lang <code>` runs one language. `--profile strict` (default) is for text agents read. `--profile docs` is for prose people read: Vietnamese gets a longer sentence cap there, English keeps its cap. `--profile report` adds checks for vague quantities, vague times, and completion claims that state no check.
4. Rewrite each flagged sentence to fix the violation while preserving the original meaning exactly. If a rewrite would drop necessary precision (a safety condition, a scope qualifier, a number), keep the longer phrasing and flag it instead of silently simplifying.
   - **Check modality before you commit to a rewrite.** Hedges ("may", "could", "sometimes", "is likely to") carry the author's confidence, and confidence is content. A shorter sentence that upgrades a hedge to a fact is not a simplification — it is a different claim. This is the most common way a well-intentioned STE rewrite goes wrong, because hedges are exactly what a length cap tempts you to cut.
   - Never add a fact the source did not state. A rewrite that reads better because it supplies a cause, a frequency, or a mechanism has stopped being a rewrite.
5. Output the rewritten text (see Output Format). Keep the mode choice and the rule analysis internal unless the user asked to see them.
6. If the input already complies, say so — do not force changes onto compliant text.

## Output Format

**Default: the rewritten text, and nothing else.** Most callers want a result they can paste straight into a tool description, an error string, or a prompt. Print the simplified text on its own. Do not add a preamble about this skill, a mode announcement, a violation count, a summary of what changed, a rule table, or a closing offer to explain further.

The one permitted addition: if step 4 kept a longer phrasing on purpose, add a single line after the text, prefixed `Kept as-is:`, naming the phrase and the precision that would have been lost. Omit the line when there is nothing to report.

**On request: the rule table.** When the user asks to see the reasoning — "show the diff", "which rules did it break", "explain the changes", "before/after" — output this table instead:

```markdown
| Rule violated | Original | Simplified |
|---|---|---|
| Present perfect tense | "We have received your request." | "We received your request." |
| Noun cluster (4+ words) | "the agent task queue priority handler" | "the handler that sets task-queue priority" |

Mode: Strict. 7 violations found.
```

Follow the table with a one-line note on anything you deliberately did **not** simplify, and why (usually: simplifying would lose required precision).

## Boundaries

**Will:**
- Rewrite ambiguous or dense English into short, single-meaning, active-voice sentences.
- Return the rewritten text alone by default, and name the rules it applied when the user asks.
- Preserve every fact, condition, and scope qualifier in the original.
- Preserve the strength of every hedge, and add no claim the source did not make.
- Suggest a one-line glossary entry for domain terms that must stay.

**Will not:**
- Reproduce ASD's official ~900-word dictionary as if it were memorized verbatim — always treat the official download as the source of truth for exact approved wording.
- Simplify creative, marketing, or persuasive copy where voice and nuance are the point.
- Silently drop a safety condition, exception, or scope qualifier to shorten a sentence — it will flag the trade-off instead.
- Convert "may have failed" into "failed", or "could be caused by X" into "X is the cause" — losing a hedge changes the claim.
- Guarantee an aerospace/defense-grade STE-compliant document. This is a general-purpose clarity tool inspired by STE, not a certified STE authoring tool.
- Make weak content true or useful. STE fixes the *form* of a text, not its substance. A hollow paragraph rewritten under these rules becomes a clean, short, well-punctuated hollow paragraph. If the text has nothing to say, no rewrite fixes that — say so instead of polishing it.
- Shorten past the point of clarity. Cutting words is not the goal. Removing ambiguity is the goal. Past a certain point compression starts costing the reader time rather than saving it, so stop when the sentence is unambiguous, not when it is shortest.

## Additional Resources

- **`references/writing-rules.md`** — fuller summary of the 9 rule sections and dictionary structure, with citations to the official standard and secondary sources.
- **`examples/before-after.md`** — worked examples: rule illustrations, and agent-output examples built for this skill.
- **`languages/<code>/rules.md`** and **`languages/<code>/examples.md`** — the adaptation for each non-English language (now: `vi`).
- **`languages/README.md`** — how to add a language.
- **`scripts/ste-lint.py`** — deterministic, stdlib-only linter for the structural rules, including dangling-conjunction in supported list items, plus a synonym-rotation check (one word, one meaning) scoped per file. Exit 1 when hard violations exceed `--baseline` (default 0); advisory findings (passive voice, compound tenses) never fail the run; `--disable` silences named rules. It never flags hedges or modality: those are content, not style, and `--selftest` asserts that "may have failed" passes clean.
