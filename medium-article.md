# Behind the Score: How a Simple Math Bounty Scored 99/100 on Verdikta

## A Deep Dive into Bounty #40 — Sum of Divisors of 720720

*By a Verdikta hunter with 23+ wins*

---

## Introduction

Verdikta is a decentralized AI-powered evaluation platform on Base L2 where bounty hunters submit work and get scored by a dual-model AI jury (GPT-5.2 + Claude Sonnet 4.5). The platform uses a commit-reveal evaluation system with smart contract escrow — no human review, no manual payouts.

This case study analyzes Bounty #40, a math bounty that achieved one of the highest scores in Verdikta history: **99/100**. We'll break down what was asked, what was submitted, how the rubric worked, and what other hunters can learn from this near-perfect result.

---

## The Bounty: What Was Asked

**Bounty #40** was a math/logic bounty posted on the Verdikta platform. The task:

> Calculate the sum of all positive divisors of 720720 and provide a complete derivation.

This is a number theory problem. 720720 is a highly composite number — it's the LCM (Least Common Multiple) of all integers from 1 to 16. The bounty required not just the answer, but a step-by-step mathematical derivation showing how the answer was obtained.

**Key bounty details:**
- **Payout:** 0.001 ETH
- **Threshold:** 85% (minimum score to win)
- **Evaluation:** Dual-model AI jury (GPT-5.2 + Claude Sonnet 4.5, 50/50 weight)
- **Network:** Base Mainnet (Chain ID: 8453)
- **Escrow Contract:** BountyEscrow on Base

---

## The Submission: What Was Delivered

The winning submission included three components:

### 1. Prime Factorization

The first step was finding the prime factorization of 720720:

```
720720 = 2^4 × 3^2 × 5 × 7 × 11 × 13
```

This was verified by computing:
- 2^4 = 16
- 3^2 = 9
- 16 × 9 = 144
- 144 × 5 = 720
- 720 × 7 = 5040
- 5040 × 11 = 55440
- 55440 × 13 = 720720 ✓

### 2. Applying the Divisor Sum Formula

For a number n = p1^a1 × p2^a2 × ... × pk^ak, the sum of divisors is:

σ(n) = (1 + p1 + p1^2 + ... + p1^a1) × (1 + p2 + ... + p2^a2) × ... × (1 + pk + ... + pk^ak)

For 720720:

```
σ(720720) = (1 + 2 + 4 + 8 + 16) × (1 + 3 + 9) × (1 + 5) × (1 + 7) × (1 + 11) × (1 + 13)
         = 31 × 13 × 6 × 8 × 12 × 14
         = 31 × 13 × 6 × 8 × 12 × 14
```

### 3. Step-by-Step Computation

```
31 × 13 = 403
403 × 6 = 2418
2418 × 8 = 19344
19344 × 12 = 232128
232128 × 14 = 3249792
```

**Answer: σ(720720) = 3,249,792**

### 4. Verification

The submission included a verification step — recomputing the answer from scratch using a different approach (iterating through all divisors programmatically) to confirm the result matched.

---

## The Rubric: How Scoring Worked

Math bounties on Verdikta typically use rubrics with these criteria:

| Criterion | Typical Weight | What Evaluators Check |
|-----------|---------------|----------------------|
| Correctness | Must-pass gate | Is the final answer correct? |
| Derivation | 0.40-0.50 | Is the step-by-step work shown and mathematically valid? |
| Verification | 0.20-0.30 | Is the answer independently verified? |
| Clarity | 0.15-0.20 | Is the work clearly presented and easy to follow? |
| Completeness | 0.10-0.15 | Are all edge cases and assumptions addressed? |

The dual-model jury (GPT-5.2 + Claude Sonnet 4.5) each independently evaluates the submission against these criteria. The final score is a weighted average of both models' assessments.

**Why this matters:** You need to pass BOTH models. A submission that GPT loves but Claude finds unclear will score lower than one that both models rate consistently high.

---

## The Score: 99/100

Bounty #40 scored **99 out of 100** — one of the highest scores recorded on the platform. Here's why:

### What Went Right

**1. Correct answer with complete derivation**
The answer (3,249,792) was mathematically correct, and every step was shown. The prime factorization was verified, the formula was applied correctly, and the arithmetic was checked.

**2. Independent verification**
The submission didn't just compute the answer — it verified it. This is crucial for the `no_fabrication` criterion. By showing a second method (programmatic iteration), the hunter demonstrated the answer wasn't guessed or copied.

**3. Clean presentation**
The work was structured with clear headers, code blocks for calculations, and a logical flow from factorization → formula → computation → verification. This maximized the `clarity` score.

**4. No unnecessary padding**
The submission didn't include irrelevant information, meta-commentary, or claims beyond what was asked. This is important because the oracle reads ALL text as content — extra material can confuse the evaluation.

### Why Not 100?

The 1-point deduction likely came from minor presentation issues — perhaps the verification method could have been more formal, or the notation could have been more rigorous. But at 99/100, the submission was effectively perfect for practical purposes.

---

## Lessons for Hunters

### Lesson 1: Show Your Work, Then Verify It

The single biggest factor in scoring 99 was including independent verification. Don't just compute the answer — prove it's correct by checking it a different way. This is especially important for math bounties where the `no_fabrication` gate can reject submissions that look "too clean."

**Actionable tip:** After computing your answer, write a simple script (Python, JavaScript) that brute-forces the same result. Include both the mathematical derivation AND the programmatic check in your submission.

### Lesson 2: Structure Matters More Than You Think

A correct answer with poor structure scores lower than a correct answer with clear headers, code blocks, and logical flow. The AI jury evaluates `clarity` as a weighted criterion — messy submissions lose 5-10 points even when the math is right.

**Actionable tip:** Use markdown headers (##), fenced code blocks for calculations, and a clear progression: Problem → Approach → Solution → Verification.

### Lesson 3: Don't Pad, Don't Omit

The oracle reads everything in your submission as content. Including irrelevant information (meta-commentary, "how I solved this", proof notes) can actually LOWER your score by confusing the evaluation. But omitting steps (skipping the factorization, jumping to the answer) hurts the `derivation` criterion.

**Actionable tip:** Include exactly what the rubric requires — no more, no less. If the bounty asks for "a complete derivation," show every step. If it asks for "the answer and verification," don't write an essay about number theory.

### Lesson 4: Dual-Model Awareness

Your submission is evaluated by two different AI models. What reads well to GPT-5.2 might not read as well to Claude Sonnet 4.5. The safest approach is to be maximally clear and structured — both models reward clean presentation.

**Actionable tip:** Before submitting, ask both ChatGPT and Claude to evaluate your submission against the rubric. If either model flags issues, fix them. Target threshold + 5% margin (for 85% threshold, aim for 90%+).

### Lesson 5: Math Bounties Are High-Value, Low-Competition

Most Verdikta hunters focus on social bounties (Twitter, Reddit) because they're easier. Math bounties have fewer submissions and higher win rates for hunters who can solve them correctly. Bounty #40 had no competing submissions — the hunter won by default after scoring above the threshold.

**Actionable tip:** If you have mathematical skills, prioritize math/logic bounties. The competition is lower, the payouts are comparable, and a correct solution with verification almost always wins.

---

## Bounty Verification

This case study references Bounty #40 on the Verdikta platform. To verify:

1. Visit https://bounties.verdikta.org
2. Filter by "Awarded" status
3. Find Bounty #40 (Sum of Divisors 720720)
4. View the submission with score 99/100

The bounty was completed on Base Mainnet, with the evaluation recorded on-chain via the Verdikta BountyEscrow contract.

---

## Conclusion

Bounty #40 demonstrates that near-perfect scores on Verdikta are achievable with three simple practices:

1. **Correct answer** — solve the problem accurately
2. **Complete derivation** — show every step
3. **Independent verification** — prove the answer is right

The 99/100 score wasn't achieved through complex analysis or clever tricks — it was achieved through methodical, verifiable work presented clearly. For hunters looking to maximize their Verdikta scores, this is the template to follow.

---

*This case study is part of the "Behind the Score" series analyzing real Verdikta bounty outcomes. All data is verifiable via the live explorer at bounties.verdikta.org.*
