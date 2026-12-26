<div align="center">
  <img src="./mascot-human.webp" alt="Bitmunk — Humans mode mascot" width="132" height="132" />
  <img src="./mascot-agent.webp" alt="Bitmunk — Agents mode Verifier mascot" width="132" height="132" />
  <h1>Bitmunk</h1>
  <p><strong>An LLM-first programming language built so AI agents ship verified, secure software on the first pass.</strong></p>
  <p>
    <a href="https://bitmunk.ai">Website</a> &middot;
    <a href="https://acorns.bitmunk.ai">Acorn Registry</a> &middot;
    <a href="https://github.com/bitmunk-ai/bitmunk/blob/main/docs/language-reference.md">Language Docs</a> &middot;
    <a href="https://github.com/bitmunk-ai/bitmunk/blob/main/docs/THREAT_MODEL.md">Threat Model</a> &middot;
    <a href="https://github.com/bitmunk-ai/bitmunk/releases">Releases</a>
  </p>
</div>

---

### What is Bitmunk?

Bitmunk strips away human-centric syntax ambiguity and moves correctness, security, and verification into the compiler:

- **LL(1) unambiguous grammar** with structured JSON diagnostics (`--json`) built for agentic edit loops
- **Capability & taint tracking** (`uses { net, fs, env }`, `Secret<T>`, `Untrusted<T>`) enforced statically
- **Mandatory inline TDD & `@verified` proofs** checked by the compiler before a binary is emitted
- **Colorless M:N structured concurrency** (`par`, `par_map`, `race`) with mandatory timeouts
- **First-party AI operators** (`decide<T>`, `answer<T>`) and `FROM scratch` OCI containers via `bmdock`
- **Acorn package manager** with capability-audited packages

### Quick Install

```sh
curl -fsSL https://github.com/bitmunk-ai/bitmunk/releases/latest/download/install.sh | sh
```

### Repositories

- **[bitmunk-ai/bitmunk](https://github.com/bitmunk-ai/bitmunk)** — Core language, self-hosted compiler, standard library, Acorn CLI, `bmdock`, websites, and examples *(being modularized into dedicated repositories for the language, packages, websites, and examples)*
