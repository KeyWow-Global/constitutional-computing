# Public Conformance Suite

The suite consists exclusively of the 14 existing synthetic cases, C01–C14, from the [v0.1.0 release](https://github.com/KeyWow-Global/constitutional-computing/releases/tag/harness-v0.1.0). The pinned [JSON fixtures](https://github.com/KeyWow-Global/constitutional-computing/tree/harness-v0.1.0/reference-harness/fixtures) and [YAML expectations](https://github.com/KeyWow-Global/constitutional-computing/tree/harness-v0.1.0/reference-harness/expected) are paired by filename stem. Use the [offline quickstart](README.md) to run the reference harness.

For reproduction evidence and reporting, use the [independent replication protocol](REPLICATION.md).

Each row reports the case ID, expected observation, actual observation, and whether the two match. Compare the whole observation object for that case. The suite includes decision, execution, confirmation and demo-call observations. For example, C01 expects the decision `ADMITTED`, C03 expects `UNRESOLVED`, and C11 expects a confirmation status of `PENDING`. An unresolved decision or pending confirmation can be the expected result.

To inspect another implementation, reuse the same published inputs and compare its outputs with the corresponding expectations. Record missing, differing and matching outputs by case. The supplied cases and answers are visible, and the reference harness uses fixed dispatch. Agreement on this corpus supports a conformance statement only. The demo returns values without performing real actions. See the [harness limitations](../reference-harness/README.md#known-limitations).
