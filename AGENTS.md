# Agent entry point

Start with [README.md](README.md), then read the [specification](SPECIFICATION.md) and [conformance requirements](CONFORMANCE.md). This repository is a public working draft, not a production execution system.

No dependencies or credentials are needed to read it. With Python 3, check that the conformance fixture parses:

```sh
python3 -m json.tool conformance/causal-execution-v0.5.json
```

Parsing does not run the conformance cases. To assess a separate implementation, record the exact draft and implementation revisions, observed outcomes, and any untested cases. Do not claim certification or execution authority from a schema match or an unexecuted fixture.
