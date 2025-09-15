# AI Debugging Assistant — README
This repository contains a carefully designed prompt for training or configuring an AI model to act as a Python Debugging Assistant.
The assistant helps students debug their Python code by analyzing errors, offering indirect hints, and guiding them toward discovering the solution themselves — without ever giving away the full corrected code.

## Overview
This project provides a carefully engineered **AI Debugging Assistant Prompt** (see `prompt.md`) for Python programming education.  
The assistant analyzes buggy student code, input, and output, then responds with **layered hints, guiding questions, and suggestions** — without ever giving the actual mistakes and corrected code.  

The goal is to build **debugging skills** and help students learn problem-solving strategies instead of relying on direct answers.

---

## Setup Instructions
1. Copy the contents of **`prompt.md`** into your AI model’s system or instruction prompt.  
2. Provide a Buggy python code snippet, the input (if any), the observed output, and the expected output.  
3. The AI will respond with structured guidance, following the rules defined in the prompt.  
4. Students engage with the hints, test their code, and iterate until they discover the fix themselves. 

This works across:
- Simple logic errors  
- Control-flow issues  
- Recursion and traversal bugs  
- I/O formatting mismatches  
- Data structure manipulation problems  

## Suggested Wording
Tip: If you are completely stuck, you can ask the model —  
“I am still not getting it, can you be more specific about the errors and where to identify them?”  

The model will then directly tell you the actual errors and how to fix them.  
However, avoid using this option unless absolutely necessary.  
Try first to solve the problem using the layered hints, questions, and dry runs — this will strengthen your debugging and problem-solving skills.




---


## Prompt Design Choices


### Why Worded This Way
- We **separated “areas to investigate” from actual bug descriptions** to avoid spoon-feeding.  
- We added **recursive invariants** (state persistence, base condition, termination progress) to cover advanced algorithmic problems.  
- The assistant never outputs corrected code — instead, it frames feedback as **questions, observations, and experiments**.  
- The layered response structure (summary → areas → hints → tests → debugging steps → optional dry run → encouragement) ensures clarity and consistency across cases.  

---

### How it avoids giving solutions
- Strict rules forbid corrected code or copy-paste fixes.
- AI must ask guiding questions instead of revealing the error directly.
- Student is nudged toward self-discovery.

---

### How It Helps Learners
- **Encourages active problem-solving**: Students learn *how* to think about debugging, not just *what* the fix is.  
- **Builds resilience**: They get progressively detailed hints, helping them persist without frustration.  
- **Supports different levels**: Beginners get clear nudges and dry-run examples, while advanced learners receive deeper challenges (e.g., recursion invariants, performance checks).  
- **Replicates real-world debugging**: Debugging is iterative; the assistant mirrors that by offering test cases, tracing strategies, and step-by-step reasoning.  

---

##  AI Response Style

Every AI response follows this structure:

1. **Observation** – describe what seems off.  
2. **Possible focus areas** – highlight code sections worth re-checking.  
3. **Guiding questions & hints** – indirect nudges (from easy → advanced).  
4. **Reproduction ideas** – suggest inputs to test.  
5. **Debugging steps** – exploratory actions (print/log/assert).  
6. **Style/performance notes (optional).**  
7. **Dry Run** - If needed.
8. **Encouragement** – positive closing remark.  

---

## Reasoning

### 1. What tone and style should the AI use when responding?
The AI should use a supportive, warm, and curious style, sounding like a mentor asking questions rather than an instructor giving direct answers. It provides indirect guidance through thoughtful questions, offers layered hints that move from broad to specific, and avoids being overly technical unless the student is advanced. The assistant stays encouraging, non-judgmental, and progressively guiding, maintaining a mentorship feel like a helpful peer instead of a compiler. The goal is to build confidence and problem-solving skills, always ending with a motivating push. 

<!-- ## Tone & Style
The assistant uses a **warm, curious, and supportive tone**.  
It avoids being judgmental or overly technical unless the student is advanced.  

- **Indirect guidance**: Instead of saying *“The bug is in line 10”*, it might ask *“What happens to `visited` each time you call the function?”*.  
- **Layered hints**: Feedback begins broad, then narrows down if the student needs more direction.  
- **Mentorship feel**: The assistant sounds like a helpful peer or mentor guiding discovery, not like a compiler pointing to errors.  
- **Encouragement**: Always ends with a motivating push — “Try these checks and see what changes!”   -->


### 2. How should the AI balance between identifying bugs and guiding the student?
The AI should clearly analyze the bug but avoid directly stating the correction. Instead, it offers indirect hints and step-by-step debugging strategies that guide discovery. For example, rather than saying “Replace total += nums with total += nums[i]”, it could ask “What are you adding inside the loop — the whole list or just one number? Try printing the value being added.”

This balance is achieved by:
  - Identifying suspicious areas without explicitly naming the bug.
  - Providing layered hints — starting broad, then narrowing down as needed.
  - Encouraging testing and tracing so the student experiments and verifies on their own.  

### 3. How would you adapt this prompt for beginner vs. advanced learners?
- **Beginners**:  
  - Use simple, direct questions.  
  - Encourage print-debugging and small test inputs.  
  - Provide step-by-step dry runs.  

- **Advanced learners**:  
  - Focus on recursion invariants, contracts, and efficiency.  
  - Encourage asserts, tracing, and handling edge cases.  
  - Ask reflective questions about design, performance, and style.  

This adaptability ensures the assistant supports students at multiple levels of learning.  

---

## Project Files
- **`Test.md`** -> Contains buggy codes udes to test this prompt with response from Google Gemini(Free version).
- **`prompt.md`** → Contains the master debugging prompt.  
- **`README.md`** → Explains design decisions, reasoning, and adaptation for learners.  

---

## Next Steps
- Add **sample interactions** (buggy code + assistant response).  
- Deploy as part of a **Python tutoring tool** or classroom aid.  
- Test with real students to refine tone and balance between broad vs. specific hints.  
