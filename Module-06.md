# Module 6 · Check an answer against its sources

The computer searches the class articles first. It then asks AI to answer using two selected passages. This is called **retrieval-augmented generation**, or **RAG**.

**With your instructor** · Watch how the computer represents text with numbers and uses them to find similar passages.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Get ready

Use the command window from installation. If you see **(.venv)** and can type, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day). Use fictional examples only. Never enter real patient details or use replies for care.

Everyone has the same 12 articles. The built-in question asks how warfarin is monitored and why diet matters. No upload is needed.

## 2. Run the activity

Copy the entire line below. Click in the command window, paste it and press **Enter**. Use **Ctrl+V** on Windows, **Ctrl+Shift+V** on Linux or **Command+V** on Mac. The instructions are already written for you.

```
python lessons/06.4_rag_answer.py
```

## 3. Look at the result

Give the search time to finish. Scroll up to **Retrieved context**. You should see two passages with labels such as `[doc0]`. Your numbers may differ. **Grounded answer** is the AI reply below them.

## 4. Try it yourself

Choose one claim from the reply. Find its bracketed label and scroll back to the passage with that label. Read the sentence that supports the claim. If you cannot find a label or support, record that gap.

## 5. Finish

Show a partner one supported claim or one missing citation. Why might a citation alone be insufficient?

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. Show the instructor the module number and the last error line. The wording of AI replies can vary across laptops.

[Previous module](Module-05.md) · [Workshop menu](README.md#in-class) · [Next module](Module-07.md)


