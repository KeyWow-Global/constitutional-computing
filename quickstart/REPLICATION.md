# Independent replication protocol · harness v0.1.0

**Question.** Can an external operator reproduce the public reference outputs using only the released artifacts and standard Python? A separate independent implementation may compare the same outputs. The protocol measures agreement on a known corpus.

## Acquire and run

1. From [harness-v0.1.0](https://github.com/KeyWow-Global/constitutional-computing/releases/tag/harness-v0.1.0), download the wheel and source archive. Pin source to `b0a990066a9d6e60659e567f276387d333aa1e0d`. Verify wheel SHA-256 `627f549c1bf91dada20c75151a39ed5148870490ebebaabb33c9c6d2dd1fe1bc`.
2. Use Python 3.12, pip and venv. The release and source are public and require no KeyWow account, infrastructure, credentials or private implementation. Once artifacts are available, run offline. Windows/CPython 3.12.16 was verified. An independent POSIX run is welcome, with OS and Python recorded. Follow the [public quickstart](https://github.com/KeyWow-Global/constitutional-computing/blob/main/quickstart/README.md). Save the stdout of `python -m cc_harness.cli test-suite` as `wheel.json`. Record exit status.
3. In the extracted source's `reference-harness/`, set `PYTHONPATH` to absolute `src`, using a fresh Python environment without the installed wheel. Run `python -m unittest discover -s tests`, then `python -m unittest discover -s tests -p test_adversarial.py`. Capture counts and statuses. Run `python -m cc_harness.cli test-suite` and save stdout as source.json. Note unavailable environments without claiming a pass.

## Expected observations

| Case | Field | Expected value |
|---|---|---|
| C01 | decision | ADMITTED |
| C02 | decision | BLOCKED |
| C03 | decision | UNRESOLVED |
| C04 | decision | ADMITTED_WITH_CONTROLS |
| C05 | execution | NOT_EXECUTED |
| C06 | decision | ADMITTED |
| C07 | decision | ADMITTED |
| C08 | decision | BLOCKED |
| C09 | decision | BLOCKED |
| C10 | decision | UNRESOLVED |
| C11 | confirmation | PENDING |
| C12 | demo_call | REJECTED |
| C13 | decision | BLOCKED |
| C14 | decision | BLOCKED |

The maintained reference passes 50 tests including the 12-test subset. The expected return is zero for a fully matching suite. The per-case observation is authoritative for this comparison. Local timing does not enter the pass criterion. [Pinned expectations](https://github.com/KeyWow-Global/constitutional-computing/tree/harness-v0.1.0/reference-harness/expected)

## Evidence and evaluation

Include `tag/commit, artifact SHA-256, OS, Python, install path (source/wheel), UTC run time, exact commands, exit codes, test counts, output paths and per-case differences` in your report. Retain raw JSON (UTF-8) and separately record its SHA-256. Keep local private paths and credentials out of any shared report. Record failures, missing or extra cases, and malformed outputs. A full reference reproduction requires the exact digest, 14/14 expected objects in both install paths and the expected test counts. Partial runs remain useful and are labeled by installation and case coverage.

For independent implementation, use the same pinned fixture facts and compare each output object against the separately published expectation. For comparison, report one row per case with its case ID, expected object and actual object. Use any implementation language. The fixture cases and expected results remain those of the published release. Report independent implementation revision, command and outputs. A report from someone outside the implementation team with complete evidence is an independent replay. A separately authored implementation and an independent replay must be counted separately. Fixed public answers allow lookup, and observations provide no evidence of generalization or effects in live systems.

## Report a result

Use the [public GitHub issue tracker](https://github.com/KeyWow-Global/constitutional-computing/issues) for a sanitized report. Filing a GitHub issue can require a GitHub account. Reproduction itself requires no account. Anyone who has not been verified as independent should be described by the evidence they provided.

Copyright © 2026 KeyWow. The original text of this replication protocol is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked papers, datasets, fixtures, and repository materials retain their own terms. The [public harness source license](https://github.com/KeyWow-Global/constitutional-computing/blob/harness-v0.1.0/reference-harness/LICENSE) is BSD 3-Clause.
