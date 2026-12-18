# Module 1 · How AI chooses words

## Your workshop data

| Shared data | How many? | Where to find it | What you’ll use it for |
|---|---:|---|---|
| Fictional clinical notes | 24 notes | `data/clinical_notes.jsonl` | Predict text, rewrite a plan and check details against the original. |
| Questions with reference answers | 10 pairs | `data/qa_eval.jsonl` | Check whether an AI answer includes expected facts in Module 3. |
| Short reference articles | 12 articles | `data/kb/` | Find supporting passages and check answers in Modules 6 and 7. |

All three exercises open **note_000** automatically. Everyone has the same fictional case. You don’t need to create, upload or edit any data. Use these examples for learning only. Never enter real patient information.

| Detail | What the note says |
|---|---|
| Patient | Alex Garcia, age 43 |
| Visit | Routine blood pressure review |
| Home readings | Average of 142/82 mmHg |
| Medication | Losartan |
| Plan | Continue current therapy, reduce dietary salt and recheck in 3 months. |

## Before you run the code

To keep this page open, right-click a link and choose **Open link in new tab**.

1. Complete [installation](README.md) once. If your **HSPI-Workbench** command window already shows **(.venv)**, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day).
2. If your **lessons** folder only has one file starting with **01**, [download the updated ZIP](https://github.com/LayanSAG/HSPI-Workbench/raw/refs/heads/main/HSPI-Workbench.zip). Extract it separately. Copy the three files starting with **01** from the new **lessons** folder into your original **lessons** folder. Save any edits to the old temperature file before replacing it. Keep your existing environment.
3. For each exercise, read the question first. Click the copy button on its code box. Click inside the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Wait for **(.venv)** to return before running the next command.

## Exercise 1.1 · Predict the next token

**What you’ll do** · Give the model part of Alex’s note and ask it for just one token. A token can be a word, part of a word or punctuation.

**What you’ll test** · Can the model predict the next piece without seeing the ending? Write down your guess for “Denies chest ___” before you run the code.

```
python lessons/01.1_next_token.py
```

**Check your result** · Find **Unfinished note**, **Next token** and **Original ending**. Compare your guess and the model’s prediction with the first part of the original ending. A leading space inside the quotes is normal. Record whether each guess matched. What else could plausibly follow those words?

## Exercise 1.2 · Compare three temperatures

**What you’ll do** · Ask the model to rewrite Alex’s plan in one friendly sentence. The program sends the same request three times. Only **temperature**, a setting that controls how much the wording can vary, changes.

**What you’ll test** · Does the wording change while the three parts of the plan stay intact? Predict which setting will vary most when you repeat the exercise.

```
python lessons/01.2_temperature.py
```

**Check your result** · Read the three lines beginning with **temperature=**. Copy this table into your notes and fill it in. Mark any extra details too.

| Setting | Continued therapy? | Less salt? | Recheck in 3 months? | Wording that stood out |
|---|---|---|---|---|
| 0.0 | | | | |
| 0.7 | | | | |
| 1.2 | | | | |

Press **Up Arrow** once and **Enter** to repeat the command. Compare each setting with its own earlier reply. Higher temperatures allow more variation. Two replies can still be identical.

## Exercise 1.3 · Watch the reply stream in

**What you’ll do** · Send the same request at **0.0** again. This time the program displays pieces of the reply as they arrive. This is called **streaming**.

**What you’ll test** · Can you start reading before the full answer arrives? Watch the command window as soon as you press **Enter**.

```
python lessons/01.3_streaming.py
```

**Check your result** · Look for **Streaming reply** and **Text pieces received**. Write down the count. If the sentence appeared almost instantly, the count still tells you how many nonempty pieces arrived. A piece can contain more than one token. Compare the completed sentence with your **0.0** reply and check all three plan details again.

**Before moving on** · Which exercise changed how much text the model generated, which changed how it chose words, and which changed when you saw them?

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Installation](README.md) · [Workshop menu](README.md#in-class) · [Next module](Module-02.md)


