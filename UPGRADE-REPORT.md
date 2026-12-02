# Comprehensive upgrade report — EducationChatbot

Verified on 2026-12-02 (Asia/Amman). Local URL: http://localhost:5101. Repository: https://github.com/omar-qudah/Education-Chatbot. Second-PC project: D:\Chatbots\EducationChatbot.

## Records and preservation

| Measure | Before | After |
|---|---:|---:|
| Intent records | 376 | 473 |
| Runtime canonical intents after alias grouping | — | 472 |
| Intents with both languages | — | 294 |
| Primary questions / answers | 573 / 573 | 770 / 770 |
| Alternative expression rows | 3566 | 4775 |
| Normalized unique questions + alternatives | 4139 | 5542 |
| English / Arabic unique expressions | 2021 / 2118 | 2682 / 2860 |
| Keywords | 682 | 859 |
| Sources | 66 | 100 |
| Rule rows / synonym rows | — | 280 / 346 |

Imported 197 new Q&A rows and 1209 alternatives. All 5847 original rows across categories, intents, keywords, questions, alternatives, responses, sources, sessions, histories and unanswered records were verified unchanged against a private pre-upgrade snapshot. Managed rule JSON, synonyms and bot settings were intentionally upgraded. Backups were taken before changes. Source/sense corrections were limited to newly introduced rows; no valid pre-upgrade Q&A was deleted. Legacy duplicate storage rows are retained for preservation, but matching/counting collapse normalized duplicates. Counts above are unique expressions, not repeated row totals.

## Data research and licensing

- [OpenStax textbooks](https://openstax.org/subjects): mathematics/statistics/biology retained; selected physics/chemistry/computer-science definitions and study guidance added. CC BY-NC-SA 4.0 where stated, with original attribution and marked Arabic adaptations.
- [SciQ / AllenAI](https://huggingface.co/datasets/allenai/sciq): 14 selected science exercises with reviewed explanations and Arabic versions; CC BY-NC 3.0. Distractors and questionable/unrelated examples were excluded; introductory seed/nucleus generalizations were qualified.
- [MDN](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license): CC BY-SA 2.5 or later, Mozilla contributors credited.
- [UW Registrar GPA reference](https://www.washington.edu/students/gencat/front/Grading_Sys.html), [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices), [British Council grammar](https://learnenglish.britishcouncil.org/free-resources/grammar/english-grammar-reference/present-continuous): linked primary references for original concise summaries; their articles are not redistributed.

Hugging Face, Kaggle, GitHub, official agencies and education sources were researched directly. The downloaded Kaggle Financial Q&A 10k file primarily contains dated company 10-K questions and was not imported as general financial education. FinGuide had no explicit repository content license in the inspected root. Sadeem Arabic QnA uses Wikipedia material whose upstream attribution/share-alike chain was not sufficiently verified for this import. FinQA-30K raw card access returned 401 and its synthetic grounding was not adequately verified. Rejected candidates were not published as data. Temporary 403/404 source links were replaced with verified topic references where available. All source URLs, attribution, license labels, retrieval hashes and inclusion decisions are in Data/advanced-knowledge.json and Data/comprehensive-provenance.json. Code licensing does not override dataset restrictions.

## Problems resolved

- Practical questions previously fell through to dictionary definitions. Purpose-specific guidance, comparison and example facets now route through explicit SQL-backed rules.
- Related context words could overpower a specific term (for example a data-structure or OOP qualifier). Inverse-frequency weights, scoped qualifiers and named-topic specificity resolve parent/child ambiguity.
- Canonical phrases could expand again through shorter aliases. Longest-phrase identity protection keeps canonical multiword concepts stable.
- Statistics frequency and wave frequency were conflated. They are separated, and an underspecified English frequency question asks for clarification.
- Currency grouping, word numbers, trailing punctuation, Arabic digits/diacritics, duration conversion and parameter boundaries caused calculation failures. Extraction is bounded and validates inputs without silently accepting malformed number fragments.
- Pending operations could interfere with new questions. New topics/cancel clear pending state; valid decision choices retain context. Completed calculation inputs support follow-up explanation/language changes.
- Regex recreation and an observed timeout caused cost or a server error. Bounded reusable patterns prefer linear matching where supported; a timeout safely clarifies instead of returning a guessed answer or HTTP 500.

## Dynamic calculations

arithmetic, percentages, mean, median, weighted average, earned/possible grades, GPA with configured 4/5/100-point scales and letter mappings, population/sample variance and standard deviation, statistical range, circle/rectangle geometry, and ax+b=c. Formulas, named slots, ranges, defaults, compounding frequencies, decision trees, bilingual prompts and GPA scales live in RuleDefinitions JSON. Weighted/grade/statistical operations use reusable deterministic functions. Arithmetic uses a closed parser: no eval, SQL execution, script execution or external AI. Rates are modeled with the stated annual nominal assumptions. Compounding supports annual, semiannual, quarterly, monthly, weekly and 365-period daily conventions; provide explicit periods when a contract uses another basis. Monthly saving totals assume zero starting balance; use the investment-growth model for a starting principal and contributions.

## Actual evaluation

| Set | Correct / turns | Accuracy |
|---|---:|---:|
| Before: unchanged production control, final comprehensive fixture | 218/307 | 71.01% |
| After: comprehensive regression | 307/307 | 100% |
| Additional challenge: first pass before challenge-based fixes | 66/70 | 94.29% |
| Additional challenge: final regression | 70/70 | 100% |
| Numeric/unit safety regression | 11/11 | 100% |

There are 352 distinct normalized test questions across 388 turns. All 65 supported calculation value checks passed. The comprehensive suite includes 29 explicit content-anchor checks and 6 parameter checks, plus intent, language, context, rejection and numeric checks. Full metrics include intent accuracy, in-domain coverage/correctness, fallback rate, incorrect accepted answer rate, context accuracy, calculation accuracy and latency. See tests/*-results.json and tests/upgrade-summary.json. 281/307 comprehensive turns were not stored verbatim after normalization. Natural canonical definition queries can overlap; fixtures are never read by the importer or matching engine.

These fixtures are agent-authored with user-supplied mandatory regressions, not independently human-graded. The first-pass challenge was separate from corpus construction; after its failures informed general fixes, final results are regression. Semantic anchors are deterministic partial checks, not a complete semantic grader. Scope/purpose annotations were corrected and the unchanged baseline was rerun with identical final expectations; punctuation-equivalent intent names are treated alike. No expected labels, answers or numbers are sent to the engine. No confidence scores were calibrated or inflated to represent factual certainty. The measured test result is not universal real-world accuracy.

Public API response-time sample: 18 sequential requests, mean 646.2 ms, median 612.0 ms, p95 1301.8 ms. This includes SQL graph loading, matching and history persistence; matching-only evaluation timings are separate. Environment/load affect results; no timing SLA is claimed.

## Architecture, import and running

ASP.NET Core 8 + EF Core + the existing dedicated SQL Server database. The original UI, branding, Arabic RTL/English LTR, administration, sources, session ownership and ports remain. RuleDefinitions, PhraseSynonyms, ConversationStates and KnowledgeImports extend the original relational schema. Each import version runs transactionally once. Existing Q&A is additive; administrator edits are not replaced by an ordinary import. Context is SQL-backed and isolated per owned session.

Run dotnet restore, dotnet build, dotnet run. For a new local SQL instance configure ConnectionStrings:Default and Admin:PasswordHash in User Secrets, never Git. scripts/Create-Database.sql creates only the named dedicated database if absent; the app initializes its schema. Prepare reviewed JSON with scripts/prepare-import.mjs, assign a new version and run scripts/Import-Knowledge.ps1 -File <reviewed.json>. Stop the active background app before rebuilding. A repeated version is a no-op. See README.md for exact test/run commands.

## Remaining limits

- Authored test sets; no independent human semantic grading or external blind benchmark.
- First-pass challenge results were preserved; the challenge was subsequently used for general fixes and final results are regression.
- Coverage is finite; specialist legacy intents may remain English-only.
- Grading scales are configurable examples, not universal university policies.
- Financial calculations are educational fixed-assumption models, not live data or personalized recommendations.
- Use explicit numeric fields and supported units; arbitrary natural-language number phrasing is not guaranteed.
- Mixed geometry units are rejected rather than silently combined; no FX conversion is performed.
- English-only specialist legacy intents remain; balanced expression counts do not mean every specialist definition is translated.
- Direct arithmetic accepts the documented closed syntax; arbitrary spoken fractions/scales or unsupported formula requests may need explicit numeric input.
- Formula assumptions do not reproduce every bank's fees, tax rules, day-count conventions or every institution's grading policy.
- Windows was not rebooted during verification; application stop/start and persistent SQL context are tested separately.


## Final delivery verification

Both localhost apps are running on the original PC and the second PC. Second-PC code was fetched from GitHub main and built with .NET 8 (zero warnings/errors). All 388 evaluation turns and 25 public API smoke checks passed there; see tests/deployment-results.json and tests/remote-*-results.json. Matching knowledge counts, rules, synonyms and settings were compared to source. All 5885 original target rows were retained, and every source knowledge/history row was found by natural key. Target-specific histories and installation audit logs remain distinct.

Application stop/start retained SQL conversation context on both PCs. Reapplying the same import version added no duplicate knowledge. SQL Server Express starts automatically; after signing in after a PC restart, run dotnet run from D:\Chatbots\EducationChatbot. If its background instance is running, stop it first with scripts\Stop-Local.ps1. No Node, original-PC connection, SSH or internet is needed at runtime. Windows itself was not rebooted during verification. The pre-upgrade target backups are under D:\Chatbots\Data\before-comprehensive-20261202. The project and SQL data remain on D:.

Actual private administrator passwords, connection settings and private key material were scanned against all public files before publishing. No private database backups or real conversation contents are included in Git.
