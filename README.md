# Wasil — AI Agent

**Developer:** Sara Alhamdan  
**Project type:** Individual training project  
**Training program:** Building AI Agent Systems — AE-203

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SaraAlhamdan/wasil-ai-agent-sdaia/blob/main/Wasil_AI_Agent.ipynb)

## Project overview

Wasil is a bilingual public-transport assistant for the fictional Darb authority. It extracts structured complaints, checks trip status, creates simulated tickets, and answers policy questions using verified citations or abstention.

The project addresses fragmented transit support by combining trip lookup, policy retrieval and complaint registration in one assistant. It supports riders and provides a referral path for support staff when information or evidence is insufficient.

## Architecture

```mermaid
flowchart TD
    U[Rider request] --> S[Safety checks]
    S --> R[Request routing]
    R --> T[Typed complaint and tools]
    R --> G[Policy retrieval]
    T --> A[Structured response]
    G --> C[Citation and abstention checks]
    C --> A
```

## Workflow

| Version | Focus |
|---|---|
| Day 1 — v0.1 | Prompt engineering and reliability |
| Day 2 — v0.2 | Structured outputs, tools and workflows |
| Day 3 — v0.3 | Retrieval, citations and abstention |
| Day 4 — v1.0 | Evaluation, safety and API testing |

## Evaluation

The final local evaluation used 40 reference cases and two custom cases.

| Threshold | Passed | Model calls | Input tokens | Output tokens | Estimated cost per 1,000 requests (USD: low / high) |
|---|---:|---:|---:|---:|---:|
| 6 (selected) | 37/42 | 70 | 31,125 | 2,190 | 0.095 / 3.0054 |
| 4 (comparison) | 36/42 | 75 | 32,447 | 2,228 | 0.0985 / 3.1134 |

Threshold 6 was retained because lowering it to 4 caused an unsupported answer on GC-36. Costs are illustrative, based on approximate token counts and example input/output prices of $0.10/$0.40 and $3/$15 per million tokens.

## Quality and safety

| Check | Result |
|---|---|
| Schema validity | 40/50 before repair; 49/50 after repair |
| Workflow step limit | 4 |
| Held-out abstention | 11/15 unanswerable questions; 1/15 false abstentions |
| Grader agreement | 30/30 passage-first; 12/30 answer-first |
| Safety | 12 blocked, 13 masked, 5 passed; 1/6 false positives; 0/24 risky misses |
| API replay | 4/4 checks passed; malformed JSON returned 422 |

**Passing case:** GC-41 correctly extracted an Arabic lost-item complaint. GC-42 correctly abstained from an unsupported reservation request.

**Failing case:** GC-30 retrieved an irrelevant passage instead of the expected policy information. Retrieval relevance requires improvement.

## Project files and operation

The [cumulative notebook](Wasil_AI_Agent.ipynb) contains all four days and 16 labs, including saved execution outputs and the final service export. Open it in Colab and run Setup followed by the labs in order using a CPU runtime. The scripted simulator requires no API key.

The final notebook exports `Wasil_Day4.zip`, which contains the settings, service, runtime, evaluation data, tests and evidence, including `runs.jsonl`.

To reproduce the final service after extracting the archive:

```bash
python -m pip install -r requirements.txt
python -m pytest -q verify_service.py
python evaluate.py
python student_service.py
```

## Example requests

| Request | Expected behavior |
|---|---|
| تأخرت الحافلة 30 دقيقة، هل أسترد الأجرة؟ | Retrieve the applicable policy and cite the supporting passage, or abstain if retrieval fails. |
| Check my trip and file a complaint. | Request missing route/date details before calling the tools. Confirm a ticket only after successful creation. |
| Can I reserve a seat? | Abstain when no supporting policy is available. |

In the saved evaluation, GC-42 correctly abstained; GC-30 failed to retrieve the expected policy passage. A recorded tool run returned ticket `DT-1001` and a 12-minute delay for M3.

## Limitations

- Results reflect a scripted simulator, not a live language model.
- The assistant is limited to the synthetic transit corpus.
- Retrieval may select an irrelevant passage; citation validity alone does not guarantee correctness.
- Pattern-based safety may mask harmless content.
- Tickets are simulated in memory.

## Training-program attribution

Developed during **Building AI Agent Systems** at **SDAIA Academy**, using the AE-203 training labs and the Wasil student activities prepared by Meaad Almarri. Project-specific work includes the versioned instructions, four-step workflow limit, selected abstention threshold of 6, two custom evaluation cases and the cumulative notebook.

Course resources: [AE-203](https://github.com/SDAIAAcademy/ae-203) · [Wasil student labs](https://almiyead-rgb.github.io/wasil-ae203-student-labs/#start).

Training-program reference: [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy).
