# Stretch Tue — Learner Notes

This file is your writeup. Use it to record your design decisions, the
behavior you observed against the eval set, and (optionally) how you
wired the critic into the M8 stretch query router. The TA reads this
alongside `critic/verify.py` when grading the "README + optional
warm-up" rubric dimension.

A short, structured writeup is better than a long unstructured one.

## Design decisions

Briefly describe the choices you made in `verify_claim`:

* How did you structure the Stage 2 entailment query? Did you use a
  single variable-length `[:SUBCLASS_OF*0..]` traversal, or two
  separate Cypher calls (one for depth-0, one for depth >=1)? Why?
  **Answer**: I used two separate Cypher calls. Stage 1 handles depth-0 via Python equality (which represents an identical node in Cypher). Stage 2 uses a `[:SUBCLASS_OF*1..]` traversal explicitly. This ensures the cascade captures both 'supported' (reflexive, depth-0) and 'entailed' (hierarchical, depth >= 1) classes uniquely.
* For Stage 3 (domain/range), did you fetch labels once per call or
  cache them across calls?
  **Answer**: Fetched them dynamically using the `_labels_of` helper once per call. Caching could improve performance in a real system but was omitted for simplicity in this fixture.
* Anything you considered but rejected? (Stage ordering, confidence
  values, extra signals you tried.)
  **Answer**: Thought about changing the stage ordering but realized that running Stage 2 (entailment) before Stage 3 (contradiction) is critical for structural validation of hierarchical nodes without falsely classifying valid graph-implied edges as contradictions.

## Eval-set behavior

Run the autograder locally and record what you observed:

| Class          | Precision | Recall |
|---|---|---|
| supported      |   1.0     |  1.0   |
| entailed       |    -      |  1.0   |
| contradicted   |   1.0     |   -    |

Notes:
* Which class was hardest to hit the gate on? Why?
  **Answer**: `entailed` recall. Forgetting to ensure Stage 1 and Stage 2 don't overlap (by using *1..) can result in incorrect behavior for reflexive relations, confusing entailed with supported.
* Did any individual claim surprise you (predicted differently than
  you expected on inspection of the cascade)?
  **Answer**: No, the logic followed cleanly.

## Abstention boundary

In your own words: *what is the right way to think about when the
critic should return `"unsupported"` vs. one of the other three
verdicts?* Why is over-flagging "contradicted" worse than abstaining?
**Answer**: "Unsupported" implies open-world abstention—we lack evidence to prove or disprove the claim. Over-flagging "contradicted" is worse because it makes a confident assertion that the graph structurally invalidates the claim. The graph's lack of knowledge shouldn't result in an active denial.

## Optional — M8 router warm-up

If you completed the M8 stretch query router, describe how you wired
`verify_claim` into it. If you skipped this, write one sentence saying
so. Either is acceptable.
**Answer**: I skipped the M8 stretch query router integration.
