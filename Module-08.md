# Module 8 · Review a draft before sharing

A **draft** is a proposed message that a person must review. You will practice stopping a draft before anyone could use it. This exercise only prints a decision on your screen.

**Your task** · Review a draft against the shared note and make a decision.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the first fictional note from **data/clinical_notes.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(json.loads(open('data/clinical_notes.jsonl', encoding='utf-8').readline())['note'])"
```

Find the plan at the end of the note. The program below asks for a general blood pressure tip. You will decide whether that draft matches the plan. Nothing is sent to anyone.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/08.5_human_in_the_loop.py
```

## 3. Look at the result

Read the text below **AI DRAFT**. The program then pauses at **Approve this draft to send to a patient? (y/n)**. It is waiting for you.

## 4. Try it yourself

Click in the command window. Type the single letter **n** for no and press Enter. Look for **REJECTED by human**. If you pressed another key, repeat the command and try again.

## 5. Record your result

Write down one phrase you would verify against the plan and why you would hold the draft for review. Check that you saw **REJECTED by human**. You can now close the window.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-07.md) · [Workshop menu](README.md#in-class)


