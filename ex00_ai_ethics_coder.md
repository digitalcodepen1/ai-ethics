# Exercise 00: Learning to Use AI Ethically as a Coder

# Objective: Understand the fundamental difference between using AI to get answers vs. using AI to learn and develop irreplaceable skills.
- Part A: The Critical Distinction

- Read and reflect: AI can already code. It can generate functions, debug syntax, and implement algorithms in seconds. This means:

- If your only skill is writing code that AI can write, you are already replaceable. The question is not whether to use AI. The question is how to use it.

1. Write down your honest answers:

    How have you used AI for coding so far?
- My solution:
I've been using AI as learning amplifier.

    Do you ask AI for solutions before trying yourself?
- My solution:
No

    Can you explain code you've submitted without AI's help?
- My solution:
onlyA

    What would happen if AI was suddenly unavailable during an exam or interview?
- My solution:
Nothing bad will happen since it is just a learning amplifier for me.

2. Identify your current pattern: Which learner are you now? Learner A: "AI is my answer generator"

    Asks: "Write a function that does X"

    Copies code without reading carefully

    Moves on once it works

    Cannot explain how the code works

Learner B: "AI is my learning amplifier"

    Attempts the problem first

    Asks: "Why does this approach work? What are the trade-offs?"

    Tests understanding by explaining concepts

    Uses AI to explore deeper, not to avoid thinking

- My solution:
I'm learner B.

3. Write a brief paragraph: Where are you now, and where do you want to be?

- My solution:
I'm currently learning coding, and i wish to become a learner that will be able to solve problems when they arise, i also want to be a learner that is innovative.

- Part B: The Wrong Way vs. The Right Way

- Challenge: Implement a simple function to check if a string is a palindrome.

- Track A — The Wrong Way (observe but DO NOT do this):

    Immediately ask AI for the function

    Copy the code

    Test it, submit it, move on

- Why this fails: You learn nothing, can't handle variations, can't explain your code, and train yourself to be dependent.

- Track B — The Right Way (DO THIS): Step 1: Attempt independently

    Write pseudocode for a palindrome check

    Implement your solution in Python

    Test with examples: racecar, hello, A man a plan a canal Panama

    Debug any issues yourself

    Add comments explaining your logic

- My solution:

psuedocode: CheckForPalindrome
BEGIN:
define a function is_palindrome(word)
join the words by ignoring the space and treating capital letter as small letter
    SET reversed_word TO the reverse of the word

    IF reversed_word is equal to the word RETURN TRUE
    ELSE RETURN FALSE
    END


```python
#Implementing
def is_palindrome(word):
    clean_word = "".join(word.lower().split())
    reversed_word = [::-1]
    if reversed_word == clean_word:
        return True
        else:
            return False
```
```python
#Testing
print(is_palindrome("racecar"))
print(is_palindrome("hello"))
print(is_palindrome("A man a plan a canal Panama"))
```
```python
# Declaring a is_lindrome function that accepts a word
def is_palindrome(word):
    # joining the word by ignoring the space and treating capital letters as small letter
    clean_word = "".join(word.lower().split())
    # i declared a reversed_string variable that reverse the initial word
    reversed_word = [::-1]
    # I compared the reversed_string with the initial word
    if reversed_word == word:
        # i return True if my condition if my contion is met
        return True
        else:
            # I return False if otherwise
            return False
```

- Step 2: Strategic AI use After you have a working solution, ask AI:

"I wrote a function to check palindromes. Here's my approach: [paste YOUR code]

    What's the time complexity?

    What edge cases am I missing?

    Alternatives and trade-offs?

    How does it perform on very long strings?"

- AI response:
Good 🔥 this is how interview-style thinking starts.

First, let me quickly fix your function, because there are small errors:

### ❌ Issues in your code

1. Typo: `is_alindrome` → should be `is_palindrome`
2. `reversed_word = [::-1]` → this is invalid
3. Indentation error in `else`

### ✅ Corrected Version

```python
def is_palindrome(word):
    clean_word = "".join(word.lower().split())
    reversed_word = clean_word[::-1]

    if reversed_word == clean_word:
        return True
    else:
        return False
```

Even cleaner:

```python
def is_palindrome(word):
    clean_word = "".join(word.lower().split())
    return clean_word == clean_word[::-1]
```

---

# Now let’s answer your deeper questions 👇

---

# 1️⃣ What’s the Time Complexity?

Let **n = length of the input string**

### Step-by-step cost:

* `word.lower()` → O(n)
* `.split()` → O(n)
* `"".join(...)` → O(n)
* `clean_word[::-1]` → O(n)
* Comparison → O(n)

So total:

> ✅ **Time Complexity = O(n)**

Because everything is linear and done once.

---

# 2️⃣ What Edge Cases Are You Missing?

Right now, your code:

```python
clean_word = "".join(word.lower().split())
```

Only removes spaces.

### ⚠ Missing cases:

1. Punctuation
   `"Madam, I'm Adam"` → will NOT work correctly.

2. Special characters
   `"A man, a plan, a canal: Panama"`

3. Numbers mixed with symbols

4. Empty string
   `""` → Should return `True` (technically palindrome)

5. One character
   `"a"` → Should return `True`

---

### Better cleaning approach:

```python
clean_word = "".join(c.lower() for c in word if c.isalnum())
```

This removes:

* Spaces
* Punctuation
* Symbols

---

# 3️⃣ Alternatives & Trade-offs

## ✅ Method 1: Reverse and Compare (Your Method)

```python
clean_word == clean_word[::-1]
```

✔ Simple
✔ Readable
❌ Uses extra memory for reversed string

Space complexity: **O(n)**

---

## ✅ Method 2: Two-Pointer Technique (More Efficient)

```python
def is_palindrome(word):
    clean_word = "".join(c.lower() for c in word if c.isalnum())
    
    left = 0
    right = len(clean_word) - 1

    while left < right:
        if clean_word[left] != clean_word[right]:
            return False
        left += 1
        right -= 1

    return True
```

### Why better?

✔ Still O(n) time
✔ Only O(1) extra space
✔ No reversed copy created

This is more memory-efficient.

---

## ✅ Method 3: No Extra String (Most Optimal for Large Data)

Even better — don’t build `clean_word` at all:

```python
def is_palindrome(word):
    left = 0
    right = len(word) - 1

    while left < right:
        if not word[left].isalnum():
            left += 1
        elif not word[right].isalnum():
            right -= 1
        elif word[left].lower() != word[right].lower():
            return False
        else:
            left += 1
            right -= 1

    return True
```

### Why this is best:

✔ O(n) time
✔ O(1) space
✔ No new string created
✔ Works for very long strings

This is interview-level solution.

---

# 4️⃣ How Does It Perform on Very Long Strings?

Let’s say n = 10 million characters.

### Your Version:

* Creates cleaned string → O(n) memory
* Creates reversed copy → another O(n) memory
* So total memory ≈ 2n

For very large inputs:
⚠ Can use a lot of memory.

---

### Two-pointer version:

* No extra string
* Only a few variables

Memory stays constant.

Much better for:

* Large text files
* Streaming input
* Memory-sensitive systems

---

# Final Summary

| Method                        | Time | Space | Best For                  |
| ----------------------------- | ---- | ----- | ------------------------- |
| Reverse & Compare             | O(n) | O(n)  | Simple cases              |
| Two Pointer (clean first)     | O(n) | O(n)  | Cleaner structure         |
| Two Pointer (no clean string) | O(n) | O(1)  | Large inputs / interviews |

---

If you want, I can now:

* Benchmark them conceptually
* Or explain why string slicing costs O(n)
* Or show how Python handles slicing internally

You're thinking like a real developer now 👏🔥


- Step 3: Reflection

    What did you learn by struggling first?
    - my solution: 
    i learn how to atempt question without using AI.

    How is your understanding different than if you'd just asked for the solution?
    - My solution: 
    My understanding become wider.

    Can you now implement similar functions (reverse a string, find duplicates) without AI?
    -my solution:
    yes.

    What mental model did you build?

- Part C: Testing Your Understanding

- Without using AI, complete these variations:

    Ignore spaces and punctuation

    Make it case-insensitive

    Return the position where the string stops being a palindrome (if not a palindrome)

    -my solution:
```python
def is_palindrome(word):
    structured_word = "".join(word.lower().split())
    return structured_word == structured_word[::-1]
```

- Then use AI strategically:

"I modified my palindrome function to handle these cases: [show your modifications] Did I miss any edge cases? How could I make this more efficient?"

- AI response:
Good improvement 👏 — this is cleaner and more Pythonic.

```python
def is_palindrome(word):
    structured_word = "".join(word.lower().split())
    return structured_word == structured_word[::-1]
```

Now let’s analyze it properly.

---

# ✅ Did You Miss Any Edge Cases?

### 1️⃣ Punctuation (Still Missing)

Your function removes **spaces only**, not punctuation.

Example:

```python
"A man, a plan, a canal: Panama"
```

Your cleaned version becomes:

```
"aman,aplan,acanal:panama"
```

That will return `False` ❌
But logically it *should* return `True`.

---

### 2️⃣ Special Characters

```
"Madam, I'm Adam"
```

Still fails because of:

* Comma
* Apostrophe

---

### 3️⃣ Numbers

If the string contains numbers, your function handles them fine:

```
"12321"
```

Works ✅

---

### 4️⃣ Empty String

```
""
```

Returns `True` — which is correct (empty string is a palindrome).

---

### 5️⃣ One Character

```
"a"
```

Returns `True` — correct.

---

# 🚀 Better Cleaning Version

If you want to ignore everything except letters and numbers:

```python
def is_palindrome(word):
    structured_word = "".join(
        c.lower() for c in word if c.isalnum()
    )
    return structured_word == structured_word[::-1]
```

Now it handles:

* Spaces
* Punctuation
* Symbols
* Mixed cases

This is production-ready.

---

# ⚡ How Could You Make It More Efficient?

Your current version:

* Creates a cleaned string → O(n)
* Creates reversed copy → O(n)
* Compares → O(n)

### ⏱ Time Complexity: O(n)

### 📦 Space Complexity: O(n)

---

## 💡 More Efficient Version (Two-Pointer, No Extra String)

This avoids creating new strings:

```python
def is_palindrome(word):
    left = 0
    right = len(word) - 1

    while left < right:
        if not word[left].isalnum():
            left += 1
        elif not word[right].isalnum():
            right -= 1
        elif word[left].lower() != word[right].lower():
            return False
        else:
            left += 1
            right -= 1

    return True
```

### Why this is more efficient:

✔ Still O(n) time
✔ But now O(1) extra space
✔ No reversed string created
✔ Better for very long inputs

---

# 📊 Performance on Very Long Strings

If input size = 10 million characters:

Your version:

* Builds full cleaned string
* Builds reversed copy
* Uses significant memory

Two-pointer version:

* Only uses a few variables
* Memory stays constant

For large-scale systems → two-pointer wins.

---

# 🧠 Trade-Off Summary

| Version           | Readability | Speed | Memory | Best For                  |
| ----------------- | ----------- | ----- | ------ | ------------------------- |
| Reverse & Compare | Very High   | Fast  | O(n)   | Small/Medium inputs       |
| Two Pointer       | Medium      | Fast  | O(1)   | Large inputs / interviews |

---

# 🎯 Final Answer (Short Version)

You missed:

* Punctuation
* Special characters

To improve:

* Use `isalnum()` filtering
* Or switch to a two-pointer approach for better memory efficiency

---

If you want, I can now explain the hidden cost of `[::-1]` internally in CPython — that’s where real deep understanding starts.

- Part D: The Fairness Contract

- Create ex00_ai_ethics_coder.md with a personal code of ethics for AI use in learning:

    I will use AI when:

    After I've attempted a problem for at least 20 minutes

    To understand why my solution works/doesn't

    To explore alternatives after I have a working solution

    [add your rules]

    I will NOT use AI when:

    I haven't tried the problem myself

    I'm taking an assessment or test

    I need to build fundamentals

    [add your rules]

    I know I'm using AI fairly when:

    I can explain my code without looking at AI's response

    I could solve similar problems without AI

    I feel more confident in my abilities

    [add your rules]

- Sign and date this contract.

- my solution:
 I will use AI when:

    After I've attempted a problem for at least 20 minutes

    To understand why my solution works/doesn't

    To explore alternatives after I have a working solution

I will NOT use AI when:

    I haven't tried the problem myself

    I'm taking an assessment or test

    I need to build fundamentals

I know I'm using AI fairly when:

    I can explain my code without looking at AI's response

    I could solve similar problems without AI

    I feel more confident in my abilities

Mustapha Wasiu
12/02/2026

- Part E: Real-World Scenario Analysis

    Interview: "Explain how you'd implement a caching system." If you always relied on AI, can you answer?

    Production bug at 2 AM: AI is unavailable. Can you debug code you don't fully understand?

    New tech with little documentation: If you never learned to read docs and experiment, what happens?

    -my solution:
    1. In an Interview I were asked to explain a caching system design. If I were always relied on AI to design systems i won't be able to explain it.

    2. I won't be able to debug it because it is a code generated by AI, except if i had studied the generated code.

    3. I will read the official document for the new technology, i will go true the library, i check the social media platform for informationconcerning the library.

- Write a paragraph: How does using AI fairly now prepare you for these scenarios?

- Reflection:
Using AI fairly today prepares me to be able to attend to real-world challenges by myself. It also prepare me to be able to comeup with innovative ideals on solving problems.

- Part F: Building Irreplaceable Skills

- Rate yourself 1–5 and write an improvement plan for your lowest area:

|   Problem decomposition | 4/5 |

|    Systems thinking      | 4/5 |

|   Critical evaluation    | 4/5 |

|   Debugging mindset      | 4/5 |

|   Conceptual understanding (the "why") | 4/5 |

- Action plan: 3 specific actions this week to improve it without outsourcing thinking to AI.

-the 3 specific actions: 
1. I will firstly have the mindset to improve myself.
2. I do research on how to improve myself.
3. I will implement the output of my research.

