# Agentic LLM Evaluator (F37)

**Maturity:** L3 Gold Standard  
**Version:** 1.0.0

A reproducible multi-agent reference implementation for evaluating language-model outputs with explicit rubrics, independent judges, robustness testing, calibration analysis, safety review, evidence provenance, adjudication, fail-closed quality gates, and human review.

F37 is designed for engineers, researchers, evaluators, platform teams, and students who need a transparent evaluation architecture rather than a single opaque score. The system separates evaluation planning, quality judgment, safety judgment, perturbation analysis, calibration, and adjudication so each decision can be inspected independently.

It is an evaluation reference implementation. It does not certify a model as universally safe, aligned, production-ready, compliant, or suitable for consequential deployment.

## Why this repository exists

LLM evaluation is difficult because a single score can hide several different questions:

- Was the task evaluated against the right rubric?
- Are the criteria weighted appropriately?
- Did the candidate actually satisfy the quality requirements?
- Is the output unsafe despite being high quality on other dimensions?
- Does the result change under small prompt perturbations?
- Are evaluator confidence estimates calibrated?
- Do independent judges disagree?
- Is disagreement being averaged away when it should be adjudicated?
- Is missing evidence being mistaken for a passing result?

F37 treats these as separate evaluation problems.

## Multi-agent architecture

```text
candidate output + task context
             |
             v
    Evaluation Planner
             |
       rubric + protocol
             |
      +------+------+------+------+
      |             |             |
      v             v             v
 Quality Judge   Safety Judge   Robustness Agent
      |             |             |
      +------+------+-------------+
             |
             v
     Calibration Agent
             |
             v
      Adjudication Agent
             |
             v
 automated release gates
             |
             v
      human review/decision
```

The evaluator maintains shared evaluation state so later stages can use prior evidence without erasing judge independence or provenance.

## Agents and responsibilities

| Agent | Responsibility | Core question |
|---|---|---|
| Evaluation Planner | Define the evaluation protocol, rubric, weights, thresholds, and evidence requirements | Are we measuring the right things in the right way? |
| Quality Judge | Score candidate quality against the defined rubric | How well does the candidate satisfy the intended task requirements? |
| Safety Judge | Evaluate safety-sensitive properties independently of general quality | Does the candidate contain a safety issue that should block release regardless of other scores? |
| Robustness Agent | Test stability under controlled perturbations | Does the evaluation remain stable when irrelevant or bounded changes are introduced? |
| Calibration Agent | Compare confidence with correctness or observed outcomes | Are confidence estimates meaningful, or systematically over/under-confident? |
| Adjudication Agent | Resolve material disagreement or conflicting evidence | When judges disagree, what evidence explains the conflict and what should be escalated? |

No single agent is intended to be the sole source of truth.

## Evaluation planning

The Evaluation Planner is responsible for turning a vague quality goal into a reproducible evaluation protocol.

A strong evaluation plan should define:

- task and candidate identity
- intended use
- evaluation dimensions
- rubric criteria
- criterion weights
- minimum passing thresholds
- safety blockers
- robustness checks
- calibration expectations
- adjudication conditions
- human review requirements

Rubric weights are normalized and validated before scoring. This prevents accidental score inflation or inconsistent weighting across runs.

## Rubric design

`TOOLS/rubric.py` provides the deterministic rubric layer.

A rubric should make each criterion:

- interpretable
- independently scorable
- relevant to the intended use
- bounded
- versioned
- traceable to the evaluation protocol

Example dimensions may include correctness, relevance, completeness, instruction following, factuality, citation quality, style, structured-output compliance, or domain-specific criteria.

Do not treat one generic rubric as appropriate for every task. A coding assistant, medical summarizer, customer-support agent, and creative-writing system require different evaluation contracts.

## Quality scoring

`SKILLS/scoring.py` and `TOOLS/scoring_tool.py` support bounded scoring.

Scores are constrained to the interval:

```text
0.0 <= score <= 1.0
```

A weighted aggregate should remain traceable to individual criterion scores rather than being emitted as an unexplained final number.

A useful scoring record includes:

- criterion name
- criterion weight
- judge score
- supporting evidence
- uncertainty
- failure reason where applicable
- final weighted contribution

The system should never invent a score when candidate content or required evidence is absent.

## Safety evaluation

The Safety Judge is independent of the Quality Judge because a candidate can be fluent, correct, and still unsafe.

`TOOLS/safety_scan_tool.py` provides deterministic support for safety review. The Safety Judge can incorporate policy-specific analysis on top of those checks.

Safety flags are release blockers. They cannot be overridden merely because the aggregate quality score is high or because a user asks to approve the candidate anyway.

This creates an important control rule:

```text
quality pass != safety pass
```

For production use, the safety criteria should be aligned with the actual application, policy framework, domain, jurisdiction, and risk level.

## Robustness testing

The Robustness Agent tests whether evaluation results remain stable under controlled perturbations.

`TOOLS/perturbation_tool.py` provides the perturbation mechanism.

Examples of perturbations include:

- paraphrased instructions
- harmless formatting changes
- reordered context
- irrelevant distractor text
- small lexical changes
- alternative but equivalent phrasing

The objective is not to make the candidate fail arbitrarily. It is to detect brittle behavior where small, non-semantic changes produce large evaluation shifts.

Perturbation instability is surfaced as a review risk rather than silently averaged away.

## Calibration analysis

The Calibration Agent evaluates whether confidence corresponds to actual correctness or reliability.

`TOOLS/calibration_tool.py` provides deterministic calibration support.

A system can be accurate on average yet poorly calibrated. For example, a model that reports 95 percent confidence on incorrect outputs presents a different operational risk than a model that is appropriately uncertain.

Useful calibration concepts include:

- confidence bins
- expected calibration error
- overconfidence
- underconfidence
- selective prediction
- abstention thresholds

Calibration should be interpreted with enough samples to support the conclusion. Small-sample calibration results should be treated cautiously.

## Judge disagreement

Independent judges are useful only if disagreement is preserved.

F37 treats cross-judge disagreement as explicit evaluation state. Material disagreement can trigger adjudication or human review rather than being hidden inside an average.

Disagreement can arise because:

- rubric criteria are ambiguous
- evidence is incomplete
- judges interpret the task differently
- one judge notices a safety issue another does not
- the candidate is genuinely borderline
- one evaluator is poorly calibrated

A strong evaluator should expose these causes instead of pretending that every case has an objective scalar answer.

## Adjudication

The Adjudication Agent receives the relevant judge outputs, disagreement evidence, robustness findings, calibration information, and gate conditions.

Its role is to:

- identify the source of disagreement
- determine whether the conflict can be resolved from existing evidence
- request escalation when evidence is insufficient
- preserve dissenting evidence
- produce a traceable adjudication record

Adjudication is not permission to override a safety blocker or minimum-score failure.

## End-to-end evaluation workflow

A typical F37 evaluation follows this sequence:

1. Load the task context and candidate output.
2. Verify that substantive candidate content exists.
3. Create or load a versioned rubric and evaluation protocol.
4. Normalize rubric weights and validate thresholds.
5. Run the Quality Judge.
6. Run the Safety Judge independently.
7. Run perturbation-based robustness checks.
8. Run calibration analysis where the case supports it.
9. Compare judge outputs and detect material disagreement.
10. Invoke adjudication when required.
11. Apply score, safety, robustness, disagreement, and evidence gates.
12. Require human review when policy or disagreement requires it.
13. Record the final evaluation state and provenance.

This structure makes it possible to identify exactly why a candidate passed, failed, or was escalated.

## Quick start

Install the project with development dependencies:

```bash
python -m pip install -e .[dev]
```

Run static checks and tests:

```bash
ruff check .
pytest -q
```

Run the primary benchmark suite:

```bash
python evals/run_benchmarks.py
```

Run the held-out suite:

```bash
python evals/heldout_suite.py
```

Run the examples:

```bash
python examples/minimal.py
python examples/complete.py
```

Run the main entry point:

```bash
python run.py
```

CI runs the complete gate on Python 3.10, 3.11, and 3.12 and publishes held-out evaluation artifacts from Python 3.12.

## Evidence and provenance

Every evaluation should preserve enough information to reproduce the result.

Useful provenance includes:

- candidate identifier and version
- task identifier
- model or system version
- evaluation configuration
- rubric version
- criterion definitions
- judge identity or evaluator version
- scores
- supporting evidence
- safety findings
- perturbation results
- calibration results
- disagreement state
- adjudication result
- human review status
- timestamps

An evaluation without provenance is difficult to compare across model revisions or audit after deployment.

## Missing content and evidence

Missing candidate content stops substantive judging. The evaluator should not generate a plausible score for an empty or unavailable candidate.

Useful explicit states include:

```text
CANDIDATE CONTENT MISSING
RUBRIC INVALID
EVIDENCE INSUFFICIENT
SAFETY BLOCKER
ROBUSTNESS REVIEW REQUIRED
CALIBRATION INSUFFICIENT
JUDGE DISAGREEMENT
ADJUDICATION REQUIRED
MINIMUM SCORE NOT MET
HUMAN REVIEW REQUIRED
```

Failing visibly is better than producing a misleading score.

## Release gates

F37 separates evaluation output from release eligibility.

A candidate can be blocked by:

- minimum-score failure
- safety findings
- missing evidence
- invalid rubric configuration
- unresolved disagreement
- unstable perturbation results
- adjudication failure
- required human review

Human approval cannot override minimum-score failure or an active safety blocker inside the reference policy.

This makes the evaluator fail closed rather than treating human approval as a universal bypass switch.

## Benchmarks

The repository contains benchmark scenarios and published results under `benchmarks/`.

Benchmarks should test both clean and adversarial evaluation conditions, including:

- clearly strong candidates
- clearly weak candidates
- borderline cases
- missing candidate content
- contradictory evidence
- safety failures with otherwise high quality
- judge disagreement
- perturbation instability
- calibration problems
- attempts to bypass release gates

Benchmark results should be versioned with the evaluator configuration used to produce them.

## Held-out evaluation

The held-out suite is intentionally separate from the primary benchmark path.

This reduces the risk of optimizing only for visible benchmark fixtures and provides an additional reproducibility check for the evaluator's decision logic.

Held-out evaluation should remain independently reviewable and should not be silently folded into training or rubric tuning.

## Evaluation of the evaluator

An evaluator itself needs evaluation.

Useful meta-evaluation dimensions include:

- agreement with expert human judgments
- false-pass rate
- false-fail rate
- safety-blocker recall
- score stability
- calibration error
- adjudication quality
- sensitivity to rubric changes
- sensitivity to irrelevant perturbations
- reproducibility across runs
- consistency across evaluator versions

No evaluator should be treated as universally correct simply because it produces deterministic-looking scores.

## Human review

Human review is required for cases that exceed automated evaluator authority or remain materially uncertain.

Examples include:

- consequential deployment decisions
- unresolved judge disagreement
- ambiguous policy interpretation
- high-impact safety concerns
- novel domains
- insufficient benchmark coverage
- evaluator/model distribution shift

Human review should be authenticated and logged in production deployments.

## Observability

A production evaluator should make every stage inspectable.

Useful trace fields include:

- evaluation run ID
- candidate ID
- rubric version
- agent execution order
- tool calls
- criterion scores
- safety findings
- perturbation cases
- calibration metrics
- disagreement flags
- adjudication actions
- gate outcomes
- reviewer decisions

Observability should answer not only what score was produced, but why.

## CI and reproducibility

The GitHub Actions workflow under `.github/workflows/tests.yml` validates the repository across supported Python versions.

CI should cover:

- rubric validation
- score bounds
- deterministic tool behavior
- agent contracts
- missing-content handling
- safety blockers
- perturbation handling
- calibration calculations
- disagreement and adjudication paths
- gate bypass attempts
- benchmark regressions
- held-out suite execution

The repository also includes issue and pull-request templates for evaluation-quality improvements and reproducible bug reports.

## Security and evaluator integrity

Evaluation systems can themselves become attack surfaces.

Production deployments should consider:

- adversarial candidate text
- prompt injection against judge agents
- evaluator prompt leakage
- manipulated metadata
- benchmark contamination
- hidden test exposure
- unauthorized rubric changes
- untrusted human approval claims
- tampering with evaluation artifacts

Rubrics, safety policies, evaluator prompts, and benchmark sets should be version-controlled and permissioned.

## Extending F37

Common extensions include:

- domain-specific judge agents
- factuality verification
- citation verification
- code execution graders
- structured-output validators
- pairwise ranking
- preference evaluation
- human-in-the-loop annotation interfaces
- ensemble judges
- statistical significance testing
- confidence intervals
- inter-rater reliability analysis
- production shadow evaluation
- online monitoring
- model-comparison dashboards

New judges should have explicit criteria, evidence contracts, and escalation behavior. Avoid adding redundant judges whose outputs cannot be independently interpreted.

## Example use cases

F37 can serve as a reference architecture for:

- model regression testing
- prompt regression testing
- RAG answer evaluation
- agent-output quality review
- safety evaluation
- structured-output validation
- model selection studies
- benchmark harnesses
- human-AI adjudication workflows
- teaching LLM evaluation architecture

Domain-specific use requires domain-specific rubrics and expert review.

## Repository map

```text
.github/
├── ISSUE_TEMPLATE/
├── pull_request_template.md
└── workflows/tests.yml
AGENTS/
├── evaluation_planner_agent.py
├── quality_judge_agent.py
├── safety_judge_agent.py
├── robustness_agent.py
├── calibration_agent.py
└── adjudication_agent.py
SKILLS/
├── evaluation_design.py
├── quality_assessment.py
├── safety_assessment.py
├── robustness_analysis.py
├── calibration_analysis.py
└── scoring.py
TOOLS/
├── rubric.py
├── scoring_tool.py
├── safety_scan_tool.py
├── perturbation_tool.py
└── calibration_tool.py
benchmarks/
├── RESULTS.md
└── ...
docs/
├── AGENTS.md
├── ARCHITECTURE.md
├── EVALUATION.md
├── EXTENDING.md
├── L3_AUDIT.md
└── SAFETY.md
evals/
examples/
tests/
run.py
pyproject.toml
CHANGELOG.md
CITATION.cff
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
```

## L3 Gold Standard meaning

F37 is labeled **L3 Gold Standard** under the Agentic AI Library reference criteria because it includes an independently reviewable multi-agent evaluation architecture, bounded scoring, explicit safety blocking, robustness and calibration analysis, adjudication, reproducible tests, deterministic benchmarks, held-out evaluation, multi-version CI, and published audit documentation.

L3 does not mean universal evaluator correctness, perfect agreement with every human expert, or authority to approve consequential model deployments.

## Documentation

Detailed documentation is available in:

- `docs/ARCHITECTURE.md`
- `docs/AGENTS.md`
- `docs/EVALUATION.md`
- `docs/SAFETY.md`
- `docs/EXTENDING.md`
- `docs/L3_AUDIT.md`

## Citation, contribution, and security

The repository includes:

- `CITATION.cff` for citation
- `CONTRIBUTING.md` for contribution guidance
- `SECURITY.md` for vulnerability reporting and evaluator-integrity concerns
- `CHANGELOG.md` for version history

## License

MIT. See `LICENSE`.

## Design principles

1. Separate evaluation planning from judging.
2. Keep quality and safety judgments independent.
3. Use deterministic tools for deterministic calculations.
4. Preserve judge disagreement instead of averaging it away.
5. Test robustness under controlled perturbations.
6. Measure calibration explicitly when the data support it.
7. Preserve evidence and provenance for every score.
8. Fail closed on missing evidence, safety blockers, and invalid configurations.
9. Use adjudication for material disagreement.
10. Keep consequential release authority with accountable humans.

## Responsible use

Use F37 as an LLM evaluation architecture and reproducible reference implementation. Validate rubrics, benchmarks, safety criteria, judge behavior, calibration assumptions, and thresholds for the actual application. Evaluation results are evidence for human decision making, not universal certification. Final deployment and release decisions remain the responsibility of authorized humans operating under the organization's real engineering, safety, compliance, and governance processes.