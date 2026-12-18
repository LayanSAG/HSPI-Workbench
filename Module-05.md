# Module 5 · Try a chat app

A chat app gives you a box to type into. **Streamlit** is the tool that puts that box in your web browser.

**Your task** · Start your own chat app and ask two questions about the shared note.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the first fictional note from **data/clinical_notes.jsonl**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "import json; print(json.loads(open('data/clinical_notes.jsonl', encoding='utf-8').readline())['note'])"
```

Find the sentence that begins with **Plan**. Keep it visible so you can check the chat response. The app only sees what you paste into the chat.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. Leave the window open while the app runs.

```
python -m streamlit run --server.address localhost lessons/05.2_chat_app_model_switch.py
```

## 3. Look at the result

A browser page titled **Health Chat (general vs. medical)** should open. If asked for an email in the command window, leave it blank and press Enter. If no page opens, open a **new tab** in your browser. Copy the address printed next to **Local URL**, paste it into the new tab and press Enter. It is usually http://localhost:8501.

## 4. Try it yourself

1. Select **general** in the left panel. If hidden, open it using the arrow at the upper left.
2. Copy the box below into the **chat box in your browser** and press **Enter**. It contains the plan from the note you just read.

```
Fictional note excerpt: Plan: continue current therapy, reduce dietary salt, recheck in 3 months. List only the three actions in this plan.
```

3. Wait for the reply. In the same chat, send this follow-up separately.

```
When is the recheck? Quote the exact words from the plan.
```

4. Compare both replies with the original note. Record any missing or added action and whether the timing matches **3 months**. If you already installed MedGemma, you can optionally select **medical** and repeat the first message. The conversation history stays visible.

## 5. Finish

Return to the command window and press **Ctrl+C** once, even on Mac. Wait for **(.venv)** to return. You can close the chat tab now. Closing the tab alone leaves the app running.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. If the chat page stops responding, check that the command window is still running the app.

[Previous module](Module-04.md) · [Workshop menu](README.md#in-class) · [Next module](Module-06.md)



