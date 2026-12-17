# Module 3 · Can a wrong answer pass a test?

A keyword check searches for specific text. It can tell us whether certain numbers appear in a reply.

**With your instructor** · Watch the instructor compare wording against a sample answer and ask AI to grade a different reply. What could each method miss?

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Get ready

Use the command window from installation. If you see **(.venv)** and can type, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day). Use fictional examples only. Never enter real patient details or use replies for care.

Predict whether a computer searching for two numbers can tell what a whole sentence means.

## 2. Run the activity

Copy the entire line below. Click in the command window, paste it and press **Enter**. Use **Ctrl+V** on Windows, **Ctrl+Shift+V** on Linux or **Command+V** on Mac. The instructions are already written for you.

```
python lessons/03.2_keyword_check.py
```

## 3. Look at the result

Read **Shared example qa_01**, then **Answer**. Look for the count out of 2 and **PASS** or **FAIL**. Both results mean the exercise ran. This is a test of the reply, not a grade for you.

## 4. Try it yourself

Find the strings `130` and `80` in the answer. Now imagine the reply said “Neither 130 nor 80 appears in my source.” Both strings are present, so this sentence would pass too.

## 5. Finish

Explain one reason a person should read the whole reply before trusting the score.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. Show the instructor the module number and the last error line. The wording of AI replies can vary across laptops.

[Previous module](Module-02.md) · [Workshop menu](README.md#in-class) · [Next module](Module-04.md)


