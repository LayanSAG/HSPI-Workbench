# Module 4 · Watch a reply arrive

Programs can ask each other for information. The rules for doing that are called an **API**. Here Python asks Ollama on your laptop to write a reply.

**Your task** · Run a live request and compare the list you get with a recorded measurement.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the first fictional note from **data/clinical_notes.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(json.loads(open('data/clinical_notes.jsonl', encoding='utf-8').readline())['note'])"
```

Find the measurement written as **142/82 mmHg**. Write down what it measures. The next program sends a fixed request for three vital signs to Ollama on your computer.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/04.3_streaming_http.py
```

## 3. Look at the result

Look for text appearing in small pieces. This is called **streaming**. A fast laptop may show the whole answer almost at once. Wait until the line starting with **(.venv)** returns.

## 4. Try it yourself

Count the items. If the answer appeared quickly, press the up arrow and Enter to watch again. You do not need to type the question into Ollama.

## 5. Record your result

Record how many items appeared, which appeared first and whether the list included blood pressure. A different list of three can still answer the request.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-03.md) · [Workshop menu](README.md#in-class) · [Next module](Module-05.md)


