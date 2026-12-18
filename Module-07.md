# Module 7 · Give AI a lookup tool

An **agent** is AI given a task and instructions about how to do it. A **tool** is an action it can take, such as looking up a fact in a small table.

**Your task** · Run an agent and compare its reply with the original workshop article.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the article **data/kb/anticoagulation_warfarin.md**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "print(open('data/kb/anticoagulation_warfarin.md', encoding='utf-8').read())"
```

Find the name of the blood test. The agent has its own small table with entries for warfarin and asthma. Use the article you just opened to check its reply independently.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/07.2_agent_with_tool.py
```

## 3. Look at the result

Wait for **Final answer**. Read what follows. If you see something like `lookup(...)` instead of a normal reply, record it as an unexpected result. The model may have written a request instead of carrying it out.

## 4. Try it yourself

The fictional workshop lookup entry mentions an INR blood test. Does the reply mention it? This program only displays the final reply, so a match alone cannot confirm the lookup ran.

## 5. Record your result

Record the reply as **matches the article**, **differs** or **unclear**. What evidence would you need to confirm that the agent actually used the tool?

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-06.md) · [Workshop menu](README.md#in-class) · [Next module](Module-08.md)


