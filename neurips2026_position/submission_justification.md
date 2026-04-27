# NeurIPS 2026 Position Paper Track — Track Suitability Statement

This file holds the short statement OpenReview will request when submitting to the
Position Paper Track ("explain why their submission is best suited to the position
paper track and not another"). The 2026 CFP requires this; the goal is a few
sentences, not an essay. Two drafts below: a tight one for the form, and a longer
backup if the field allows more.

---

## Short version (recommended for the form, ~120 words)

This paper takes a normative position on attribution in machine learning: progress
should be reported along two structurally distinct axes—**scaffolding** (what a
fixed deployed system can do) and **ascent** (the production of a strictly stronger
successor system). The paper argues that conflating these axes systematically
mis-attributes capability, and proposes a reporting standard that keeps them
separate. The supporting propositions reorganise classical computability theory
(Turing degrees, principal ideals, the relativized 1939 jump theorem) for ML; they
do not introduce new theorems in computability theory or new algorithms. As a Main-track
submission it would lack the new technical contribution that track requires; as a
Datasets & Benchmarks submission it has no benchmark or dataset. The contribution
is a framework, an attribution lens, falsifiable reporting predictions, and explicit
engagement with three named opposing views.

---

## Longer version (if the form allows more, ~280 words)

This is a position paper in the strict sense the 2026 CFP describes: it argues for a
viewpoint about what should be done, namely that the ML community should report
progress along two structurally distinct axes—**scaffolding** (within-layer activity
over a fixed deployed system, $X \leq_T A_0$) and **ascent** (the production of a
strictly stronger successor, $A_0 <_T A_1$)—rather than collapsing them into a single
"capability" trend. The thesis is summarised in less than three sentences in the
abstract and the bold "Central position" box on page 1, the title states the
position ("Scaffolding is not Ascent: Two Axes of ML Progress and the Turing
Jumps"), Section 5 ("Counterarguments") engages three
named opposing views in the main body rather than the appendix, and the paper
closes with falsifiable reporting predictions.

The formal backbone (Theorem 1, Propositions 1–4) is in service of the position, not
a stand-alone technical contribution. The propositions reorganise classical
computability-theoretic results—Turing degrees, principal ideals, and the relativized
1939 jump theorem—for ML attribution. There is no new theorem in computability theory,
no new algorithm, no benchmark, no model, and no dataset. A Main-track submission
would correctly be rejected for lacking a new technical result; a Datasets &
Benchmarks submission has no relevant artefact.

The contribution is therefore exactly what the position track exists for: a
well-argued position on a contemporary debate, supported by a rigorous structural
argument, with explicit engagement of opposing views and falsifiable consequences
for capability evaluation, benchmark reporting, and frontier safety reasoning. The
2026 broadening of the track to admit more technical topics (per the March 30
NeurIPS blog) is directly aligned with this paper's mode of argument.

---

## Notes for the author at submission time

- The position statement must be in the abstract; verify the abstract still opens
  "This position paper argues that..." (currently line 46 of `main.tex`).
- The position must be in bold in the introduction; the bold "Central position"
  box (currently line 52 of `main.tex`) satisfies this.
- The Counterarguments section must be in the main body, not in an appendix
  (currently §5; satisfied).
- File ordering in the PDF (per 2026 Main Track Handbook): content → references
  → appendices → checklist (currently satisfied: pages 1–9 content, 9–11 refs,
  11–12 appendices, 12–14 checklist; total 14 pages after Table 1 moved to
  Appendix B).
- The NeurIPS Paper Checklist is mandatory; missing it = desk reject. (Currently
  drafted at the end of `main.tex`. Re-verify against the official 2026 checklist
  in the released style files when those are posted; the current draft is
  faithful to the 2025 checklist, which is the latest published version.)
- Submission deadline: full paper + supplementary, May 6, 2026 AOE (per 2026 CFP).
- Track-specific link: <https://neurips.cc/Conferences/2026/CallForPositionPapers>.
