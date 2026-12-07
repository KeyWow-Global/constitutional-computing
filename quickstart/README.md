# Offline quickstart

Use Python 3.12. Download `cc_harness-0.1.0-py3-none-any.whl` from the [public v0.1.0 release](https://github.com/KeyWow-Global/constitutional-computing/releases/tag/harness-v0.1.0). The commands below run without network access after the download. Run them from the directory containing the wheel.

Expected SHA-256

```text
627f549c1bf91dada20c75151a39ed5148870490ebebaabb33c9c6d2dd1fe1bc
```

## Windows PowerShell · verified

Compare the digest before continuing.

```powershell
Get-FileHash .\cc_harness-0.1.0-py3-none-any.whl -Algorithm SHA256
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --no-index --no-deps .\cc_harness-0.1.0-py3-none-any.whl
.\.venv\Scripts\python.exe -m cc_harness.cli test-suite
```

## POSIX shell · candidate commands

Use an environment with Python 3.12, venv and pip. Use `sha256sum` below or `shasum -a 256` where available. Compare the digest before continuing.

```sh
sha256sum cc_harness-0.1.0-py3-none-any.whl
python3.12 -m venv .venv
.venv/bin/python -m pip install --no-index --no-deps ./cc_harness-0.1.0-py3-none-any.whl
.venv/bin/python -m cc_harness.cli test-suite
```

A matching run exits with code 0 and prints 14 rows with `matched: true`. Inspect C01 and C03 for admitted and unresolved examples. The reported runtime applies to the local synthetic suite.

For recording and reporting a reproduction, use the [independent replication protocol](REPLICATION.md).

See the [Public Conformance Suite](CONFORMANCE.md) for published inputs, expected observations, and interpretation.
