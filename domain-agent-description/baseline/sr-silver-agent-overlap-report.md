# Supporting-agent exclusivity and overlap on SR Silver

Date: 6 December 2026.

This report measures how often IQ Assistant supporting agents fire alone, and how often their question-level trigger rates overlap. The study uses the SR silver dataset. Each question is an independent invoke. The study records supporting agents only. It ignores other tools (`query`, `discover`, `describe`, and similar).

Supporting agents in this study:

- `assets`
- `certificates`
- `configbp`
- `documentation`
- `priority-bugs`
- `quantum-readiness`
- `security-advisories`
- `security-hardening`
- `software-conformance`

## 1. Metric definitions

A **run** is one invoke of one question. Each question has five runs. For run \(r\), let \(S_r\) be the set of supporting agents that start in that run. `other:*` tools are not members of \(S_r\). An empty set means that run did not start a supporting agent.

For question \(q\) and agent \(a\), the **trigger rate** is

$$p_{qa} = \frac{|\{r \in \{1,\ldots,5\} : a \in S_r\}|}{5}$$

The value is one of 0, 0.2, 0.4, 0.6, 0.8, or 1.0. If one run starts two supporting agents, that run counts for both agents.

This report uses two metrics:

- **Exclusive score** — When this agent is called, how often it is the only supporting agent in that call. A high score means it usually runs alone. A low score means it often runs together with another supporting agent.
- **Jaccard score** — For a pair of agents, how much their usage overlaps across questions. A high score means both agents are often used for the same questions. A low score means they are used for different questions.

### 1.1 Exclusive score

The exclusive score of agent \(a\) is the share of \(a\)'s runs in which \(a\) is the only supporting agent:

$$\mathrm{Exclusive}(a) = \frac{N_{\mathrm{only}}(a)}{N_{\mathrm{present}}(a)}$$

- \(N_{\mathrm{present}}(a)\) = number of runs, across all questions, with \(a \in S_r\)
- \(N_{\mathrm{only}}(a)\) = number of those runs with \(S_r = \{a\}\)

If \(a\) is present in 10 runs and is the only supporting agent in 5 of them, \(\mathrm{Exclusive}(a) = 0.5\). A run that also starts another supporting agent is not exclusive for either agent.

### 1.2 Jaccard score

The Jaccard score of agents \(a\) and \(b\) uses the trigger-rate matrix. That matrix **excludes every question with five empty runs**. It keeps the 228 questions that started at least one supporting agent. For each remaining question \(q\):

$$J(a,b) = \frac{\sum_q \min(p_{qa},\, p_{qb})}{\sum_q \max(p_{qa},\, p_{qb})}$$

\(J(a,a) = 1\). \(J(a,b) = 0\) when the two agents never share probability mass on the same question. A larger value means the two agents tend to trigger on the same questions at similar rates.

This score is a question-level fuzzy Jaccard. It is not the share of runs that contain both agents in the same invoke. A five-empty question has \(p_{qa} = p_{qb} = 0\), so it would add 0 to both sums. Excluding those rows does not change \(J(a,b)\).

## 2. Baseline calculation

### 2.1 Silver dataset

The questions come from `cvi-ai-a2a/evals/datasets/sr-silver-v7.jsonl`. Silver is the broad SR regression set. It is not human-verified golden data. It covers routing tiers, difficulty levels, and many expected skills.

This study uses every silver row that has a non-empty question text: **453** questions. Ten JSONL rows have no question text and are out of scope.

The questions include asset and lifecycle lookups, security and conformance, documentation, TAC cases, AVF workflows, product troubleshooting, greetings, and out-of-scope prompts. Page context (app, URL, source) from the silver row is sent with each invoke.

### 2.2 Methods

The target is IQ Assistant (`com.cisco.iq.assistant`) on the local Tilt environment.

1. Invoke each of the 453 questions five times.
2. Each invoke is independent. The request does not send a prior `runId`.
3. Record the supporting agents that start in the stream. Ignore other tools.
4. To reduce false empty results, run every question that still has five empty runs again. Repeat that all-none check three times. If a later invoke starts a supporting agent, replace that question with five new runs.

The five-run labels are in `tmp/sr-silver-routing-5x.csv`. Trigger rates for questions that started at least one supporting agent are in `tmp/sr-silver-agent-prob-5x.csv`.

### 2.3 Results

#### 2.3.1 Routing mix

Of **453** questions:

| Class | Questions | Share |
| --- | ---: | ---: |
| Five empty runs (no supporting agent, no other tool) | 222 | 49.0% |
| Only one supporting agent across the five runs | 191 | 42.2% |
| Two or more supporting agents across the five runs | 37 | 8.2% |
| Other tools only (`other:*`, no supporting agent) | 3 | 0.7% |

The 222 all-empty questions are mostly cases, AVF, product troubleshooting, greetings, and out-of-scope prompts. Those intents do not map to the nine supporting agents in this study.

**Single-agent questions, by agent**

A question is in this table when the five runs use exactly one supporting agent (some runs may be empty).

| Agent | Questions |
| --- | ---: |
| assets | 74 |
| documentation | 40 |
| security-advisories | 24 |
| priority-bugs | 19 |
| configbp | 15 |
| security-hardening | 8 |
| software-conformance | 8 |
| certificates | 2 |
| quantum-readiness | 1 |
| **Total** | **191** |

#### 2.3.2 Exclusive score of each agent

Counts are runs, not questions. Source: `tmp/sr-silver-agent-exclusivity.csv`.

| Agent | Runs present | Exclusive runs | Exclusive score |
| --- | ---: | ---: | ---: |
| quantum-readiness | 5 | 5 | 1.000 |
| documentation | 204 | 202 | 0.990 |
| assets | 450 | 379 | 0.842 |
| configbp | 117 | 89 | 0.761 |
| priority-bugs | 138 | 93 | 0.674 |
| certificates | 15 | 10 | 0.667 |
| security-hardening | 72 | 43 | 0.597 |
| security-advisories | 217 | 122 | 0.562 |
| software-conformance | 84 | 44 | 0.524 |

`documentation` and `quantum-readiness` almost always fire alone. `quantum-readiness` has only five present runs (one question). `software-conformance` and `security-advisories` share more runs with other supporting agents.

#### 2.3.3 Jaccard scores

The matrix uses the 228 questions that started at least one supporting agent. It excludes the 222 questions with five empty runs (and three questions that started only `other:*` tools). Source: `tmp/sr-silver-agent-jaccard.csv`.

\(J(a,b) = J(b,a)\), so the table shows the lower triangle only. Color scale for off-diagonal cells: light = 0, dark = the maximum pair score (0.162). The diagonal is 1 by definition.

<table>
<thead><tr><th></th><th>assets</th><th>cert</th><th>configbp</th><th>docs</th><th>bugs</th><th>quantum</th><th>advisories</th><th>hardening</th><th>sw-conf</th></tr></thead>
<tbody>
<tr><th>assets</th><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><th>cert</th><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><th>configbp</th><td style="background:#fcd3a7;color:#1f2937;text-align:center;padding:6px 8px;">0.004</td><td style="background:#ebb88d;color:#1f2937;text-align:center;padding:6px 8px;">0.031</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><th>docs</th><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td><td></td><td></td></tr>
<tr><th>bugs</th><td style="background:#fad0a4;color:#1f2937;text-align:center;padding:6px 8px;">0.007</td><td style="background:#e9b58a;color:#1f2937;text-align:center;padding:6px 8px;">0.034</td><td style="background:#e2aa80;color:#1f2937;text-align:center;padding:6px 8px;">0.045</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td><td></td></tr>
<tr><th>quantum</th><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td><td></td></tr>
<tr><th>advisories</th><td style="background:#bf704a;color:#ffffff;text-align:center;padding:6px 8px;">0.102</td><td style="background:#f0c195;color:#1f2937;text-align:center;padding:6px 8px;">0.022</td><td style="background:#db9e75;color:#1f2937;text-align:center;padding:6px 8px;">0.057</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#c77e57;color:#1f2937;text-align:center;padding:6px 8px;">0.089</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td><td></td></tr>
<tr><th>hardening</th><td style="background:#fdd5a8;color:#1f2937;text-align:center;padding:6px 8px;">0.002</td><td style="background:#d89a71;color:#1f2937;text-align:center;padding:6px 8px;">0.061</td><td style="background:#b15935;color:#ffffff;text-align:center;padding:6px 8px;">0.125</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#cf8a62;color:#1f2937;text-align:center;padding:6px 8px;">0.077</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#d08c64;color:#1f2937;text-align:center;padding:6px 8px;">0.074</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td><td></td></tr>
<tr><th>sw-conf</th><td style="background:#f6ca9e;color:#1f2937;text-align:center;padding:6px 8px;">0.013</td><td style="background:#dda278;color:#1f2937;text-align:center;padding:6px 8px;">0.053</td><td style="background:#ebb88d;color:#1f2937;text-align:center;padding:6px 8px;">0.031</td><td style="background:#fad0a3;color:#1f2937;text-align:center;padding:6px 8px;">0.007</td><td style="background:#9a3412;color:#ffffff;text-align:center;padding:6px 8px;">0.162</td><td style="background:#f4f4f5;color:#6b7280;text-align:center;padding:6px 8px;">0.000</td><td style="background:#db9f75;color:#1f2937;text-align:center;padding:6px 8px;">0.056</td><td style="background:#c1744e;color:#ffffff;text-align:center;padding:6px 8px;">0.099</td><td style="background:#374151;color:#fff;font-weight:500;text-align:center;padding:6px 8px;">1.000</td></tr>
</tbody>
</table>

Highest off-diagonal pairs:

| Pair | Jaccard |
| --- | ---: |
| priority-bugs × software-conformance | 0.162 |
| configbp × security-hardening | 0.125 |
| assets × security-advisories | 0.102 |
| security-hardening × software-conformance | 0.099 |
| priority-bugs × security-advisories | 0.089 |

`documentation` and `quantum-readiness` have Jaccard 0 with almost every other agent. Their trigger mass does not sit on the same questions as the other supporting agents.
