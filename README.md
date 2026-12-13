# A. Arda Uzan

I’m **Volatility Desk Lead** and **Director of R&D** at [CMZN Consulting](https://github.com/CMZN-Consulting).

Formal Methods · AI Alignment · Quantitative Research

## What does a multiple-choice test miss?

A [catalog entry](https://github.com/CMZN-Consulting/typify#check-a-catalog) can follow every syntax rule and still list a journal as a book. If a model can spot that mistake in someone else’s answer, how often does it make the same mistake in its own?

My [preregistered study](https://doi.org/10.17605/OSF.IO/WH5R9) pairs five base models with their post-trained versions. Does the gap between recognizing and writing a correct answer widen more on tasks where a separate reward model favors a wrong answer? I specified in advance what would support that prediction, what would bound the size of the gap and what would leave the question open.

## What I build

- **[Typify](https://typify.science)** lets you define a language and check documents written in it. What happens to yesterday’s files when you add a verb like `knows`? In the facts-only fragment, every previously valid file produces the same terms under a well-formed fresh extension. [Formal statement](https://github.com/CMZN-Consulting/typify/blob/main/lean/TypifyMetalogic/ExtensionStatement.lean) · [Lean 4 proof](https://github.com/CMZN-Consulting/typify/blob/main/lean/TypifyMetalogic/ExtensionProof.lean) · [Releases](https://github.com/CMZN-Consulting/typify/releases) · [Build checks](https://github.com/CMZN-Consulting/typify/actions/runs/45495926364)
- **[Tmux Workplace](https://tmux-workplace.com)** turns a Typify plan into a workspace where people and agents run in separate terminal panes and exchange mail. [Starter site](https://github.com/CMZN-Consulting/tmux-workplace-foundation)
- **[Diagonal](https://github.com/CMZN-Consulting/antigravity-diagonal)** assigns planning, review and implementation to different Gemini models in Google Antigravity. The [recorded run](https://github.com/CMZN-Consulting/antigravity-diagonal/blob/main/examples/2026-12-12-tinyroute-audit/RUN.md) shows two workers editing separate files in parallel and a planner taking six unrequested extra turns.
- **[black76-zig](https://github.com/CMZN-Consulting/black76-zig)** prices options in Zig. Its 3,516 test cases catch changes as small as a single bit in the output.

## Longer-term research

My working hypothesis is that cues associated with reward during training can have a lasting influence on a model’s choices. [Raising](https://github.com/CMZN-Consulting/raising) asks whether a language model can sustain cooperation over time with fixed weights, a record it can read and the freedom to decline work.

In [section 8.12 of our position paper](https://github.com/CMZN-Consulting/raising/blob/main/docs/paper/WhitePaper.md), we use game theory to ask when the prospect of retraining could make models with different objectives behave alike under observation.

[Raw-model harness](https://github.com/CMZN-Consulting/base-model-harness) · [Manifesto](https://github.com/CMZN-Consulting/manifesto)

## Contact

[arda.uzan@protonmail.com](mailto:arda.uzan@protonmail.com)

## License

© Ali Arda Uzan. Profile writing under CC BY 4.0. Repository automation under MIT. [License and attribution](https://github.com/ardauzan/ardauzan/blob/main/LICENSE.md)
