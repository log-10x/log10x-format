# Log10x pattern-ID format

Log10x gives a log line a pattern ID that stays the same across runs and machines that use the same symbol library. This repository defines the format and includes a small Python encoder and decoder that run it.

Everything here is Python 3, standard library only. There is nothing to install.

```bash
python3 tests/demo.py           # the four properties, offline, about a second
python3 tests/conformance.py    # checked against 197,430 published log lines
python3 tests/engine_parity.py  # compared against the pinned encoder, needs docker
python3 tests/fuzz.py           # the same properties on generated and hostile input
```

## Example

```python
from refimpl import encode, decode, load_library

library = load_library("fixtures/library.jsonl")
e = encode("Accounting service started in 42 ms", library)

e.template       # Accounting service started $ $ $
e.line           # ~-7nDP0Q7N94,in,42,ms
e.template_hash  # -7nDP0Q7N94
e.pattern        # Accounting_service_started
e.pattern_hash   # AG4aXOOfBCw

decode(e.line, {e.template_hash: e.template})
# Accounting service started in 42 ms
```

- The **template hash** names the exact shape of the line. It joins the encoded line to its template.
- The **pattern hash** names the logging statement, so several templates share one pattern.

[Why log clustering keeps drifting](https://www.log10x.com/blog/why-log-clustering-keeps-drifting/) explains why there are two. [FORMAT_SPEC.md](FORMAT_SPEC.md) S5 defines both.

## The four properties

`tests/demo.py` shows each one:

| | property | how it is shown |
| --- | --- | --- |
| 1 | the same line gets the same pattern ID on every run | 1,000 encodes, one distinct ID |
| 2 | two processes with the same library agree | two subprocesses, no shared state |
| 3 | an encoded line decodes to the original, byte for byte | encode then decode, compare bytes |
| 4 | vocabulary the library does not hold yields an EMPTY pattern | lines from code that was never compiled |

A line whose words are all absent from the library gets an empty pattern and still decodes byte for byte. A large library holds common words, so a line from other code can still get a short pattern.

## Results

| check | result | script |
| --- | --- | --- |
| encoded lines rebuilt byte for byte | 159,454 / 159,454 | `tests/conformance.py` |
| original lines recovered | 197,430 / 197,430 | `tests/conformance.py` |
| published template hashes reproduced | 2,896 / 2,896 | `tests/conformance.py` |
| the encoder's pattern hashes reproduced from its pattern strings | 1,135 / 1,135 | `tests/engine_parity.py` |

The lines are the public [otel-sample-v1](https://github.com/log-10x/config/releases/tag/otel-sample-v1) release, from the OpenTelemetry demo. The encoder is the image `log10x/pipeline-10x:1.1.5`.

## The symbol library

`fixtures/library.jsonl` is a small library that lets the demo run offline. The full default library holds about 946,000 token identities compiled from public open-source container images.

```bash
# download the published library, 96 MB
curl -O https://dl.log10x.com/symbols/v1.1.5/tenx-symbols-1.1.5.10x.tar
curl -O https://dl.log10x.com/symbols/v1.1.5/SHA256SUMS.txt
shasum -a 256 -c SHA256SUMS.txt
python3 tests/demo.py --library tenx-symbols-1.1.5.10x.tar

# or take it out of the encoder image, if you already have docker
python3 tools/extract_library.py --image log10x/pipeline-10x:1.1.5 --out symbols.10x.tar
python3 tests/demo.py --library symbols.10x.tar
```

Both give the same file, sha256 `fc3d0599a8787af180a36853e5ad740a796cbb62705857e3f13707059c86457c`. The library holds 64-bit token identities and origin names; it
never holds the token text, so no logged message or source string is recoverable from it.

[Where log structure actually lives](https://www.log10x.com/blog/where-log-structure-actually-lives/) describes how a library is built.

## Use it with the Log10x engine

- This code rebuilds the published encoded lines byte for byte. Given the same template or pattern string, it produces the engine's hash.
- The engine also matches compound symbols such as `DOTNET_RUNNING_IN_CONTAINER`, so this code generally gives the same line a different pattern ID.
- Take pattern IDs from the engine when they must match the engine's.
- This code reads a symbol library that is already built.

## License

MIT. See [LICENSE](LICENSE).

Log10x retains its intellectual property in the method this code demonstrates.
