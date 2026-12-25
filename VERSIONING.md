# Versioning and research integrity protocol

**Current archived manuscript: v0.6 (December 2026)**  
**Formal publication record:** [Zenodo DOI 10.5281/zenodo.25446205](https://doi.org/10.5281/zenodo.25446205)  
**Author:** [Farid Shokrieh (ORCID 0009-0001-9048-5640)](https://orcid.org/0009-0001-9048-5640)

## 1. Distinguish the three records

- **Publication record:** Zenodo supplies the formal deposit, its bibliographic metadata, licensing and version information. Cite the applicable deposited version and DOI.
- **Archived manuscript:** [The_Open_Future_Discussion_Paper_v0.6.md](The_Open_Future_Discussion_Paper_v0.6.md) is the original approved publication-candidate text held in this repository. Its repository blob SHA is `38ac851565660d8c76d7b8906d34306c152e3537`. It retains the original AI-assistance disclosure and pre-publication wording. Preserve the file unchanged.
- **Living research record:** GitHub Issues, contribution documents, data, replication materials, analyses, proposals and their commit histories may develop independently of the archived paper. A repository update is not a new paper version or evidence that the author endorses a contribution.

No new manuscript revision is in preparation merely because the research agenda has been opened.

## 2. Research threads and evidence

The seven H1–H7 issues in the [research index](README.md#research-index) correspond to the propositions stated in Section 9 of v0.6. Maintain their identifiers and original hypothesis blocks. Add new questions, evidence, corrections and objections in discussion or clearly separated research materials; do not silently rewrite the quoted propositions to accommodate results. Link overlapping questions across threads as appropriate.

When submitting or summarizing research, distinguish:

- The original hypothesis and its scope.
- New interpretation or alternative mechanism.
- Evidence and method, including sources, assumptions, comparators, data provenance and limitations.
- Results that support, weaken, delimit or remain inconclusive about the scoped prediction.
- Unresolved disagreements and relevant costs or ethical constraints.

Where possible, identify preregistration, methods, data and code sufficient for independent verification, sharing only material that may lawfully and ethically be made public. Disclose relevant AI assistance. Clearly label conceptual proposals, simulations and empirical findings rather than treating them as interchangeable. Prefer substantive correction and reproducibility to consensus.

## 3. Proposals are not revisions

A contributor can discuss a proposition, publish an independent alternative, or open a pull request proposing a change or research note. If a manuscript change is proposed, use a separate clearly identified proposal file or branch, not an edit to the v0.6 archive. Explain the affected section, supporting or contrary evidence, full implications for the argument, and remaining uncertainty. Link the corresponding Issue(s).

A substantial correction, reproducible result, newly identified limitation, or well-supported theoretical alternative can justify consideration of a future revision. The frequency of comments, agreement among contributors, or time elapsed does not itself justify a version increment. Material disagreements should be recorded fairly. An urgent factual correction may warrant a clearly dated erratum without silently changing the archived file.

## 4. Decision and approval

A future formal manuscript revision requires an explicit editorial decision by its author (and any duly agreed coauthors). Before that decision:

1. Record the proposed changes and their rationale, with relevant issue/PR links.
2. Review the underlying evidence, references, counterarguments and any changes to hypotheses or scope; seek independent review where feasible.
3. Distinguish author-approved text from independent contributions. Obtain appropriate consent for attribution or inclusion, clarify authorship and relevant licensing, and disclose material AI assistance.
4. Check that the revised text remains epistemically calibrated and that any empirical claims match the available evidence.
5. Approve the complete revised manuscript and accompanying citation metadata before formal deposit.

The author can decline incorporation without invalidating the independent contribution. Contributors retain the ability to pursue their own research.

## 5. Release and version conventions

The existing archived version is v0.6. Research notes and infrastructure changes use Git commits and may have their own clearly distinguished identifiers; they do not advance the manuscript version. A future author-approved substantive revision may receive the next manuscript version number, while independent variants must use distinct names or identifiers. There is no scheduled or automatic next version.

Only when a new manuscript version is explicitly approved for publication:

- Save it as a new versioned file; keep prior versions and their disclosures intact.
- Document changes, evidence, limitations and the decision in a dated changelog, linking supporting Issues/PRs. Note any changed, withdrawn or newly proposed hypothesis; retain the historic H1–H7 identifiers in the research record.
- Deposit the new version through the formal archive's versioning process. Record its version-specific DOI and verify the resulting publication metadata before updating README and `CITATION.cff`; keep prior citations traceable. Where relevant, distinguish a concept DOI from a version-specific DOI.
- Create an annotated repository release/tag for the corresponding approved snapshot when available, linking the deposit and changelog. Do not tag research proposals as formal manuscript releases.

## 6. Status on establishment of this protocol

- [Archived v0.6 manuscript](The_Open_Future_Discussion_Paper_v0.6.md) is unchanged.
- The [seven research threads](README.md#research-index) are open for independent contributions.
- The existing [citation metadata](CITATION.cff) remains tied to v0.6.
- No successor manuscript version has been drafted, approved or released.

The objective is a research environment in which ideas can be tested, challenged, retained, revised or independently developed without confusing the evolving discussion with the formal publication.
