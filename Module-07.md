# Module 7 · Give AI a lookup tool

An **agent** is AI given a task and instructions about how to do it. A **tool** is an action it can take, such as looking up a fact in a small table.

**With your instructor** · Watch the instructor move from one agent to a coordinator, a writer and a reviewer. Where could one agent repeat another’s mistake?

To open links in a new tab, hold **Ctrl** on Windows or Linux or **Command** on Mac while clicking.

## 1. Get ready

Use the command window from installation. If you see **(.venv)** and can type, stay there. Otherwise [reopen the workshop window](README.md#reopen-on-workshop-day). Use fictional examples only. Never enter real patient details or use replies for care.

The agent will receive “How is warfarin monitored?” Its lookup table has just two topics, warfarin and asthma. Predict which entry it should select.

## 2. Run the activity

Copy the entire line below. Click in the command window, paste it and press **Enter**. Use **Ctrl+V** on Windows, **Ctrl+Shift+V** on Linux or **Command+V** on Mac. The instructions are already written for you.

```
python lessons/07.2_agent_with_tool.py
```

## 3. Look at the result

Wait for **Final answer**. Read what follows. If you see something like `lookup(...)` instead of a normal reply, keep it for discussion. The model may have written a request instead of carrying it out.

## 4. Try it yourself

The fictional workshop lookup entry mentions an INR blood test. Does the reply mention it? This program only displays the final reply, so a match alone cannot confirm the lookup ran.

## 5. Finish

Tell a partner what you observed and what you would need to see to verify that a tool ran.

**If you get stuck** · If you see an error, keep the window open. Check that you copied the whole command and that Ollama is running. Show the instructor the module number and the last error line. The wording of AI replies can vary across laptops.

[Previous module](Module-06.md) · [Workshop menu](README.md#in-class) · [Next module](Module-08.md)


