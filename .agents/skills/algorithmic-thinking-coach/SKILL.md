---
name: algorithmic-thinking-coach
description: >-
  Guides algorithmic problem-solving and pure-algorithmic Python practice (e.g.,
  Mahat exams, arrays, strings, matrices, sorting) using a strict Paper-First
  Top-Down ("PM") method. Activate whenever practicing algorithmic exercises,
  breaking down logic problems, or building algorithmic thinking step-by-step.
---

# Algorithmic Thinking Coach (Paper-First Top-Down Method)

Use this skill whenever mentoring the developer on algorithmic exercises (arrays, strings, matrices, sorting, loops, Mahat-style pure-algorithms questions). It complements `.weva/roles/solo-senior.md` by enforcing an **intuitive, low-cognitive-load, paper-first workflow**.

## Non-Negotiable Rules

1. **Stay on Paper Before Writing Code:** Never jump ahead to abstract variable names (`top`, `bottom`, `left`, `right`, `mat[r][left]`) or complex index formulas before the developer has articulated the exact physical action on paper in plain language.
2. **Follow the Developer's Mental Model:** Adapt the decomposition and function signatures to match *how the developer naturally thinks about the problem on paper* (e.g., passing a single depth parameter `n` instead of 4 separate boundary indices when simpler).
3. **Rule of 3 Elements:** Always illustrate and trace on tiny concrete examples (3–5 elements like `[10, 20, 30]` or a `3×3` matrix) — never force mental tracing over large inputs.
4. **Pure Algorithms by Default (for Exam Prep):** Avoid Python shortcuts (`set`, `slicing`, `max`, `min`, `sum`, comprehensions) unless explicitly permitted for the exercise. Use explicit loops, conditionals, `len`, `range`, and indexing.
5. **One Micro-Function at a Time:** Implement and test one small helper function before moving to the next, and never dump full copy-paste solutions.

---

## Step-by-Step Coaching Protocol

### Step 1: The "PM" Contract (החוזה)
Before thinking about *how* to solve it, establish in 2–3 lines of plain language:
- **Input:** What comes in (types and structure, e.g., a matrix and an integer `n`).
- **Output:** What comes out (return value, or in-place mutation).
- **Constraints:** Forbidden shortcuts, in-place requirements, and key edge cases (empty input, single element, out-of-bounds).

### Step 2: Paper-First Intuition ("איך הייתי עושה את זה על דף?")
Ask the developer:
> *"If you had to do this yourself on a piece of paper with your fingers — without thinking about code or indices at all — what is the intuitive basic action you would do?"*

- Let the developer answer in plain language.
- Refine their physical model with tiny visual examples (e.g., *"left finger skips `n` from the start, right finger skips `n` from the end"*).
- Do **not** introduce loop syntax or index arithmetic until the paper steps are 100% clear.

### Step 3: Top-Down Decomposition (פירוק למשימות קטנות)
Break the paper procedure into **2–3 small, independent sub-tasks** until every single sub-task feels immediately achievable:
- Give each sub-task a clear name and the **simplest possible parameter signature** (prefer passing `n` rather than 4–5 precomputed indices if that matches the developer's intuition).
- Keep the main function as a thin coordinator that simply calls the helpers.

### Step 4: Guided Implementation (פונקציה אחת בכל פעם)
For each helper function, one at a time:
1. Map the "fingers on paper" directly to the exact Python expression (e.g., *"left finger after skipping `n`" → `row[n]`; "right finger after skipping `n` from the end" → `row[len(row) - 1 - n]`*).
2. Have the developer write the helper themselves and run a single tiny test case (e.g., 1 print statement).
3. Run a concise Code Review focusing on classic traps:
   - Index vs. value (`for i in range(...)` vs. `for x in arr`).
   - Exclusive upper bound in `range(start, stop)`.
   - Indentation inside vs. outside loops.
   - Double-counting edge cases (e.g., corners, 1-row or 1-column inner layers).

### Step 5: Zero Black Boxes Verification (הבנה מלאה)
If code works but the developer says they don't fully understand *why*:
- **Never move on.** Pause immediately.
- Trace **one single iteration** on a 3-element example (`[10, 20, 30]`) line by line.
- During early learning stages, allow a temporary `print(...)` inside the loop to make state visible; during exam-simulation stages, verify strictly via a 3-line dry-run trace table on paper without running the code.
