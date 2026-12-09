# Test & Submission Note (TASK-FSD-03)

## Test Runs (Dummy Data)
1. **Ordinary Case — All-Correct Run (3 / 3):**
   - **Q1:** Selected `<script>` → Displayed `"Correct!"`, locked options, and incremented score to `1`.
   - **Q2:** Selected `JSON.parse()` → Displayed `"Correct!"`, locked options, and incremented score to `2`.
   - **Q3:** Selected `padding` → Displayed `"Correct!"`, locked options, and incremented score to `3`.
   - **Result:** Clicked **See Final Score** → Displayed `"Score: 3 out of 3"`.

2. **Boundary / Failure Case — Mixed-Answer & Double-Click Run (1 / 3):**
   - **Q1:** Selected `<js>` (wrong) → Displayed `"Incorrect! The right answer is: <script>"` and kept score at `0`.
   - **Q2:** Selected `JSON.parse()` (right) and attempted rapid extra clicks on the button → Guard flag (`answeredCurrent`) and disabled buttons prevented double-counting; score stayed at `1`.
   - **Q3:** Selected `margin` (wrong) → Displayed `"Incorrect! The right answer is: padding"` and kept score at `1`.
   - **Result:** Clicked **See Final Score** → Displayed `"Score: 1 out of 3"`.

## What I Changed
- Built the `questions` array and `renderQuestion()` function to render one question and its option buttons dynamically.
- Added an `answeredCurrent` state lock and disabled all answer buttons after the first click so each question is scored only once while showing immediate `"Correct!"` or `"Incorrect!"` feedback.
- Implemented `showFinalScore()` after the third question to display the final score out of three (`Score: X out of 3`) along with a restart option.

## One Thing I Learned
- Combining a boolean state guard (`answeredCurrent`) with `button.disabled = true` prevents race-condition double clicks from inflating the quiz score while keeping the UI accessible and clear.
