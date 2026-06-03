# NeurIPS Position Paper AI-Use Provenance

This repository is a filtered public provenance copy for the NeurIPS 2026
Position Paper Track appeal concerning:

**Scaffolding is not Ascent: Two Axes of ML Progress and the Turing Jumps**

The original workspace was filtered to retain manuscript-version evidence only:
older arXiv snapshots, the theorem-heavy pre-position manuscript, the
NeurIPS-position submission source/PDF, and related metadata. Non-manuscript
workspace material such as hidden editor rules, tool prototypes, slides, review
notes, social posts, and archive zip packages was intentionally excluded.

Because this is a filtered Git history, commit hashes differ from the original
private workspace. The author and committer dates are preserved. The table below
maps the original commit hashes to the filtered hashes used in this repository.

## Required Checkpoints

| Role | Filtered commit | Original commit | Date | Evidence |
| --- | --- | --- | --- | --- |
| Pre-AI substantive checkpoint | `d00a8791fe1558a568d571d824215afe4f80b8db` | `8c0edb31f88b97da1dd0282aec1ddca86a904de2` | 2026-04-13 09:01 +0800 | [`main.tex`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/d00a8791fe1558a568d571d824215afe4f80b8db/main.tex), [`main.pdf`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/d00a8791fe1558a568d571d824215afe4f80b8db/main.pdf) |
| Candidate post-AI checkpoint | `f5a9e3a60cb40659dfd3824ef08923afa8eaeeb3` | `8d065acbaf0b6854a092e86fcc1f3a7894947606` | 2026-04-16 10:33 +0800 | [`main.tex`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/f5a9e3a60cb40659dfd3824ef08923afa8eaeeb3/neurips2026_position/submission/main.tex), [`main.pdf`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/f5a9e3a60cb40659dfd3824ef08923afa8eaeeb3/neurips2026_position/submission/main.pdf) |
| Final submitted source/PDF | `53ac54e0efce1f0e52348a95eb4ca66c3d9a106d` | `9096f3845eb5b3434c8e446a6cb5492c9cb0d26e` | 2026-05-05 09:03 +0800 | [`main.tex`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/53ac54e0efce1f0e52348a95eb4ca66c3d9a106d/neurips2026_position/submission/main.tex), [`main.pdf`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/53ac54e0efce1f0e52348a95eb4ca66c3d9a106d/neurips2026_position/submission/main.pdf) |

## Compare Links

- Pre-AI to candidate post-AI:
  https://github.com/chienpinglu/neurips-position-ai-use-provenance/compare/d00a8791fe1558a568d571d824215afe4f80b8db...f5a9e3a60cb40659dfd3824ef08923afa8eaeeb3
- Candidate post-AI to final submitted version:
  https://github.com/chienpinglu/neurips-position-ai-use-provenance/compare/f5a9e3a60cb40659dfd3824ef08923afa8eaeeb3...53ac54e0efce1f0e52348a95eb4ca66c3d9a106d
- Pre-AI to final submitted version:
  https://github.com/chienpinglu/neurips-position-ai-use-provenance/compare/d00a8791fe1558a568d571d824215afe4f80b8db...53ac54e0efce1f0e52348a95eb4ca66c3d9a106d

## What Was Already Present Before The Position-Track Rewrite

The pre-AI checkpoint `d00a879` is a theorem-heavy manuscript titled:

**Iteration Is Not Ascent: Inference, Internalization, and the Turing Jump**

It already contains the substantive formal core later used in position-paper form:

- oracle computability and Turing reducibility;
- the computational layer `C(A) = {B : B <=_T A}`;
- finite internal revision and finite inference-time composition remaining inside
  `C(A)`;
- stabilized revision governed by the jump `A'` via the relativized limit lemma;
- local closure versus jump escape;
- finite internal self-modification is degree-bounded;
- finite internal iteration does not realize ascent;
- stable revision corresponds to the jump;
- two-level nested stable revision corresponds to the second jump;
- settled deployed systems, external guidance resources, and capability
  internalization;
- the proposition that capability internalization of externally essential
  guidance forces ascent to a strictly stronger relative level.

The later NeurIPS submission changes the presentation, framing, title, examples,
and position-track argument. This is not offered as evidence that the older
manuscripts were already the submitted position paper under another title.
Rather, the older checkpoints show that the core technical apparatus and proof
structure existed before the position-track rewrite.

## Supporting Manuscript Provenance

The filtered history also preserves earlier and parallel manuscript snapshots:

| Filtered commit | Original commit | Date | Snapshot |
| --- | --- | --- | --- |
| `72d905b2112164d823a1f00bca594610ec2dfb92` | `436b622e7b8a8acb5d493f65b9e23354d9c870f6` | 2026-03-30 | [`arxiv2/what_is_intelligence.tex`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/72d905b2112164d823a1f00bca594610ec2dfb92/arxiv2/what_is_intelligence.tex), titled **What Is Intelligence? A Limiting-Process Interpretation of Turing's Relative Uncomputability** |
| `aa80234ade07d7b8334d79950a8defc83b4bd7e4` | `42afa4d41bc81b69d380b3f50751934427266f2e` | 2026-04-10 | [`arxiv/what_is_intelligence.tex`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/aa80234ade07d7b8334d79950a8defc83b4bd7e4/arxiv/what_is_intelligence.tex), titled **The Computational Boundary of Inference: Capability Internalization, Training, and the Turing Jump** |
| `bd2a2c72db4fc790a2f339ed8afad2d5b16510ed` | `29b034569fafdcace58d813e651cfd0c36358983` | 2026-04-22 | NeurIPS position paper reframed around the two axes of ML progress |

The theme changes across these snapshots are material and intentional:

- The March `arxiv2` line asks the broad question **What Is Intelligence?** and
  develops a limiting-process interpretation of relative uncomputability. It
  already introduces the idea of a "step above" an oracle and
  "step-mechanization" across stronger layers.
- The April computational-boundary / iteration-not-ascent line becomes much
  narrower and more theorem-driven. Its emphasis is the negative separation:
  finite internal iteration and self-modification remain inside
  `C(A) = {B : B <=_T A}`, while stabilized revision is governed by `A'` and
  successor-stage internalization is the route to genuine ascent.
- The final NeurIPS position-paper line is different again. It is not simply
  anti-iteration or anti-scaffolding. It reframes the prior formal material into
  a balanced two-axis account: scaffolding explores the reach of a fixed
  deployment, ascent produces a stronger successor that internalizes previously
  external support, and the two axes compound. This later reframe is visible in
  the post-checkpoint human revision history and is the actual submitted
  position-paper theme.

The April 2026 arXiv preprint corresponding to the computational-boundary line is
publicly available at:

- https://arxiv.org/abs/2605.27381
- https://arxiv.org/pdf/2605.27381

## Human Verification After The Candidate Post-AI Checkpoint

After `f5a9e3a`, the repository records extensive subsequent manuscript revision
before final submission. These later commits include the two-axis framing, the
compounding proposition, named examples, counterarguments, reporting prescription,
and appendix-level operationalization. The final submitted checkpoint is `53ac54e`.

Representative later commits:

- `bd2a2c7` / original `29b0345`, 2026-04-22: reframe around two axes of ML
  progress.
- `3922ec1` / original `5d0783d`, 2026-04-27: sharpen jump-as-boundary framing.
- `833473c` / original `36e7261`, 2026-04-29: remove Claude Code appendix and
  related references from the submitted paper.
- `b6d7047` / original `088b5e2`, 2026-04-30: compress main body and add final
  review caveats.
- `1b7b136` / original `669b304`, 2026-05-01: final calibration fixes.
- `13136ad` / original `4bb764d`, 2026-05-02: sharpen abstract opening.
- `53ac54e` / original `9096f38`, 2026-05-05: final submission polish.

## Scope

This repository is offered as version-history evidence and supporting provenance.
It does not claim that every supporting snapshot is itself the submitted paper.
The submitted NeurIPS PDF is the final checkpoint listed above:

[`neurips2026_position/submission/main.pdf`](https://github.com/chienpinglu/neurips-position-ai-use-provenance/blob/53ac54e0efce1f0e52348a95eb4ca66c3d9a106d/neurips2026_position/submission/main.pdf)
