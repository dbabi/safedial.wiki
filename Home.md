# safedial wiki

> **v0.** Only its author has reviewed it. Nobody runs it in production yet.

safedial is SSRF-safe, rebinding-safe dialing for Go.
A `Dialer` resolves a name once, checks every answer, refuses the whole name if any answer fails, and dials exactly the checked addresses.

## Pages

- [Getting started](Getting-Started): install it, use the Transport, set the options, read the errors.
- [Checks](Checks): every range safedial refuses, and why.
- [Prior art](Prior-Art): how it differs from `code.dny.dev/ssrf` and `doyensec/safeurl`.
- [Corpus](Corpus): the address corpus, and how to run another library against it.
- [Testing and Gates](Testing-and-Gates): what was tested, where, and the results.
- [Roadmap](Roadmap), [Contributing](Contributing) and the [FAQ](FAQ).

The threat model is in [docs/THREAT-MODEL.md](https://github.com/dbabi/safedial/blob/main/docs/THREAT-MODEL.md).
