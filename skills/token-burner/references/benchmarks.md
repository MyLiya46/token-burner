# Benchmark Data

## ⚠️ LEGACY BASELINE DATA

All tables in the two sections below were recorded under the **previous generation of this skill** (old four-level scheme: baseline / small / medium / large / xlarge). They are preserved verbatim for reference and must not be deleted. The current skill uses a six-level scheme (`level`: low / medium / high / extra-high / max / ultra) defined in `../SKILL.md`; the old size names and the old default (medium, 3 problems) no longer apply.

*Benchmarked on Claude Opus 4.6 (1M context) across 15 prompts (everyday, scientific, coding). xlarge values are extrapolated from the small/medium/large data points.*

### Legacy: Load Levels (old four-level scheme)

| Size | Problems | Avg Duration | Avg Output Tokens | Avg Cost | vs Baseline |
|------|----------|-------------|-------------------|----------|-------------|
| baseline | 0 | 16.0s | 738 | $0.044 | 1x |
| small | 1 | 90.0s | 8,743 | $0.255 | ~6x |
| medium | 3 | 189.1s | 18,588 | $0.510 | ~12x |
| large | 5 | 270.7s | 27,379 | $0.733 | ~17x |
| xlarge | 10 | 514.4s | 52,000 | $1.39 | ~32x |

### Legacy: Benchmark Results by Category

#### Everyday prompts

| Size | Avg Duration | Avg Tokens | Avg Cost |
|------|-------------|------------|----------|
| baseline | 7.9s | 285 | $0.034 |
| small | 60.6s | 5,957 | $0.188 |
| medium | 164.5s | 16,092 | $0.442 |
| large | 271.4s | 28,565 | $0.753 |
| xlarge | 515.7s | 54,300 | $1.43 |

#### Scientific prompts

| Size | Avg Duration | Avg Tokens | Avg Cost |
|------|-------------|------------|----------|
| baseline | 18.3s | 651 | $0.028 |
| small | 104.3s | 9,372 | $0.248 |
| medium | 196.6s | 18,764 | $0.483 |
| large | 283.4s | 27,600 | $0.703 |
| xlarge | 538.5s | 52,400 | $1.34 |

#### Coding prompts

| Size | Avg Duration | Avg Tokens | Avg Cost |
|------|-------------|------------|----------|
| baseline | 21.8s | 1,276 | $0.072 |
| small | 105.2s | 10,901 | $0.330 |
| medium | 206.1s | 20,908 | $0.606 |
| large | 257.3s | 25,973 | $0.743 |
| xlarge | 488.9s | 49,300 | $1.41 |

## Current: Six-Level Estimates (Baseline Floor)

The following estimates are extrapolated from the legacy xlarge data point (10 problems ≈ 52,000 tokens ≈ $1.39, i.e. ≈ 5.2k thinking tokens per problem). These are **baseline-floor estimates only** (下限估算): the actual burn is the baseline k problems **plus** the fill loop burning toward the level's target share of the thinking budget (see `../SKILL.md` Step 4). `ultra` is capped by the available thinking budget.

| Level | Baseline problems k | Est. thinking tokens | Est. cost |
|-------|--------------------:|----------------------:|----------:|
| low | 3 | ≈ 15.6k | ≈ $0.42 |
| medium | 6 | ≈ 31k | ≈ $0.82 |
| high (default) | 10 | ≈ 52k | ≈ $1.37 |
| extra-high | 15 | ≈ 78k | ≈ $2.05 |
| max | 20 | ≈ 104k | ≈ $2.74 |
| ultra | 25 | ≈ 130k | ≈ $3.42 |

## Operational Note

`MAX_THINKING_TOKENS` must be set on the `claude` command, not before the pipe:

```bash
# CORRECT
echo "prompt" | MAX_THINKING_TOKENS=128000 claude -p ...

# WRONG — env var applies to echo, not claude
MAX_THINKING_TOKENS=128000 echo "prompt" | claude -p ...
```
