# Topic and purpose upgrade — Luma

Verified 2026-12-02 (Asia/Amman). URL: http://localhost:5101. Repository: https://github.com/omar-qudah/Education-Chatbot. Second-PC folder: D:\Chatbots\EducationChatbot. See tests/purpose-upgrade-summary.json for aggregate machine-readable evidence.

## What the previous integration actually contained

The previous implementation did download external files. Education contained 28 bilingual Q&As derived from 14 selected SciQ exercises, after downloading a 100-row Hugging Face sample; it did not previously import the complete SciQ dataset. The source snapshot had 617 OpenStax-referenced Q&As, many glossary definitions, plus referenced/authored summaries. Finance had 481 OpenStax Q&As and 194 CFPB-referenced authored/glossary entries, not a native Ask CFPB QA API import.

The Kaggle package called Financial Q&A 10k was downloaded, extracted and parsed into **7,000 actual rows**, but zero were imported because company-filing QA was a poor fit and upstream redistribution provenance was not sufficiently confirmed. FinGuide and Arabic QnA cards/trees were inspected; no records were imported. FinQA-30K card access failed with HTTP 401. Their exclusions were not successful imports. Exact old file URLs, hashes, licenses where verified, counts and unknowns are in Data/previous-integration-audit.json. Historical per-row reasons for the 86 unselected SciQ sample rows were not recorded, so they are not invented here.

The earlier 100% figure was an authored regression result largely tied to expected intent labels. It did not establish general semantic correctness. The user reported about **25% Education / 63.2% Finance** from manual testing; those observations are retained separately from the following automated samples.

## New actual dataset downloads and imports

| Dataset | Original available/downloaded union | Considered records | Selected records | Excluded from considered/full download | Published rights |
|---|---:|---:|---:|---:|---|
| SciQ | 13679 | 11679 | 3841 | 7838 | CC BY-NC 3.0 |
| ScienceQA | 21208 | 21208 | 1720 | 19488 | CC BY-NC-SA 4.0 |

SciQ: [dataset/card](https://huggingface.co/datasets/allenai/sciq), [original ZIP](https://ai2-public-datasets.s3.amazonaws.com/sciq/SciQ.zip). The ZIP contains 11,679 train + 1,000 validation + 1,000 test rows; only train was considered for import. Original short answer plus supporting explanation is retained, not distractors. **3,836 new questions** were added and five existing reviewed questions linked to their native provenance. Missing support, figures/context, broken formulas, weak evidence, overgeneralizations and duplicate questions were rejected with exact counts in Data/purpose-provenance.json.

ScienceQA: [authors’ repository](https://github.com/lupantech/ScienceQA), [problems.json](https://raw.githubusercontent.com/lupantech/ScienceQA/main/data/scienceqa/problems.json), [data license](https://github.com/lupantech/ScienceQA/blob/main/LICENSE-DATA). All 21,208 source rows were downloaded; **1,720 self-contained text-only English-learning training exercises** were selected with context/options and worked explanations. Images, non-training splits, other subjects, missing explanations, oversized contexts and positional answer references were excluded. Pan Lu et al., NeurIPS 2022, are attributed; CC BY-NC-SA 4.0 applies to the derived data, separately from code.

Ask CFPB: [official API documentation](https://cfpb.github.io/consumerfinance.gov/ask-cfpb/) and [government content policy](https://www.consumerfinance.gov/privacy/website-privacy-policy/). Sixteen topic searches plus the recorded sample produced 2,573 result occurrences, **651 distinct question URLs** and **121 accepted original Q&As**. This is the downloaded union, not a claim to have crawled the complete site. Legal/deadline-specific, dated, contact-specific and poorly scoped records were excluded. U.S. terminology is explicitly labeled; no local Jordanian legal advice is inferred. CFPB-authored government text is public domain, with third-party exclusions.

Education imports SciQ and ScienceQA; Finance imports Ask CFPB. Each independent repository retains cross-domain audit evidence without importing the other app’s dataset. Files and SHA-256 hashes, HTTP source checks, rejected counts and licenses are in Data/purpose-provenance.json. Original downloads are private under %TEMP%\chatbots-purpose\research; only selected legally redistributable text and license notices are checked in. No source images, scraped full articles or rejected Kaggle content are redistributed. Core topic/purpose summaries and comparisons are original concise bilingual material based on linked primary sources, supplementing the native QA datasets. These summaries are not claimed as external native FAQ records.

## SQL before and after

| Measure | Before | After |
|---|---:|---:|
| Primary questions / answers | 770 / 770 | 6326 / 6326 |
| Alternative rows | 4775 | 4775 |
| Intent storage rows | 473 | 475 |
| Keywords | 859 | 859 |
| Source rows | 100 | 128 |
| Structured topics | 0 | 54 |
| Purpose/dimension answer rows | 0 | 424 |
| Native dataset provenance links | 0 | 5561 |

Added **5556 primary Q&As**. Existing valid Q&A, alternative text, history, sources and all original BotSettings were compared by original IDs/keys and retained: **7816 original rows**. Existing advanced rules and synonyms remain. Dataset questions are grouped by source rather than inflating intent counts with one new intent per exercise. Core purpose facts are balanced Arabic/English; the external datasets themselves remain English, so the entire expanded corpus is not claimed to be evenly translated. Backups precede the upgrade; no unrelated database, DROP or RESTORE REPLACE was used.

New tables: KnowledgeTopics, TopicAnswers, DatasetRecords and DatasetAudits. TopicAnswers stores one sourced answer per topic/purpose/language, plus compare.* dimensions. KnowledgeTopics.AliasesJson supports legacy arrays and the current object with aliases/category. DatasetRecords links original native IDs to normal Questions/Responses; DatasetAudits records the source selection and actual inserted/reused counts. Versioned imports are transactional and idempotent. Iterative local metadata versions have zero new Q&As after the first import; they do not multiply the corpus.

## Matching, purpose and comparisons

Topic detection and purpose classification are separate. Definition, explanation, causes, effects, benefits, disadvantages, comparison, how-to, examples, calculation and problem solving are represented; follow-up is exposed through requestType/contextUsed while retaining its substantive purpose. The API returns topic and purpose as well as the compatible intent field.

Longest complete aliases, normalization, controlled inflections, synonyms, Arabic clitics, spelling tolerance and named-concept span checks preserve specific concepts such as REST API and relational database. Bare describe/explain requests can compose a verified definition with an example, benefit or structured property; unsupported purposes clarify instead of silently using a dictionary definition. Legacy matching keeps its configured 0.78 minimum and 0.055 margin. Short fuzzy English aliases and isolated Arabic near-spellings are constrained to avoid best→REST or افهم→أسهم. The verb mean in What does X mean is separated from the statistics concept. English vocabulary inside an Arabic question no longer switches the whole response language.

External QA has a separate inverted token index and native provenance. Normalized exact matches and high-confidence near-exact lexical matches precede generic topics, preventing a stored specific exercise from being replaced with a parent definition. Polite wrappers normalize generically; arbitrary paraphrases still require sufficient lexical evidence. Retrieval uses fixed overlap/margin, negation and numeric consistency guards, with no learned model, embeddings or external runtime API.

Comparisons identify two concepts independently and compose at least two shared verified dimensions, with both source URLs. No stored pair or verbatim comparison is required. Supported families include programming languages, TCP/UDP, HTTP/HTTPS, SQL/NoSQL, abstraction/encapsulation, arrays/linked lists, mitosis/meiosis, mass/weight, mean/median, cards, saving/investing, stocks/bonds, revenue/profit, assets/liabilities and APR/APY. Unsupported pairs or an unspecified second concept clarify.

Session memory is SQL-backed and isolated per owned session. Valid decision-tree choices run before broad topic definitions. New topics and cancellation reset pending operations. Known follow-ups keep topic/purpose, and category filtering applies to structured facts and dataset retrieval. Knowledge snapshots are cached for at most two minutes, invalidated after successful admin mutations; session state is never shared in that cache.

## Calculations

Existing arithmetic, averages, weighted averages, percentages, GPA, grades, statistics and geometry remain. A closed symbolic linear parser now handles equations such as 3x + 9 = 24, 2(x + 3) = 18 and variables on both sides. It rejects nonlinear products, variable denominators, malformed input, unbounded values and unsupported syntax. Percent-of-natural-quantity requests such as What is 15% of 850 produce a computed result. The parser does not execute user code.

## Actual tests and their limits

| Sample | Before | After |
|---|---:|---:|
| Frozen semantic diagnostic | 10/50 (20.00%) | 50/50 |
| User-reported questions | 3/20 (15.00%) | 20/20 |
| Transfer first pass, preserved before its fixes | — | 44/52 (84.62%) |
| Transfer final regression | — | 52/52 |
| Previous 307-turn label-compatible regression | — | 302/307 (98.37%) |

All supported numeric checks in the 307-turn suite passed (35 cases). The primary semantic suites cover 122 turns, including user examples, bilingual/Jordanian questions, comparisons, purpose, context, calculations and safe rejection. The unchanged previous production engine on the second PC was evaluated with identical final diagnostic/user fixtures; their SHA-256 hashes match. Rubric corrections to numeric field names, equivalent English word forms and safe rejection wording are documented and the old baseline was rerun, rather than comparing unequal expectations.

These tests are agent-authored with deterministic semantic anchors and numeric oracles, not independent human semantic grading. Fixtures are separate from importer and seed records; expected labels/values are never sent to runtime matching. Transfer first-pass evidence is preserved; after it informed general fixes, the final run is regression. Import integrity uses source-native questions and is explicitly not an independent accuracy test: 40/40 native samples and 20/20 unstored polite wrappers retrieved their sources. This does not establish arbitrary paraphrase accuracy. Matching confidence is a rule score, not factual probability. No universal 100% real-world accuracy is claimed.

Public /api/chat timing: 18 sequential requests, mean 268.8 ms, median 153.6 ms, p95 2373.6 ms, including graph loading, SQL history/context and the initial request. Admin evaluation reports matching time separately. Timing depends on load, cache and machine; no SLA or controlled speedup claim is made.

Public CRUD/authentication/source/session-ownership smoke checks passed (25); the confidence assertion accepts a bounded valid score instead of requiring every purpose-routed answer to equal 1. It does not inflate engine scores. Selected-category checks passed. App stop/start preserved pending conversation state, and repeating the import version left knowledge counts stable. Final target-machine evidence is recorded separately after deployment.

## Reproduction and remaining limits

See README.md, scripts/Download-Datasets.ps1, scripts/curate-datasets.mjs and scripts/Import-Purpose.ps1. New reviewed JSON needs a unique version and appropriate source rights. Only local JSON and dedicated SQL databases are used at runtime. Existing UI/branding/admin/ports remain unchanged.

- Authored semantic rubrics, not independent human grading.
- Final diagnostic/transfer runs are regression after general fixes; first-pass transfer evidence preserved.
- Native QA integrity checks are drawn from imports and are not independent accuracy tests.
- Native external datasets are English; core structured purpose answers are bilingual.
- Finite topic/purpose facts and conservative lexical QA retrieval; arbitrary reasoning and every paraphrase are unsupported.
- Some legacy requests intentionally clarify rather than returning a definition for an unsupported purpose.
- No OS reboot was performed; app restarts and SQL context persistence were tested.
- Per-topic purpose facts do not cover every possible scientific, causal or cross-topic relationship.
- A few legacy regression rows intentionally clarify or have new topic/purpose labels; failures are retained in the reports.
- GPA scales and finance formulas use explicit configurable assumptions rather than every institution’s/bank’s policy.
- The linear solver supports a single variable x; unsupported expressions clarify.


English exercise retrieval preserves the literal case and punctuation of supplied text/options: changing them can change the correct answer. Polite wrappers are normalized outside the exercise body; unsupported altered exercises clarify instead of reusing a potentially wrong answer.


## Completed second-PC delivery

Final code and the selected native QA/purpose knowledge were delivered to **D:\Chatbots\EducationChatbot** and built there with .NET 8: zero warnings/errors. The target passed 122/122 semantic diagnostic/user/transfer turns, 302/307 raw legacy-label checks, all 35 supported numeric checks, 25 public CRUD/security smoke checks, selected-category checks and the native/normalization/literal-context integrity checks. Full target results are in tests/remote-*-results.json and tests/purpose-deployment-results.json.

All 7857 original target records were retained. Every source question, answer, alternative, keyword, source and pre-existing history was found here. Structured topics, purpose facts, native IDs, rule definitions, synonym values and rule-intent bindings were compared by natural key and matched. Source/target SQL IDs and installation audit logs need not be byte-identical.

A full application stop/start retained the pending conversation and all six messages. Repeating the current import left questions, provenance records, purpose answers and import-version counts unchanged. Both target apps remained healthy after the SSH forwarding process closed. Their private connection settings were verified to use their dedicated local Windows-authenticated SQL instance; MDF/LDF files are under D:\Chatbots\Data. The SQL service is Running/Automatic. No original-PC connection, Node.js or internet is needed at runtime. Windows itself was not rebooted.

Source backups: %LOCALAPPDATA%\Chatbots\PurposeUpgrade-20261202. Target backups: D:\Chatbots\Data\before-purpose-20261202. Private credentials, backups, original downloads and real chat contents stay outside Git. Both GitHub repositories and installed code are synchronized; deployment-specific launch profiles and private secrets are preserved.
