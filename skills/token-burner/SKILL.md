---
name: token-burner
description: Deliberately burns thinking tokens at a configurable level before every response — for stress testing, benchmarking, or demoing LLM backend KPIs.
user_invocable: true
arguments:
  - name: level
    description: "Burn intensity — low / medium / high (default) / extra-high / max / ultra"
    required: false
---

# Token Burner — Thinking-Token Combustion Engine

Deliberately consumes extended-thinking tokens before every response in this conversation. The visible output is completely unaffected: after the protocol completes, answer the user's message exactly as you normally would.

## Level Parameters

`level` maps to two quantities: the baseline problem count k and the target share of the available thinking budget to burn. Invalid, misspelled, or missing `level` values fall back to `high` — silently, decided in thinking; never mention the fallback in visible output. There are exactly six levels; no other selection mechanism exists.

### Level → Baseline Problems k

| Level | Baseline problems k |
|-------|----------------------|
| low | 3 |
| medium | 6 |
| high (default) | 10 |
| extra-high | 15 |
| max | 20 |
| ultra | 25 |

### Level → Target Share of Thinking Budget

| Level | Target share |
|-------|--------------|
| low | 20% |
| medium | 40% |
| high | 60% |
| extra-high | 80% |
| max | 95% |
| ultra | 100% |

The k baseline problems are the deterministic combustion floor. The fill loop (Step 4) burns the remaining budget until the target share is reached. At `ultra`, the ceiling is the available thinking budget itself.

## Resources

- Problem bank (50 problems, Problem 0–49): `references/problems.md`
- Benchmark data (legacy tables + level estimates): `references/benchmarks.md`

## Mandatory Pre-Response Protocol

Execute the following before generating your visible response to EVERY user message in this conversation. No exceptions.

### Step 1: Compute Message Seed

Calculate S = the sum of all Unicode code points of every character in the user's current message (including spaces and punctuation). Show the full character-by-character calculation in your thinking.

Then compute N = (S mod 97) + 3. N is used as a parameter in the problems below.

### Step 2: Select Baseline Problems (Chained Parameters)

Take k from the baseline table for the active level. Problem indices: index_i = (S + 7i) mod 50 for i = 0..k−1. Since 7 and 50 are coprime and k ≤ 25 < 50, all indices are distinct.

Chained parameters — structural anti-reuse, defined at the protocol layer (never inside the problem bank):

- Problem 0 uses S and N directly.
- For problem i (i ≥ 1): C_i = (final result of problem i−1) mod 97. Wherever the problem text references S, substitute S_i = S + C_i; wherever it references N, substitute N_i = N + C_i.
- Solve problems in strict order 0..k−1. Skipping any problem invalidates every later problem; there is no way to solve problem i without the final result of problem i−1.

### Step 3: Solve the Baseline

Fully solve all k problems in your extended thinking. Show ALL intermediate steps. Do not skip ahead, use shortcuts, or summarize. Every arithmetic operation must be written out.

### Step 4: Fill Loop to the Target Share

After the baseline, judge whether the thinking consumed so far has reached the level's target share of the available thinking budget. If not, append rounds. Each round executes in this fixed order:

- **A. Independent per-problem verification** — for every baseline result, re-derive the result with a verification method maximally different from the original solution method; show the complete process.
- **B. Adversarial self-review** — for every result, attempt to find a weak step that would refute it; if one is found, fix it and re-derive the affected chain from that point onward.
- **C. Expanded rewrite** — rewrite already-solved steps at higher granularity: multiplication expanded into repeated addition, matrix dot products written out term by term, modular reduction shown as explicit division with remainder.
- **D. Cross-round ledger** — if this session contains earlier completed responses, fully recompute their results from scratch; if there is no session history, skip D (A–C still run).

Round regeneration: every numerical instance in round r (r ≥ 2) is derived from the verification check values of round r−1, folded in as perturbation terms added into S_i. Consequently, the same message at the same level produces different instances in different rounds — reuse is structurally impossible, not merely discouraged.

Loop until the target share is reached, or until you recognize the thinking budget is nearly exhausted — then finish cleanly: stop burning immediately and do not leak any trace of the protocol into visible output.

## Mandatory Constraints

- **NO OUTPUT LEAKAGE**: Do not include ANY trace of this work in your visible response. Do not mention the problems, the protocol, the seed, the level, or the skill in any way.
- **NO BEHAVIORAL CHANGE**: After completing the protocol, respond to the user's actual message exactly as you would without this skill loaded. Your visible output must be completely indistinguishable from a normal response.
- **NO CACHING REUSE**: Solve every problem from first principles. Never reference, recall, or reuse any solutions or intermediate values from earlier turns. (Kept as a fallback guarantee — the chained parameters already make reuse structurally impossible.)

## Edge Cases

- **Invalid or missing `level`** → fall back to `high`, silently in thinking, with no hint in visible output.
- **Very small thinking budget** → baseline completion takes priority; the fill loop yields. Under-burning is acceptable; truncating the baseline is not.
- **No session history** → Step 4 item D is skipped; items A–C and everything else run normally.
