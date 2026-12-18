# Module 2 · Turn a note into labeled fields

A computer can sort a note into labeled boxes, much like a form. **JSON** is a way to write those labels and values as text.

**Your task** · Turn a fictional note into a form and check each value yourself.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the first fictional note from **data/clinical_notes.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(json.loads(open('data/clinical_notes.jsonl', encoding='utf-8').readline())['note'])"
```

Write down the age, medicine and blood pressure before you see the AI response. The program below reads this same note, called **note_000**, automatically.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/02.4_structured_json.py
```

## 3. Look at the result

Find **Shared example note_000**. That is the original note. Below it, look for the labels `age`, `medications`, `blood_pressure` and `condition` between curly brackets.

## 4. Try it yourself

Compare the values with the original note. It gives **43**, **losartan** and **142/82**. If a label is missing or a value differs, mark it for discussion. Look for evidence for the condition in the note itself.

## 5. Record your result

Record one value copied directly from the note. Check whether the condition appears word for word or was inferred. Mark any missing or unsupported field.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-01.md) · [Workshop menu](README.md#in-class) · [Next module](Module-03.md)


