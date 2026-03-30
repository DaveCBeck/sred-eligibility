# SR&ED Eligibility Criteria — Public Reference

Source: Canada Revenue Agency, T4088 Guide, and CRA Policy Documents.
This document contains only publicly available information.

---

## The Three Tests

### Test 1: Technological Uncertainty

Work is eligible when it addresses a problem whose solution is unknown
due to insufficient technological knowledge available to the claimant.

Key question: "Could a competent professional in the field have known
the solution in advance using publicly available knowledge and standard
practice?"

If yes → not eligible.
If no → potentially eligible.

Indicators of genuine uncertainty:
- Existing design methods not applicable to the problem
- Requirements or specifications don't conform to existing standards
- Too many variables or unknowns to predict outcome
- Parameters outside normal operating range
- Nature of the problem is evolving
- Interlocking constraints with no known resolution

NOT technological uncertainty:
- Lack of time, budget, or personnel
- Business risk or market uncertainty
- Difficulty of implementation when the approach is known
- Learning to use existing, documented technology
- Choosing between known alternatives (that's engineering judgment)

### Test 2: Systematic Investigation

Work must be carried out through experiment or analysis, following a
structured methodology. Random trial-and-error is not sufficient.

Required elements:
- Hypothesis: a proposed solution or approach based on available knowledge
- Testing: experiment or analysis designed to test the hypothesis
- Conclusions: logical conclusions drawn from the results
- Records: evidence maintained as work progresses

Key distinction: "We tried things until something worked" is trial-and-error.
"We hypothesised X, tested it, found Y, concluded Z, then tried W" is
systematic investigation.

### Test 3: Technological Advancement

Work must aim to generate new technological knowledge — understanding
that did not previously exist.

What qualifies:
- New technological know-how
- New methodologies or techniques
- Knowledge of how components work together to achieve objectives
- Improvements to existing technology through new understanding
- Applying known technology in genuinely new contexts where outcome was uncertain

What does NOT qualify:
- Acquiring knowledge through training, hiring, or purchasing
- Routine application of existing practices
- Business or commercial advancement (market share, revenue)
- Building a product (unless the HOW was technologically uncertain)

Important: Negative results ARE advancement. Discovering that Approach X
fails for Reason Y generates new knowledge about the limitations of that
approach.

---

## Categories of Eligible Work

### Experimental Development (Most Common for Software)
Achieving technological advancement through systematic investigation
for the purpose of creating or improving materials, devices, products,
or processes.

### Support Work (Eligible if Proportional)
Engineering, design, operations research, mathematical analysis,
computer programming, data collection, testing — but ONLY when:
- Directly in support of eligible R&D
- Proportional to the needs of the R&D
- Not independently eligible

---

## Excluded Activities (Never Eligible)

- Market research or sales promotion
- Quality control or routine testing
- Social sciences or humanities research
- Prospecting for minerals or petroleum
- Commercial production
- Style changes
- Routine data collection

---

## Git History Patterns and SR&ED Signals

### Strong Eligibility Signals

**Iteration sequences**: Multiple commits to the same code area over
days/weeks, showing progressive refinement — especially when early
commits are later revised or reverted.

**Failed approaches**: Commits that are subsequently reverted or
abandoned. Branches that were explored and closed without merging.
This is powerful evidence because it demonstrates the outcome was
not predictable.

**Strategy changes**: Switching from one fundamental approach to
another (e.g., deterministic → probabilistic, rule-based → ML,
synchronous → event-driven for performance reasons that weren't
predictable in advance).

**Experimental language**: Commit messages mentioning "experiment,"
"hypothesis," "benchmark," "compare," "evaluate," "attempt,"
"investigate," "research," "prototype," "spike," "proof of concept."

**Performance investigation**: Multiple commits measuring and
attempting to improve the same metric, especially when initial
approaches don't achieve targets.

### Weak or Non-Signals

**Standard patterns**: CRUD operations, API integrations, UI
styling, dependency updates, configuration management.

**Vendor troubleshooting**: Working around known limitations of
third-party tools is not R&D — even when it's difficult.

**Scale-up without investigation**: Making something handle more
load using known scaling patterns (caching, sharding, load
balancing) is standard practice.

**Routine testing**: Writing unit tests, integration tests, or
end-to-end tests for known-correct behaviour is not R&D. Testing
to discover whether an approach works when the outcome is uncertain
may be.
