# NeurIPS 2026 Position Track Submission Metadata

## Core Metadata

**Track**
NeurIPS 2026 Position Paper Track

**Title**
Scaffolding is not Ascent: Two Axes of ML Progress and the Turing Jumps

**Short Position Summary**
ML progress moves along two structurally distinct axes — scaffolding (what a fixed deployed system can realize through prompting, tools, verifier loops, and agent workflows) and ascent (the production of a strictly stronger successor that internalizes previously external support). The two axes compound rather than substitute: ascent strictly enlarges what scaffolding can reach, and scaffolding reveals what later ascent can internalize (Proposition 4). Applied stage-by-stage, Turing's relativized 1939 jump theorem guarantees that every fixed deployed layer has a formally guaranteed outside, so the staircase has no structurally final layer. The two axes give an operational attribution lens — a reporting standard, falsifiable predictions, and named case archetypes — for capability evaluation, benchmark reporting, and safety reasoning.

**Abstract (plain text for submission form)**
This position paper argues that ML progress should be interpreted and reported along two structurally distinct axes: scaffolding and ascent. Scaffolding asks what a fixed deployed system can realize through prompting, tools, verifier loops, and agent workflows; ascent asks whether a later trained system has internalized support that previously had to remain external. Conflating these gains can lead to systematic misinterpretation: benchmark improvements extracted from a fixed deployment and capabilities native to a successor system carry different evidential force. To make the distinction precise, the paper uses Turing-style relative computation as an idealized comparison model: a deployed system is treated as a fixed callable resource, and scaffolds are procedures that run relative to it. The formal consequence is a staircase: scaffolding over A_0 remains within the layer C(A_0); ascent replaces A_0 with a strictly stronger successor A_1, inducing a strictly larger layer C(A_1) that subsequent scaffolding can then exercise (Proposition 3), so the two axes compound rather than substitute (Proposition 4); applying Turing's relativized 1939 jump theorem stage-by-stage, every fixed deployed layer has a formally guaranteed outside, so the staircase has no structurally final layer. The result is both a structural account of ML progress and a working attribution lens — a reporting standard, falsifiable predictions, and named case archetypes — with consequences for capability evaluation, safety reasoning, and benchmark reporting.

**Keywords**
position paper, capability evaluation, attribution, scaffolding, capability internalization, test-time compute, training-time scaling, agentic workflows, computability theory, Turing jump, oracle progression, compounding progress, safety evaluation, benchmark reporting

**Methodology (short)**
Theoretical analysis; structural conceptual argument grounded in classical computability theory.

**Methodology (expanded)**
This paper uses formal theoretical analysis and theorem-backed conceptual argument. It applies classical computability theory (Turing degrees, principal ideals, the relativized 1939 jump theorem) to distinguish within-layer scaffolding, layer-wise reachability under a fixed deployed system, and successor-stage capability internalization, then uses that framework as an attribution lens for ML capability evaluation, benchmark reporting, and safety reasoning. The single substantive use of classical computability theory is the jump theorem, which makes the trajectory-level prediction (the staircase has no structurally final layer) unconditional rather than per-stage; the remaining propositions reorganize per-stage classical facts (Turing reducibility, principal ideals) along an empirically given chain of deployed systems, so the formal backbone is in service of the position rather than a stand-alone technical contribution.

## Track-Fit Rationale

This submission is best suited to the NeurIPS 2026 Position Paper Track because its primary contribution is a contestable, field-facing thesis about how ML should report progress, not a new empirical result, algorithm, dataset, or theorem in computability theory. The paper takes a clear, normative position: progress should be interpreted and reported along two structurally distinct axes — scaffolding (what a fixed deployed system can realize) and ascent (the production of a strictly stronger successor that has internalized previously external support) — and conflating them systematically mis-attributes capability in benchmark reporting, capability forecasting, and safety reasoning.

The formal backbone (Theorem 1, Propositions 1–4) is in service of that position. The propositions reorganize classical computability theory — Turing degrees, principal ideals, the relativized 1939 jump theorem — for ML attribution; they introduce no new theorems in computability theory and no new algorithms. The single substantive classical input is the relativized jump theorem, which makes Proposition 4's trajectory-level claim — that every fixed deployed layer has a formally guaranteed outside, so the staircase has no structurally final layer — unconditional in the stage rather than a per-stage iteration. This load-bearing role of the jump theorem is also the paper's reframing contribution: the most cited limitative result of twentieth-century computing reappears, in its 1939 relativized form, as the engine of the framework's perpetuity claim rather than as its limit.

This fits the Position Track on multiple counts. The thesis is contestable and named in the title ("Scaffolding is not Ascent"), in the bold "Central position" box on page 1, and in the abstract's opening sentence. Section 5 ("Counterarguments") engages five named opposing views in the main body rather than the appendix. The paper closes with three falsifiable reporting predictions (distillation parity, transfer asymmetry, inference ceiling) and a minimal reporting standard, plus named case archetypes (DeepSeek-R1, AlphaGeometry → AlphaGeometry2, SWE-bench coding agents, Claude Code in Appendix A). A Main-track submission would correctly be rejected for lacking a new technical result; a Datasets & Benchmarks submission has no relevant artefact. The 2026 broadening of the Position Track to admit more technical topics (per the March 30 NeurIPS blog) is directly aligned with this paper's mode of argument: a rigorous structural claim built from classical material in the service of a contemporary reporting debate.

## AI-Use Disclosure

AI tools were used only in a limited assistive role during revision, including wording suggestions, structural feedback, and copy-editing help. The core ideas, technical claims, argument, and final decisions about content and wording were made by the author. The final paper is substantially human-written, and AI tools were not used to originate the paper's central thesis or replace the author's scientific judgment.

## Submission Portal Notes

**PDF filename**
`main.pdf` (anonymized, from `neurips2026_position/submission/main.pdf`)

**Page-limit status**
Within the NeurIPS 2026 Position Track limit. Main body (Sections 1–7) sits within pages 1–9. References, appendices, and the NeurIPS Paper Checklist follow on pages 9–14: references span pages 9–11, Appendix A (Claude Code case study) and Appendix B (conceptual dictionary table) span pages 11–12, and the NeurIPS Paper Checklist runs on pages 12–14. The 2026 CFP allows main body up to 9 pages with references, appendices, and checklist counted separately.

**Anonymous PDF status**
The manuscript PDF is anonymized (`\author{Anonymous Author(s)}`).

**Paper title requirement**
Satisfied. The title states the position ("Scaffolding is not Ascent") and signals the formal backbone ("the Turing Jumps").

## Author Metadata To Enter In OpenReview

**Authors**
Chien-Ping Lu

**Affiliation**
Fill manually

**Email**
Fill manually

**OpenReview profiles**
Fill manually

**Author order**
Single-author submission unless changed manually before submission

## Final Paste Checklist

- Paste title
- Paste abstract (plain-text version above)
- Paste keywords
- Paste track-fit rationale
- Paste short position summary if a separate field requests it
- Paste AI-use disclosure if requested by the form
- Upload anonymized `main.pdf` (from `submission/main.pdf`)
- Enter all authors in OpenReview before the submission deadline (May 6, 2026 AOE)
