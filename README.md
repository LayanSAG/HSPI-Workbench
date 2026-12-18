# GEN AI IN HEALTHCARE

This repository provides step-by-step installation instructions and guided exercises for each module, allowing participants to easily follow along throughout the HSPI AI Workshop.

> **Keep this page open** · Hold **Ctrl** on Windows or Linux, or **⌘ Command** on Mac, while clicking a link. You can also right-click and choose **Open link in new tab**.

**[Download HSPI-Workbench.zip](https://github.com/LayanSAG/HSPI-Workbench/raw/refs/heads/main/HSPI-Workbench.zip)** · [Jump to the eight modules](#in-class)

## Install before the workshop

You can complete this setup without writing code. You’ll install two programs, download two AI models and run a check. **Stop when the check says “All set.”** We’ll do the activities together in class.

Use a Windows, Mac or Linux laptop with a charger, reliable internet and several gigabytes of free space. Start before workshop day so the downloads have time to finish. If your workplace restricts software installation, contact your IT team ahead of time.

## 1. Get the workshop folder

1. Click **Download HSPI-Workbench.zip** above.
2. Open **Downloads** and extract **HSPI-Workbench.zip**.
   - **Windows** · Right-click the ZIP, choose **Extract All**, keep the suggested **HSPI-Workbench** folder and click **Extract**.
   - **Mac** · Double-click the ZIP. Finder creates the **HSPI-Workbench** folder.
   - **Linux** · Right-click the ZIP and choose **Extract To**. Create and select a folder named **HSPI-Workbench** as the destination.
3. Open **HSPI-Workbench**. You’ll see the **data**, **lessons** and **setup** folders alongside **requirements.txt**. Windows may show this file as **requirements**. Keep this folder open for Step 3.

Everyone receives the same synthatic data.

## 2. Install two programs

### Windows and Mac

**Python** reads the instructions we prepared for each exercise.

- **Windows** · Open the [Python 3.12.10 download page](https://www.python.org/downloads/release/python-31210/) in a **new tab**. Under Files, choose **Windows installer (64-bit)** for a typical Intel or AMD laptop. Open the downloaded file. Check **Add python.exe to PATH**, select **Install Now**, then **Close**. Keep the Python launcher selected if offered.
- **Mac** · Open the [Python download page](https://www.python.org/downloads/release/python-31210/) in a **new tab**. Choose **macOS 64-bit universal2 installer**. Open the downloaded package and follow the installation prompts.

**Ollama** runs AI models on your laptop. A model is the part of the software that processes your words and produces a result.

1. Open [Download Ollama](https://ollama.com/download) in a **new tab** and select your operating system. Click on **Download manually** (this step might take few mins).
2. **Open the downloaded installer and finish setting up Ollama.**
   - **Windows** · Open **File Explorer → Downloads**. Double-click **OllamaSetup** (you may see **OllamaSetup.exe**). Follow the installation prompts. If Ollama doesn’t open automatically, open it from the **Start** menu.
   - **Mac** · Open the downloaded file. Move **Ollama** to **Applications** if asked, then open it from there.

   If these screens appear during setup, follow them in order.

   1. On **Welcome to Ollama!**, click **Continue**.
   2. On **Create an account**, click **No thanks, I'll use Ollama locally** below **Sign up**. You don’t need an account for this workshop.
   3. On **Run Ollama**, minimize the window and leave Ollama running. You can skip the `ollama` command shown on that screen.

   Continue to [Step 3 · Open a command window](#3-open-a-command-window). You’ll download the two workshop models in Step 5.

### Linux

Python runs the exercises. Ollama runs the AI models. The commands below are for **Ubuntu 24.04 LTS**. On other Linux distributions, use your system’s software manager to install Python 3.12 with venv support, curl and zstd, then open the [Ollama Linux instructions](https://docs.ollama.com/linux) in a **new tab** and follow them. Continue at Step 3 when both programs are installed.

1. On Ubuntu, press **Ctrl+Alt+T** to open Terminal. Copy one line at a time with **Ctrl+C** from this page. Paste into Terminal with **Ctrl+Shift+V** and press **Enter**. Wait for each command to finish. If asked for your computer password, type it and press Enter. The letters stay hidden. If asked to continue, type **Y** and press Enter.
2. These commands refresh Ubuntu’s software list and install the required tools. If you lack permission to install software, contact your IT team.

```
sudo apt update
```

Once the update finishes, install the tools.

```
sudo apt install python3.12 python3.12-venv curl zstd
```

3. Open the [official Ollama instructions](https://docs.ollama.com/linux) in a **new tab** to review the installer. Run the following line in Terminal.

```
curl -fsSL https://ollama.com/install.sh | sh
```

4. Run `ollama list`. An empty list with column headings is fine. If it cannot connect, run `ollama serve` and leave that window open. Use a separate Terminal for Step 3.

You do not need a paid AI account, Git or a code editor.

## 3. Open a command window

> **Run one box at a time.** Click the copy icon on one box, paste into the command window and press **Enter** or **Return**. Wait until the computer is ready for another command before copying the next box.

A command is a line of text that tells your computer what to do. **Choose only your operating system below.** Paste commands into the command window, outside the Ollama chat box. Copy one line at a time, press **Enter** or **Return**, then wait until you can type again. Some steps finish silently.

### Windows

1. Return to the unpacked folder from Step 1. Click the address bar at the top of File Explorer where the folder path appears. Type **cmd** and press **Enter**. A window called Command Prompt opens.
2. Copy each line with **Ctrl+C** and paste with **Ctrl+V** or a right-click. Run the first two lines. Look for the file name and **Python 3.12** followed by a final number. If either is missing, see Help below.

```
dir requirements.txt
```

When you see **requirements.txt**, check your Python version.

```
py -3.12 --version
```

3. Run these next two lines separately. The first creates a folder for the workshop’s extra software. The second tells this window to use it.

```
py -3.12 -m venv .venv
```

Wait for the prompt to return, then activate the environment.

```
.venv\Scripts\activate.bat
```

### Mac

1. Press **Command+Space**, type **Terminal** and press **Return**.
2. Type **cd** followed by one space. Drag the unpacked folder containing requirements.txt from Finder into Terminal. Press **Return**.
3. Copy each line with **Command+C**, paste with **Command+V**, then press **Return**. Check that the file name appears and the version starts with **Python 3.12**.

```
ls requirements.txt
```

When you see **requirements.txt**, check your Python version.

```
python3.12 --version
```

4. Run these two lines separately to create and select a folder for the workshop’s extra software.

```
python3.12 -m venv .venv
```

Wait for the prompt to return, then activate the environment.

```
source .venv/bin/activate
```

### Linux

1. Open the extracted folder containing **requirements.txt** in your file manager. Right-click an empty space and select **Open in Terminal**. If that option is missing, open Terminal, type **cd** followed by a space, drag the folder into the window and press **Enter**.
2. Use **Ctrl+Shift+V** to paste each line separately. Press **Enter** after each. The first two lines should show the file name and Python 3.12.x. The last two create and select the workshop’s software folder.

```
ls requirements.txt
```

When you see **requirements.txt**, check your Python version.

```
python3.12 --version
```

If you see **Python 3.12.x**, create the workshop folder for Python tools.

```
python3.12 -m venv .venv
```

Wait for the prompt to return, then activate the environment.

```
source .venv/bin/activate
```

## 4. Install the exercise tools

Windows, Mac and Linux users continue here. Look for **(.venv)** at the start of the line where you type. Keep using this window.

The first command updates Python’s installer. The second reads the shopping list of tools in requirements.txt and installs them together, including the chat app and search tools. The third checks that they work together.

```
python -m pip install --upgrade pip
```

When the update finishes, install the workshop tools.

```
python -m pip install -r requirements.txt
```

Once installation finishes, check the tools.

```
python -m pip check
```

Wait for each line to finish before starting the next. If installation reports an error, stop and see Help. The final line should say **No broken requirements found.**

## 5. Download the two required models

The first model writes replies. The second helps find passages related to a question. Run each line once. The downloads may take several minutes.

```
ollama pull llama3.2
```

Wait for the first download to finish, then download the second model.

```
ollama pull nomic-embed-text
```

When both downloads finish, check the list.

```
ollama list
```

Look for **llama3.2** and **nomic-embed-text** in the list. Extra text such as `:latest` is fine. MedGemma is optional. You can complete every module with the two models listed above.

## 6. Confirm you are ready

```
python setup/check_env.py
```

Look for **All 14 shared workshop files match the instructor copy** and **All set**. A warning about optional MedGemma is fine. If you see **[x]**, use the help below.

**All set - you're ready for the workshop.** You can close the window now. Keep the unpacked folder where it is. Bring the laptop you used today.

## Help

- **File not found** · Check that you extracted the ZIP. Repeat Step 3 from the folder that contains requirements.txt.
- **py is not recognized** · Reopen Command Prompt. Try `python --version`. If it shows 3.12.x, use `python -m venv .venv` followed by the Windows activation line. Otherwise check Step 2.
- **No (.venv) or missing Python tool** · Follow the reopening steps below, then repeat Step 4.
- **Ollama unavailable** · On Linux, run `ollama serve` in a separate terminal if needed. On Windows or Mac, open the Ollama app. Then reopen the command window as described below and retry Step 5.
- **Missing or changed data** · Extract a fresh copy of the instructor ZIP into a new folder. Repeat setup there. You do not need to reinstall Python or Ollama.
- **Still stuck? Try debugging with AI!** Debugging means finding out what went wrong and trying a fix. Open [ChatGPT](https://chatgpt.com/), [Claude](https://claude.ai/), [Gemini](https://gemini.google.com/) or your preferred AI assistant in a **new tab**.

  Copy this prompt into the chat and replace the brackets with your details.

  > I’m new to coding and using [Windows, Mac or Linux]. The instructions say [paste the relevant instruction]. I entered [paste the exact command or code] and got [paste the error message]. What went wrong? Explain it in plain language, give me one step at a time to fix it and tell me how to check whether it worked.

  If you’re still experiencing difficulties, ask your instructor for assistance. Have the step number and the last line of the error message ready.

## Reopen on workshop day

**If your workshop command window is still open and you see `(.venv)`, [skip to the activities](#in-class).**

Come back here whenever you close the command window or restart your computer. You only need to reopen the folder and reactivate the workshop environment. You don’t need to reinstall anything. Follow the steps for your computer below.

### Windows

1. Open **HSPI-Workbench** folder you used during setup (not the ZIP folder).
2. Click the address bar at the top of File Explorer, type `cmd` and press **Enter**. Command Prompt opens in the workshop folder.
3. Paste this command and press **Enter** to reactivate the workshop environment.

```
.venv\Scripts\activate.bat
```

### Mac

1. Open **HSPI-Workbench** folder you used during setup (not the ZIP folder).
2. Press **Command + Space**, type **Terminal** and press **Return**.
3. Type `cd` followed by one space. Drag the **HSPI-Workbench** folder from Finder into Terminal and press **Return**.
4. Paste this command and press **Return** to reactivate the workshop environment.

```
source .venv/bin/activate
```

### Linux

1. In your file manager, open **HSPI-Workbench** or the folder you used during setup (not the ZIP folder).
2. Right-click an empty space inside the folder and choose **Open in Terminal**. If that option is missing, open Terminal, type `cd` followed by a space, drag the folder into Terminal and press **Enter**.
3. Paste this command and press **Enter** to reactivate the workshop environment.

```
source .venv/bin/activate
```

### Check that you’re ready

Look for **`(.venv)`** at the beginning of the line. Once you see it, keep this window open and [return to your module](#in-class). If you see a message about a missing file or path, check that you opened the same folder you used during installation.

**If an exercise later says it cannot connect to Ollama**, open Ollama from the Start menu on Windows or Applications on Mac, then try the exercise again. On Linux, open a second Terminal window and run the command below. Leave it running and retry the exercise in the first window.

```
ollama serve
```

## In class

### Shared workshop data

Everyone uses the same fictional examples in the **data** folder. The exercises open these files for you.

| Shared data | How many? | Where to find it | What you’ll use it for |
|---|---:|---|---|
| Fictional clinical notes | 24 notes | `data/clinical_notes.jsonl` | Predict text, rewrite a plan and check details against the original. |
| Questions with reference answers | 10 pairs | `data/qa_eval.jsonl` | Check whether an AI answer includes expected facts in Module 3. |
| Short reference articles | 12 articles | `data/kb/` | Find supporting passages and check answers in Modules 6 and 7. |

### Hands-on modules

Start with Module 1 and work through the modules in order on your own computer. Each guide shows you how to read the shared fictional data, run the code and check your results. Open each module in a **new tab**. Right-click its link and choose **Open link in new tab** to keep this guide open.

- [Module 1 · How AI chooses words](Module-01.md) · Next-token prediction, temperature and streaming
- [Module 2 · Turn a note into labeled fields](Module-02.md)
- [Module 3 · Can a wrong answer pass a test?](Module-03.md)
- [Module 4 · Watch a reply arrive](Module-04.md)
- [Module 5 · Try a chat app](Module-05.md)
- [Module 6 · Check an answer against its sources](Module-06.md)
- [Module 7 · Give AI a lookup tool](Module-07.md)
- [Module 8 · Review a draft before sharing](Module-08.md)
