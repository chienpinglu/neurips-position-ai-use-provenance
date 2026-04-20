# NeurIPS 2026 Position Track Submission Metadata

## Core Metadata

**Track**
NeurIPS 2026 Position Paper Track

**Title**
Iteration Is Not Ascent: A Position on Inference-Time Scaffolding and Capability Internalization

**Short Position Summary**
Treating inference-time scaffolding, settled limits of within-layer activity, and successor-stage capability internalization as interchangeable evidence of capability growth is a category error that distorts evaluation, forecasting, and safety reasoning.

**Abstract (plain text for submission form)**
Current ML discourse routinely conflates three distinct categories relevant to capability claims: inference-time scaffolding, settled limits of within-layer activity, and successor-stage internalization. This conflation leads to systematically incorrect conclusions about capability growth. Training-time and test-time scaling are treated as interchangeable evidence; agentic benchmark gains from fixed tool loops are misread as native model capability; safety evaluations built on such conflated evidence become over-optimistic. This paper argues that without a sharper taxonomy, the field is making a category error. Classical oracle computability provides that taxonomy. Fix a deployed layer A and its computational layer C(A) = {B : B <=_T A}. Finite inference-time composition stays inside C(A). The outer boundary of that settled layer is the jump A' by the relativized limit lemma. When the object of interest is a settled limit rather than any finite stage, it is that outer boundary that becomes relevant. If a later system makes previously external guidance inference-realizable, that successor must occupy a strictly stronger relative level. The distinction is not merely conceptual: it changes what benchmark results mean, what safety evaluations measure, and what capability forecasts can legitimately claim.

**Keywords**
position paper, capability evaluation, inference-time scaffolding, capability internalization, test-time compute, training-time scaling, agentic workflows, computability theory, Turing jump, safety evaluation

**Methodology (short)**
Theoretical analysis; formal conceptual argument grounded in classical oracle computability.

**Methodology (expanded)**
This paper uses formal theoretical analysis and theorem-backed conceptual argument. It applies classical oracle computability to distinguish within-layer inference-time procedures, the outer boundary of a settled layer, and successor-stage capability internalization, and then uses that framework to analyze how ML evaluation and capability-growth claims should be interpreted.

## Track-Fit Rationale

This submission is best suited to the NeurIPS Position Track because its primary contribution is a field-facing claim about how ML should interpret evidence of capability growth, rather than a conventional empirical or theory-track result. The paper takes a clear position: current discourse too often treats inference-time scaffolding, settled limits of within-layer activity, and successor-stage capability internalization as interchangeable evidence of progress, and this leads to systematically incorrect conclusions about capability growth.

The formal material is in service of that position. Classical oracle computability is used as a compact language for distinguishing within-layer activity, the outer boundary of a settled layer, and successor-stage internalization, not to claim that current systems literally instantiate oracle degrees. The practical target is current ML evaluation: gains from fixed scaffolds, tool-use loops, or verifier-guided workflows should not automatically be read as evidence that the underlying model has acquired the same capability natively.

This fits the Position Track because the paper advances a contestable thesis, addresses an active ML debate, and argues that the distinction matters for evaluation, forecasting, and safety reasoning.

## AI-Use Disclosure

AI tools were used only in a limited assistive role during revision, including wording suggestions, structural feedback, and copy-editing help. The core ideas, technical claims, argument, and final decisions about content and wording were made by the author. The final paper is substantially human-written, and AI tools were not used to originate the paper's central thesis or replace the author's scientific judgment.

## Submission Portal Notes

**PDF filename**
`main.pdf`

**Page-limit status**
Within the NeurIPS Position Track limit. Main content is under 9 pages; references begin before the end of page 8.

**Anonymous PDF status**
The manuscript PDF is anonymized.

**Paper title requirement**
Satisfied. The title states the position.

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
- Paste abstract
- Paste keywords
- Paste track-fit rationale
- Paste AI-use disclosure if requested by the form
- Upload anonymized `main.pdf`
- Enter all authors in OpenReview before the submission deadline

