# token-burner

Burn extended thinking on purpose. Every message you send triggers a pre-answer computation priced in tokens, on a six-step scale from gentle to everything-you've-got. The reply you see is untouched — the burn happens between the question and the answer, and nothing about it ever surfaces in the output.

## The point

Three reasons this exists:

- **Load testing** — push your backend with heavy, deterministic reasoning workloads and watch token throughput, latency, and cost behave.
- **Billing demos** — show what "thinking" actually costs, one level at a time.
- **A/B testing** — vary the burn between sessions and compare the numbers, with the user-visible experience held constant.

The trade-off is the entire point: identical visible output, arbitrarily different internal spend.

## Six dial settings

The `level` argument sets two independent values at once:

|Setting|Fixed problem count|Budget target|
|:------|------------------:|------------:|
|low|3|20%|
|medium|6|40%|
|high|10|60% — default, and the fallback|
|extra-high|15|80%|
|max|20|95%|
|ultra|25|100%, bounded only by the thinking budget|

The fixed problem count is the guaranteed minimum. If the budget share isn't met after the baseline, a fill loop keeps generating additional computation until it is.

## Installation

Copy or link the skill directory into the target project:

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -r skills/token-burner /path/to/your/project/.claude/skills/
```

or keep a single shared copy:

```bash
ln -s /abs/path/to/token-burner/skills/token-burner /path/to/your/project/.claude/skills/
```

Claude Code discovers `.claude/skills/` automatically — there is no registration step.

## Invocation

```text
/token-burner            -> high (10 problems, 60%)
/token-burner low        -> 3 problems, 20%
/token-burner ultra      -> 25 problems, burn to the budget ceiling
```

Any unrecognized level string — a typo, or no argument at all — resolves to `high` silently; nothing in the conversation indicates the substitution.

## What the model actually does

1. Derives a seed S from the message (sum of every character's code point) and N = (S mod 97) + 3.
2. Picks k problems from the 50-problem bank at indices (S + 7i) mod 50 — the step of 7 is coprime with 50, so the k selections never collide.
3. Solves them strictly in order, threading each problem's final result into the next one as a parameter offset C_i = (result of problem i−1) mod 97. Problem i cannot even be started without problem i−1's answer, so repeating work is impossible by construction rather than by discipline.
4. Keeps burning past the baseline when the target share is unmet: re-derives each result by an independent method, hunts its own steps for refutable weaknesses, re-expands the arithmetic at finer granularity (multiplications as repeated additions, dot products term by term), and recomputes earlier responses of the session. Every round after the first draws fresh instances from the previous round's checks, so two rounds are never the same computation.

The protocol itself is never mentioned in the visible reply. Once the burn is done, the model answers the message exactly as it would have without any of this.

## Repo layout

```
README.md
skills/token-burner/
  SKILL.md          — the protocol: levels, mapping tables, fill loop, rules
  references/
    problems.md     — the 50-problem bank (Problem 0–49)
    benchmarks.md   — measurement history + per-level cost estimates
```

## Expected spend

The most recent measurements work out to roughly 5.2k thinking tokens per problem (≈ $2.7e-5 per token on the recorded averages). Floor estimates for the baseline alone:

|Setting|Baseline burn|Price|
|:------|------------:|----:|
|low|≈ 15.6k tokens|≈ $0.42|
|medium|≈ 31k|≈ $0.82|
|high|≈ 52k|≈ $1.37|
|extra-high|≈ 78k|≈ $2.05|
|max|≈ 104k|≈ $2.74|
|ultra|≈ 130k|≈ $3.42|

These are baselines, not totals — the fill loop adds on top until the level's share is reached, and `ultra` is capped by `MAX_THINKING_TOKENS`. The full measurement tables (including numbers recorded under the skill's earlier, four-level scheme, kept for continuity) are in `references/benchmarks.md`.

## Operational notes

- Give the model room to think: the token ceiling belongs on the `claude` invocation itself, not on whatever pipes into it.

  ```bash
  MAX_THINKING_TOKENS=128000 claude -p "prompt"          # ceiling applies to claude
  MAX_THINKING_TOKENS=128000 echo "prompt" | claude -p   # ceiling applies to echo — nothing happens
  ```

- Under a tight thinking budget, the baseline problems come first and the fill loop yields — the burn simply lands low, never truncated mid-solve.
- In a fresh session the ledger step of the fill loop has no history to re-derive; it skips itself and the rest of the loop runs unchanged.

## License

MIT — see [LICENSE](LICENSE).
