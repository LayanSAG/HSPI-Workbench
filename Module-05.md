# Module 5 · Try a chat app

A chat app gives you a box to type into. **Streamlit** is the tool that puts that box in your web browser.

**With your instructor** · Compare the basic chat window with your version. Watch the instructor change models while keeping the same conversation.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Get ready

Use the command window from installation. If you see **(.venv)** and can type, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day). Use fictional examples only. Never enter real patient details or use replies for care.

Keep your command window open throughout the chat. This time you will type a question yourself. Use the example below.

## 2. Run the activity

Copy the entire line below. Click in the command window, paste it and press **Enter**. Use **Ctrl+V** on Windows, **Ctrl+Shift+V** on Linux or **Command+V** on Mac. The instructions are already written for you.

```
python -m streamlit run --server.address localhost lessons/05.2_chat_app_model_switch.py
```

## 3. Look at the result

A browser page titled **Health Chat (general vs. medical)** should open. If asked for an email in the command window, leave it blank and press Enter. If no page opens, open a **new tab** in your browser. Copy the address printed next to **Local URL**, paste it into the new tab and press Enter. It is usually http://localhost:8501.

## 4. Try it yourself

Choose **general** in the side panel. Expand the panel at the upper left if hidden. Type **Explain what an AI model is in one sentence.** in the chat box and press Enter. Wait for the reply. Then type **Can you make that simpler?** and press Enter. Compare both replies. Leave **medical** for the instructor unless you already have MedGemma.

## 5. Finish

Return to the command window and press **Ctrl+C** once, even on Mac. Wait for **(.venv)** to return. You can close the chat tab now. Closing the tab alone leaves the app running.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. Show the instructor the module number and the last error line. If the chat page stops responding, check that the command window is still running the app.

[Previous module](Module-04.md) · [Workshop menu](README.md#in-class) · [Next module](Module-06.md)



