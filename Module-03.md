# Module 3 · Can a wrong answer pass a test?

A keyword check searches for specific text. It can tell us whether certain numbers appear in a reply.

**Your task** · Score an answer and check whether the score tells the whole story.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays a reference answer from **data/qa_eval.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(next(r['reference_answer'] for r in map(json.loads, open('data/qa_eval.jsonl', encoding='utf-8')) if r['id']=='qa_01'))"
```

Read the reference answer for **qa_01**. Write down the two numbers. The program below reads the question from this same file and checks for those numbers in the reply.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/03.2_keyword_check.py
```

## 3. Look at the result

Read **Shared example qa_01**, then **Answer**. Look for the count out of 2 and **PASS** or **FAIL**. Both results mean the exercise ran. This is a test of the reply, not a grade for you.

## 4. Try it yourself

Find the strings `130` and `80` in the answer. Now imagine the reply said “Neither 130 nor 80 appears in my source.” Both strings are present, so this sentence would pass too.

## 5. Record your result

Write down your score, the program’s verdict and whether the whole answer agrees with the reference. Give one reason for your judgment.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-02.md) · [Workshop menu](README.md#in-class) · [Next module](Module-04.md)


