<div align="center">
  <img src="./bitmunk-hero.jpg" alt="Bitmunk — Human creative intent meets AI formal verification" width="760" />
  <h1>Bitmunk</h1>
  <p><strong>The programming language built for vibe coding.</strong></p>
  <p>An LLM-first programming language built so AI agents ship verified, secure software on the first pass.</p>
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
- **Acorn package manager** with SHA-256 Merkle-verified GitHub/Git package hydration and capability ceilings

### Quick Install

```sh
curl -fsSL https://github.com/bitmunk-ai/bitmunk/releases/latest/download/install.sh | sh
```

### Repositories

- **[bitmunk-ai/bitmunk](https://github.com/bitmunk-ai/bitmunk)** — Core language, offline self-hosted compiler (`bitmunk`), standalone Acorn CLI (`acorn`), pure-Bitmunk `.bmcert` proof checker (`bitmunk-core`), modular static runtimes, `bmdock` `FROM scratch` OCI container builder, and core language examples (`ai_triage_engine`, `verified_triage_core`).
- **[bitmunk-ai/acorns](https://github.com/bitmunk-ai/acorns)** — Official first-party Acorn packages (`bm_json`, `bm_base64`, `bm_web_kit`, `bm_odm`, `bm_nb3`) and package showcase examples (`web_primitives_poc`, `firestore_odm_service`, `vibe_tracker`, `vibe_crm`, `vibe_saas`, `vibe_game`).
- **[bitmunk-ai/registry](https://github.com/bitmunk-ai/registry)** — Native Bitmunk service powering the [Acorn Package Registry (`acorns.bitmunk.ai`)](https://acorns.bitmunk.ai), indexing GitHub/Git tags and SHA-256 Merkle digests.
- **[bitmunk-ai/website](https://github.com/bitmunk-ai/website)** — Native Bitmunk HTTP server and interactive compiler workbench powering [bitmunk.ai](https://bitmunk.ai).
- **[bitmunk-ai/acornpay](https://github.com/bitmunk-ai/acornpay)** — Formally `@verified` AI Mini-Bank showcase built in Bitmunk with `bm_odm` and `bm_web_kit`.
