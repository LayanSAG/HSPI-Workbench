# Module 6 · Check an answer against its sources

The computer searches the class articles first. It then asks AI to answer using two selected passages. This is called **retrieval-augmented generation**, or **RAG**.

**Your task** · Search 12 workshop articles and check the evidence behind a reply.

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Open the shared example

1. If this is your first time, complete [installation](README.md) first. In the **HSPI-Workbench** command window, look for **(.venv)**. If the window is closed, [reopen it here](README.md#reopen-on-workshop-day).
2. Use the copy button on the box below. Click in the command window, paste with **Ctrl+V** on Windows, **Command+V** on Mac or **Ctrl+Shift+V** on Linux, then press **Enter**. Run one box at a time.
3. This command displays the article **data/kb/anticoagulation_warfarin.md**. It leaves the file unchanged. Use only workshop data. Never use real patient details or rely on these results for care.

```
python -c "print(open('data/kb/anticoagulation_warfarin.md', encoding='utf-8').read())"
```

Read the article and write down the test it mentions. The program below searches all 12 articles for two passages about monitoring warfarin and the role of diet. Predict whether this article will appear.

## 2. Run the code on your computer

Wait until **(.venv)** appears again. Copy the next line, paste it in the same window and press **Enter**. The first reply may take a moment.

```
python lessons/06.4_rag_answer.py
```

## 3. Look at the result

Give the search time to finish. Scroll up to **Retrieved context**. You should see two passages with labels such as `[doc0]`. Your numbers may differ. **Grounded answer** is the AI reply below them.

## 4. Try it yourself

Choose one claim from the reply. Find its bracketed label and scroll back to the passage with that label. Read the sentence that supports the claim. If you cannot find a label or support, record that gap.

## 5. Record your result

Record one claim, its document label and the exact words that support it. If the article you read was missing from the two results, record that separately.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. If a file is missing, check that you opened the original **HSPI-Workbench** folder. For connection errors, follow the [Ollama help](README.md#reopen-on-workshop-day), then retry the command. The wording of AI replies can vary across laptops.

[Previous module](Module-05.md) · [Workshop menu](README.md#in-class) · [Next module](Module-07.md)


