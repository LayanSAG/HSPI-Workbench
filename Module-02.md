# Module 2 · Turn a note into labeled fields

A computer can sort a note into labeled boxes, much like a form. **JSON** is a way to write those labels and values as text.

**With your instructor** · Compare a plain request, a request with rules and a request with examples. Then watch the instructor give two models the same question. Which answer expresses more uncertainty?

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Get ready

Use the command window from installation. If you see **(.venv)** and can type, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day). Use fictional examples only. Never enter real patient details or use replies for care.

You will use the same fictional note as everyone else. The computer opens it for you. Look for the person’s age, medicine and blood pressure.

## 2. Run the activity

Copy the entire line below. Click in the command window, paste it and press **Enter**. Use **Ctrl+V** on Windows, **Ctrl+Shift+V** on Linux or **Command+V** on Mac. The instructions are already written for you.

```
python lessons/02.4_structured_json.py
```

## 3. Look at the result

Find **Shared example note_000**. That is the original note. Below it, look for the labels `age`, `medications`, `blood_pressure` and `condition` between curly brackets.

## 4. Try it yourself

Compare the values with the original note. It gives **43**, **losartan** and **142/82**. If a label is missing or a value differs, mark it for discussion. Look for evidence for the condition in the note itself.

## 5. Finish

Identify one detail copied directly and one that might have been inferred. A tidy form can still contain errors.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. Show the instructor the module number and the last error line. The wording of AI replies can vary across laptops.

[Previous module](Module-01.md) · [Workshop menu](README.md#in-class) · [Next module](Module-03.md)


