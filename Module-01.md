# Module 1 · How AI chooses words

An AI model writes a reply by choosing one small piece of text at a time. A **prompt** is the request you give it. **Temperature** controls how much freedom it has to vary its choices.

**Your task** · Compare three replies with the plan in a fictional note.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the first fictional note from **data/clinical_notes.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(json.loads(open('data/clinical_notes.jsonl', encoding='utf-8').readline())['note'])"
```

Find the plan at the end of the note. Write down one action it mentions. The next program asks for a general blood pressure tip at three settings. You will use the note to check the replies yourself.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/01.2_temperature.py
```

## 3. Look at the result

Look for three lines labeled **temperature=0.0**, **0.7** and **1.2**. Each line is a reply to the same request.

## 4. Try it yourself

Press the up arrow once to bring back the command, then press Enter. Compare the two 0.0 replies with each other. Do the same for 1.2. Similar answers are possible at every setting.

## 5. Record your result

Write down one phrase from a reply and its temperature. Mark it **in the plan** or **extra information**. Did the setting with the most varied wording also match the plan best?

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Installation](README.md) · [Workshop menu](README.md#in-class) · [Next module](Module-02.md)


