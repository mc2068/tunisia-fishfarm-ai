# Citation rubric

**Version:** 1.0.0 · **Aligned:** not yet · [Changelog](../CHANGELOG.md)

The judge sees one sentence from a verdict or an explanation, and one **Evidence** item the sentence cites. The item includes what was checked, what was found, its source, its **Authority**, the time it describes, and its stance per incident type.

Code has already checked two things before the judge runs:
- the cited evidence id exists in the investigation;
- every number in the sentence matches the evidence values.

The judge answers two questions, each **pass** or **fail**, with a one-line reason.

## *supports* (citation recall)

**Pass** when the evidence item, on its own or together with the sentence's other citations, backs what the sentence claims about it:
- the same parameter, place and time window;
- a stance consistent with the claim.

**Fail** when:
- the item is about another parameter, cage or time;
- the item contradicts the claim;
- the item backs only a weaker claim than the sentence makes. For example, a *regional* forecast cited for "the oxygen at cage 3 is falling".

## *needed* (citation precision)

**Pass** when removing this citation would leave part of the sentence unsupported.

**Fail** when:
- the sentence is fully supported by its other citations;
- the item has nothing to do with the sentence.
