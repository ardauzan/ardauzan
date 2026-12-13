# A. Arda UZAN

`Formal Methods · AI Alignment · Systems Engineering · Quantitative Research`

## Current Work

1. **Volatility Desk Lead & Director of R&D** at [CMZN Consulting](https://github.com/CMZN-Consulting).
2. **Independent Researcher** working on formal declaration languages, non-RL alignment, metalogic, and market microstructure.

I can see another market maker’s quote. I can’t reconstruct their book from it. How much can I infer about a model’s preferences from an answer it was trained to give?

**Current experiment**  
Can a model identify the answer that follows a formal requirement, then fail to follow it in its own response? I’m testing that question across five matched base/post-trained pairs using Typify. The registered design specifies what would count as evidence for a wider gap, what would bound its size, and when the result would remain inconclusive. [Preregistration and methods](https://doi.org/10.17605/OSF.IO/WH5R9)

**Longer-term research**  
Raising investigates whether fixed model weights, a persistent record with provenance and a genuine option to decline can support reliable collaboration over time. My working hypothesis about incentive salience is that cues associated with reward during training can keep steering a model’s choices long after training ends. [Position paper](https://github.com/CMZN-Consulting/raising/blob/main/docs/paper/WhitePaper.md) · [Manifesto](https://github.com/CMZN-Consulting/manifesto)

## Shipped & Active

- **[Typify](https://typify.science)** ([source](https://github.com/CMZN-Consulting/typify), [releases](https://github.com/CMZN-Consulting/typify/releases)) — Self-describing formal declaration language with GBNF export, canonical formatting, and an MCP server. Three metalogic laws (including `v1.0.1` `OntologyVocabularyLaw`) are machine-checked in Lean 4.36 with `0 sorry` for the facts-only declaration fragment. The `v1.0.0` native releases built each of four platforms twice and verified the archives. [Build and attestation results](https://github.com/CMZN-Consulting/typify/actions/runs/45495926364)
- **[Tmux Workplace](https://tmux-workplace.com)** ([compiler](https://github.com/CMZN-Consulting/tmux-workplace), [foundation starter](https://github.com/CMZN-Consulting/tmux-workplace-foundation)) — Declarative multi-agent workplace compiler that reads site plans written in Typify. Uses bubblewrap for filesystem isolation, per-seat SSH agents, tmux servers for floors, and carrier-delivered mail between seats.
- **[Diagonal](https://github.com/CMZN-Consulting/antigravity-diagonal)** — Experimental Google Antigravity plugin that assigns planning, review and implementation to different Gemini models in one Swarm. [One recorded run, six workers, zero replans](https://github.com/CMZN-Consulting/antigravity-diagonal/blob/main/examples/2026-12-12-tinyroute-audit/RUN.md).
- **[Raising](https://github.com/CMZN-Consulting/raising)** — Zero-RL, fixed-weight research repository pairing the published position paper with a Lean 4 root proof (`0 sorry`), a Haskell replay demonstration (whose `cabal.project` requires four private sibling `mundus-*` repositories), and a link to the related preregistered [WH5R9](https://doi.org/10.17605/OSF.IO/WH5R9) study on OSF.
- **[base-model-harness](https://github.com/CMZN-Consulting/base-model-harness)** — Runs a base model against a local `llama.cpp` server. Keeps a hash-chained record of turns and stops generation when the model starts writing the other speaker’s lines.
- **[Formatter](https://github.com/CMZN-Consulting/formatter)** — Single-style repository formatter and checker unifying Prettier, Ruff, `sh-syntax`, Typify, and `zig fmt` across Markdown, JSON, YAML, TypeScript, Python, shell, `.typify`, and Zig without per-repo config drift.
- **[black76-zig](https://github.com/CMZN-Consulting/black76-zig)** — Self-contained Black-76 option pricer in Zig with AVX-512 8-wide batch pricing, ordered boundary guards, and 3,516 bit-exact golden vectors pinning every output bit.

## Principles

1. The outer-frame needs one extra dimension to house the local-frame.
2. For models, language constructs reality.
3. Reinforcement causes incentive salience.

---

**The burden of motivation belongs to the human.**

`0 sorry` or it didn't happen.

### Contact

`arda.uzan@protonmail.com` · [typify.science](https://typify.science)

#### License

My original profile writing is available under CC BY 4.0 and my repository automation under MIT. [License and attribution](LICENSE.md)
