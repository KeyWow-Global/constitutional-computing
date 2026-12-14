# Constitutional Computing

**Intelligence is not authority.**

An open research initiative on computational capability, execution authority, and verifiable consequences in autonomous systems.

A system may have the tools to act while lacking a fact that makes a specific action admissible. In the public harness, one supplied request is admitted and another remains unresolved because context is missing. You can inspect both outcomes locally.

Explore the [Authority Gap Lab](https://keywow-global.github.io/constitutional-computing/) to see five interactive examples of published synthetic fixture outcomes. Reproduce the full suite locally with the public harness below.

## Reproduce the public evidence

Start with the [offline quickstart](quickstart/README.md) and the [Public Conformance Suite](quickstart/CONFORMANCE.md). On Windows with Python 3.12, **50 automated tests passed**, including the **12-test adversarial subset**, and **all 14 published fixtures matched** from source and an offline installation of the release wheel. The wheel SHA-256 matched the published asset digest.

The suite checks expected observations on a fixed public corpus. It measures case-level agreement. The tests do not establish generalization, comparative performance, independent replication, or production security. The [experiment lineage](constitutional-computing-experiments/README.md) records historical results for later experiments. Their executable reproductions are outside the v0.1 harness. See the [harness guide](reference-harness/README.md).

For a documented independent replay, use the [replication protocol](quickstart/REPLICATION.md).

## Read the research

- **The Authority Gap** examines how authority, context, composition, evidence and adaptation shape governed autonomy. [Overview](research-papers/the-authority-gap/README.md) · [PDF](research-papers/the-authority-gap/the-authority-gap-research-paper-01.pdf) · [Version DOI](https://doi.org/10.5281/zenodo.24224861)
- **Beyond Policy-as-Code** relates runtime admissibility to reference monitors, capability security and policy enforcement. [Overview](technical-papers/beyond-policy-as-code/README.md) · [PDF](technical-papers/beyond-policy-as-code/beyond-policy-as-code.pdf) · [References](references/beyond-policy-as-code.md)
- **Hugging Face field analysis** presents KeyWow's interpretation of a documented incident. [Overview](field-analysis/hugging-face-autonomous-execution/README.md) · [PDF](field-analysis/hugging-face-autonomous-execution/what-the-hugging-face-incident-teaches.pdf) · [Primary sources](references/primary-sources.md)
- **The Future Can Break the Secrets of Today** is a field analysis of quantum risk, evolving cryptographic trust and the continuity of authority for autonomous consequences. [Overview](field-analysis/the-future-can-break-the-secrets-of-today/README.md) · [PDF](field-analysis/the-future-can-break-the-secrets-of-today/the-future-can-break-the-secrets-of-today.pdf) · [References](references/the-future-can-break-the-secrets-of-today.md)

## Contribute, cite, and reuse

Share a reproduction or report a disagreement with an expected result. See [contribution guidance](CONTRIBUTING.md).

Cite the [collection](CITATION.cff), the individual paper, or the [exact harness release](https://github.com/KeyWow-Global/constitutional-computing/releases/tag/harness-v0.1.0), according to the artifact used. The [repository license](LICENSE.md) describes the terms for written and visual materials. Public harness source is separately available under its [BSD 3-Clause license](reference-harness/LICENSE). [KeyWow Global](https://keywowglobal.com)
