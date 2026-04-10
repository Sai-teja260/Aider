It is a great idea to keep these documented. Since you are working on a **Hostinger VPS** running **Ubuntu 24.04** and managing a project in a **user home directory** (`/home/saiteja`), here is the complete "cheat sheet" of everything we did to get Aider running smoothly.

---

## 🛠️ Phase 1: Preparation (The VPS Environment)
Before Aider can run, the server needs the Python "toolbox" and proper security permissions.

| Command | Purpose |
| :--- | :--- |
| `sudo apt update` | Refreshes the server's download links (fixes 404 errors). |
| `sudo apt install python3-pip python3-venv -y` | Installs the Python package manager and virtual environment tools. |
| `git config --global user.name "Teja"` | Sets your name for Git (required for Aider to save changes). |
| `git config --global user.email "your@email.com"` | Sets your email for Git tracking. |
| `git config --global --add safe.directory /home/saiteja/htdocs/www.electronicshubster.com` | **Crucial:** Tells Git to trust your project folder when running as root. |

---

## 🚀 Phase 2: Starting Aider
Always follow these steps when you log back into your VPS to start a coding session.

| Command | Purpose |
| :--- | :--- |
| `python3 -m venv ~/aider-env` | Creates the isolated environment (only do this once). |
| `source ~/aider-env/bin/activate` | **Activation:** Enter the "Aider mode" (do this every time you log in). |
| `pip install aider-chat` | Installs or updates Aider. |
| `export OPENAI_API_KEY=sk-proj-...` | Loads your API key for the current session. |
| `aider --model gpt-4o` | Launches Aider with the high-intelligence GPT-4o model. |

---

## 🤖 Phase 3: Working inside Aider
Once you see the `>` prompt inside Aider, use these commands to control the AI.

| Aider Command | Action |
| :--- | :--- |
| `/add path/to/file.py` | Gives Aider "eyes" on a specific file so it can edit it. |
| `/drop file.py` | Removes a file from context (saves you money on tokens). |
| `/run python3 script.py` | Runs your code without leaving the Aider interface. |
| `/undo` | Reverts the last change Aider made (very helpful if the code fails). |
| `/exit` | Safely closes Aider. |

---

## 💡 Top Tips for Your Project
1.  **Permanent API Key:** To avoid typing the `export` command every time, run `echo 'export OPENAI_API_KEY="your-key"' >> ~/.bashrc` and then `source ~/.bashrc`.
2.  **Navigate First:** Always `cd /home/saiteja/htdocs/www.electronicshubster.com` **before** you type `aider`. This keeps all the AI's work organized inside your website folder.
3.  **The "Yes" Prompt:** When Aider asks `Create new file? (Y)es/(N)o`, always check the filename it suggests. If it looks correct, just hit **Enter**.

**Since you are working on your e-commerce site, would you like to know how to make Aider read your existing CSS or HTML files to help with the design?**
