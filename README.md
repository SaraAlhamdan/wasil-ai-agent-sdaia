# Wasil — AI Agent

**Sara Alhamdan**  
SDAIA Academy | AE-203 — Building AI Agent Systems

Wasil is a bilingual public-transport assistant for the fictional Darb authority. It extracts structured complaints, checks trip status, creates simulated tickets, and answers policy questions using verified citations or abstention.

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

| Day | Focus |
|---|---|
| 1 | Prompt engineering and reliability |
| 2 | Structured outputs, tools and workflows |
| 3 | Retrieval, citations and abstention |
| 4 | Evaluation, safety and API testing |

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

The [cumulative notebook](Wasil_AI_Agent.ipynb) currently contains the published Days 1–3. Day 4 and the final service archive were completed and evaluated locally.

The separately generated `Wasil_Day4.zip` contains the settings, service, runtime, evaluation data, tests and evidence, including `runs.jsonl`.

To reproduce the final service after extracting the archive:

```bash
python -m pip install -r requirements.txt
python -m pytest -q verify_service.py
python evaluate.py
python student_service.py
```

## Limitations

- Results reflect a scripted simulator, not a live language model.
- The assistant is limited to the synthetic transit corpus.
- Retrieval may select an irrelevant passage; citation validity alone does not guarantee correctness.
- Pattern-based safety may mask harmless content.
- Tickets are simulated in memory.

## Acknowledgments

@SDAIAAcademy
