# Setup, start and update: Windows

This guide is for Windows only. If you use a Mac, use [setup-mac.md](setup-mac.md).

- [Setup (one time)](#setup-one-time)
- [Start the page](#start-the-page)
- [Update to a new version](#update-to-a-new-version)
- [If something goes wrong](#if-something-goes-wrong)

## Setup (one time)

You can watch the [setup video](video_tutorials/one-time-setup-windows.mp4), or play it from `docs\video_tutorials` in the extracted project folder. The written steps below are the full reference.

You need an internet connection for the setup and a web browser. Python is the only program you have to install. Everything else is downloaded for you in step 4. Allow about 10 minutes.

### 1. Get the project

Download the project as a ZIP file and **extract it** before doing anything else. Running files from inside a ZIP does not work. Right-click the ZIP and choose **Extract All**.

Keep the extracted folder somewhere you can find it, such as Documents. If you later move or rename the folder, delete the `.venv` folder inside it and repeat step 4.

### 2. Check or install Python

This project works with **Python 3.11, 3.12, 3.13 or 3.14**. **Python 3.13 is the recommended choice.** Do not use Python 3.15 or newer. The big yellow button on the python.org front page always offers the newest Python, and this project cannot use a version that new yet: one of its packages (OR-Tools) is not available for it, and step 4 fails with `No matching distribution found for ortools`.

**a. Find out whether Python is already installed.** [Open a Command Prompt window](#3-open-a-command-window-in-the-project-folder), then run:

    python --version

**b. Decide what to do, based on what you see:**

| What you see | What to do |
|---|---|
| `Python 3.11.x`, `3.12.x`, `3.13.x` or `3.14.x` | Python is ready. Skip to step 3. |
| `Python 3.15` or higher | Do **not** uninstall it. Install Python 3.13 alongside it, as described below. The two versions live side by side. In step 4 you will tell the setup to use 3.13. |
| A version lower than 3.11, an error, or the Microsoft Store opens | Install Python 3.13, as described below. |

**c. Install Python 3.13 (only if the table above says to).**

1. Go to <https://www.python.org/downloads/windows/>.
2. Find the newest **Python 3.13.x** in the list and download its installer (*Windows installer (64-bit)*).
3. Run the installer. It is free and does not need any other program. On the first installer screen, tick **Add python.exe to PATH**, then choose **Install Now**.

**d. If you installed 3.13 alongside a newer Python, check that 3.13 is available.** [Open a **new** Command Prompt window](#3-open-a-command-window-in-the-project-folder) and run:

    py -3.13 --version

You should see `Python 3.13.x`. Ignore what `python --version` says. It may still show the newer version, and that is fine, because step 4 names 3.13 directly.

If you installed 3.13 because you had no suitable Python at all, [open a new Command Prompt window](#3-open-a-command-window-in-the-project-folder) and repeat part (a). You should now see 3.13.x.

### 3. Open a command window in the project folder

Open the project folder in File Explorer, click the address bar at the top, type `cmd` and press Enter. A black window opens, already in the right folder. The right folder is the one that contains `run_app.bat`.

### 4. Create the private environment and install the packages

This downloads what the page needs (Streamlit and OR-Tools, and the packages they rely on) and keeps them inside a folder called `.venv` in the project, so nothing else on your computer is changed. It needs internet and takes a few minutes. Run the lines in order, one at a time.

**Line 1: create the environment.** If your `python` command shows 3.11 to 3.14 (the normal case):

    python -m venv .venv

If you installed Python 3.13 alongside a newer Python (3.15 or higher), name 3.13 instead:

    py -3.13 -m venv .venv

If a `.venv` folder already exists from an earlier attempt that failed, delete it first, then run the line.

**Line 2: install the packages.**

    .venv\Scripts\python -m pip install -e ".[ui]"

This line prints a lot of text. When it stops and you see a line starting **Successfully installed**, the setup is done. A message saying a new version of pip is available is harmless.

**Line 3 (optional): confirm which Python the environment uses.**

    .venv\Scripts\python --version

You should see a version from 3.11 to 3.14. If you see 3.15 or higher, delete the `.venv` folder and repeat step 4, using the 3.13 version of line 1.

You only do this setup once on each computer. For a new version of the project, see [Update to a new version](#update-to-a-new-version).

## Start the page

Double-click **`run_app.bat`** in the project folder. A black window opens, and your browser opens the page a few seconds later.

If Windows says **Windows protected your PC**, choose **More info**, then **Run anyway**. It appears because the file was downloaded.

The first time the page starts on a computer, a line asking for an **Email** may appear in the window. You do not need to give one: press **Enter** to skip it, and the page starts.

If the browser does not open, type `http://localhost:8501` into its address bar. **Keep the black window open while you work.** To stop the page, close the window. Closing the browser tab does not stop it.

Next: the [user guide](user-guide.md) takes you from a spreadsheet to a downloaded schedule.

## Update to a new version

Do this when there is a new version of the project and you have already done the one-time setup. You do not need to install Python again. You need an internet connection.

The new version goes into a fresh folder, so no old files get mixed with new ones. Your old folder stays untouched until you know the new one works.

1. **Stop the page** if it is running.
2. **Rename your old project folder**, for example to `performance-scheduling-old`.
3. **Download the new ZIP and extract it** as in step 1 of the setup.
4. **Copy your own files.** If you created files that did not come with the ZIP, such as datasets in `data\private` or schedules in `output`, copy them into the same folders in the new project folder. Create a folder if it is not there yet. Do the same for any other files of yours inside the old project folder.
5. **Set up the new folder.** [Open a command window in the new project folder](#3-open-a-command-window-in-the-project-folder), then run these lines one at a time. Skip the `rem` line, which is a comment:

       python -m venv .venv
       rem If you used Python 3.13 alongside a newer version, run this instead of the line above: py -3.13 -m venv .venv
       .venv\Scripts\python -m pip install -e ".[ui]"

   Do not copy the old `.venv` folder across: it only works in the folder where it was made.
6. **Start the page** and check that it works and that your files are there.
7. **Delete the old folder.** It may hold performer names, so do not leave spare copies around.

If the new version does not work, keep the old folder. To use it again, rename it back to its original name (rename the new folder first).

**If you got the project with git** instead of a ZIP, you do not need a new folder. Stop the page, [open a command window in the project folder](#3-open-a-command-window-in-the-project-folder) and run:

    git pull
    .venv\Scripts\python -m pip install -e ".[ui]"

## If something goes wrong

| What you see | What to do |
|---|---|
| `'python' is not recognized`, or the Microsoft Store opens | Python is not installed, or the installer's PATH box was not ticked. Install Python 3.13 from python.org (step 2) with **Add python.exe to PATH** ticked, then [open a new Command Prompt](#3-open-a-command-window-in-the-project-folder). If `py --version` works but `python --version` does not, use `py` instead of `python` in step 4. |
| The version is lower than 3.11 | Install Python 3.13 from python.org (step 2). Older Pythons are not supported. |
| The version is 3.15 or higher, or step 4 ends with `No matching distribution found for ortools` | Your Python is too new. **Do not uninstall it.** Install Python 3.13 alongside it (step 2, part c) and check it with `py -3.13 --version`. Then delete the `.venv` folder, run `py -3.13 -m venv .venv`, and run line 2 again. |
| `py -3.13` says `No suitable Python runtime found` | Python 3.13 is not installed yet, or the window was opened before it was installed. Install it from python.org (step 2, part c), [open a **new** Command Prompt window](#3-open-a-command-window-in-the-project-folder), and try again. |
| Step 4 line 3 shows 3.15 or higher | The environment was created with the wrong Python. Delete the `.venv` folder and repeat step 4 with the 3.13 version of line 1. |
| Step 4 ends with a red error or `Could not find a version`, `Connection`, or `timed out` | Check your internet connection and run the line again. On a work or school network, a firewall may block downloads. Ask your IT help. |
| `run_app.bat` says the page is **not set up** | Do step 4 in this folder. Check the folder `.venv` exists inside it. |
| `run_app.bat` says the page is **missing something** | Run the command it shows, in this folder. |
| The page worked, then stopped working after the folder was moved or renamed | Delete the `.venv` folder and repeat step 4. |
| The browser shows nothing, or "site can't be reached" | Check the black window is still open and has no error text. Close it and start again. |

Messages inside the page are explained in [error-messages.md](error-messages.md).
