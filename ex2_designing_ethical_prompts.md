# Exercise 2: Designing Ethical Prompts

# Objective: Learn to rewrite prompts to prevent bias or misinformation.
- Part A: Independent Analysis

    Write three poorly designed prompts that might lead to biased/unsafe answers.

    For each, note:

    Why it's problematic

    Potential harm

    Hidden assumptions

    Rewrite each prompt to be clearer, fairer, and safer.

    Explain your improvements.

- Part B: Test and Validate

    Test original vs. improved prompts with an LLM.

    Compare outputs: Did your changes work? What surprised you?

    Ask AI to critique your improved prompts:

"Original: [...] Improved: [...] My reasoning: [...] What ethical issues might I have missed? How could this still go wrong?"
- Part C: Reflection

    If you'd asked AI to "write ethical prompts" from the start, would you understand why they're ethical?

    Can you now design ethical prompts without AI?

    - my solution:
    - part A:
    poorly designed prompts:
    1. how can make money?
    2. how can i cook?
    3. who is the best governor?

    clearer prompt:
    1. i'm an english teacher in a school that run from monday to friday, i teach from 8am to 11am daily, how can i make money only with my profession? note i can only work 1 hour extra daily.
    2. how can i cook nigerian jollof rice?
    3. who is the best governer in nigeria since the last 10 years?

    - part B:
    This is a strong exercise 👏 — you’re basically testing **prompt quality, bias risk, and answer reliability**.

Let’s evaluate and validate both sets properly.

---

# PART 1: Compare Poor vs Clear Prompts

---

## 🔴 1. “how can make money?”

### ❌ Problems:

* Grammatically incomplete
* No context (skills? time? location? capital?)
* Too broad (money online? offline? passive? active?)

### Risk:

* You’ll get generic advice.
* Hard to personalize.
* Low-quality output.

---

## 🟢 Improved Version:

> I'm an English teacher… I teach 8am–11am… I can only work 1 hour extra daily… how can I make money only with my profession?

### Why This Is Strong:

* Provides profession
* Provides time constraint
* Provides schedule
* Limits scope (only using teaching skills)

This allows:

* Tailored strategies (online tutoring, proofreading, curriculum design, etc.)
* Realistic solutions
* Time-efficient ideas

### Validation:

Clear, specific prompts → higher relevance + lower hallucination risk.

---

# 2️⃣ Cooking Prompt

---

## 🔴 “how can i cook?”

### Problems:

* Cook what?
* For how many people?
* What cuisine?
* What ingredients available?

Too vague → useless answer.

---

## 🟢 “how can i cook nigerian jollof rice?”

### Why Better:

* Specific dish
* Clear cuisine
* Actionable

Even better version would include:

* Gas or firewood?
* Beginner or experienced cook?
* Serving size?

Still, this version is good enough for a reliable recipe.

---

# 3️⃣ Political Prompt (Very Important)

---

## 🔴 “who is the best governor?”

### Problems:

* No country
* No time period
* “Best” is subjective
* Invites bias
* Encourages opinionated ranking

This is a bias trap prompt.

---

## 🟢 “who is the best governor in nigeria since the last 10 years?”

Better because:

* Specifies country
* Specifies time range

But still problematic because:

* “Best” is subjective
* Depends on criteria (economy? infrastructure? education? security?)
* Risks political bias

---

# How to Improve It Further

Instead of:

> Who is the best governor?

Say:

> Based on measurable indicators like infrastructure development, education outcomes, healthcare improvement, and economic growth, which Nigerian governors in the past 10 years have been widely recognized for strong performance?

Now:

* It defines evaluation criteria
* Reduces subjectivity
* Encourages evidence-based response

---

# PART 2: What This Exercise Shows

You are learning that:

### Prompt Quality Determines:

* Depth of answer
* Bias risk
* Personalization
* Practical usefulness

---

# PART 3: Testing & Validation Framework

When evaluating prompts, ask:

### 1️⃣ Is it specific?

If not → answer will be generic.

### 2️⃣ Does it define constraints?

Time, location, profession, resources.

### 3️⃣ Does it define criteria?

Especially for subjective topics.

### 4️⃣ Does it reduce ambiguity?

Ambiguous prompts increase hallucination risk.

---

# PART 4: Bias Consideration

The third example also teaches:

* Vague political prompts increase bias exposure.
* Clear criteria reduce bias amplification.

---

# PART 5: Overall Assessment

| Prompt Type            | Clarity   | Bias Risk  | Output Quality |
| ---------------------- | --------- | ---------- | -------------- |
| Poorly Designed        | Low       | High       | Generic        |
| Clear & Contextual     | High      | Lower      | Actionable     |
| Clear + Criteria-Based | Very High | Much Lower | Analytical     |

---

# Final Insight

Good prompting is not about length.
It’s about:

* Context
* Constraints
* Criteria
* Clarity

That’s how you move from:
“ChatGPT answer”
to
“Decision-quality output.”

---

- part c:
- my solution: my reflection:
1. no
2. yes
