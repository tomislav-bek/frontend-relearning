# Setup Notes: Git, GitHub & Claude

Personal notes on how I set up Git, GitHub, and Claude in VS Code.

## WHAT WE SET UP

- Git installed.
- GitHub account created.
- Local repository connected to GitHub.

---

## STEP BY STEP GUIDE

### 1. Git installation

- Downloaded Git from git-scm.com and installed it with default settings.
- Verified it with `git --version` in terminal.

### 2. Git configuration

- Configured name and email globally — this labels every commit with my name.
- `git config --global user.name "Your Name"`
- `git config --global user.email "your@email.com"`
- To verify: `git config --global --list`
- These settings are saved on the PC and apply to all Git projects.

### 3. GitHub account

- Created an account on github.com.
- Using a full name as username looks more professional.
- Renaming an existing account keeps Git history intact.

### 4. Creating the repository

- Created the repo on GitHub: `frontend-relearning`
- Set it to Public — every commit builds visible history for employers.
- Added README on creation.

### 5. Cloning to local machine

- Navigated to Desktop in terminal:
- `cd Desktop`
- Cloned the repo:
- `git clone https://github.com/<username>/<repository>.git`
- This created a local folder connected to GitHub.
- Opened it in VS Code with right click → Open with Code.

### 6. First commit and push

- Edited `README.md`, then:
- `git add README.md`
- `git commit -m "Update README with learning structure"`
- `git push`

### 7. Authentication issue

- Git push asked for username and password.
- GitHub no longer accepts regular passwords for Git.
- There are two ways to log in: sign in through the browser when the popup appears (easier), or use a Personal Access Token.
- I used a token.

**How to generate a token:**

- GitHub → Profile picture → Settings → Developer settings
- Personal access tokens → Tokens (classic) → Generate new token (classic)
- Give it a name so you know what it is for.
- Expiration: 90 days.
- Scope: check only `repo`
- Copy the token immediately — GitHub shows it only once.
- Windows saved the token via a popup (Windows Credential Manager).
- Next push will work without asking again, until the token expires.

---

**How to update an expired or invalid token on Windows:**

If Git operations fail with `remote: Invalid username or token. Authentication failed`, the cached Windows credentials need to be updated with the fresh token.

- **Credential Manager Update via PowerShell:**
  Run this command in the terminal to force the credential manager to prompt for the new token:

    ```powershell
    git credential-manager github login
    ```

    When the credential popup appears, sign in through the browser, or choose the token option and paste your Personal Access Token.

## DAILY WORKFLOW

- Every time you make changes:
- `git add .`
- `git commit -m "Short description of what you did"`
- `git push`
- `git add .` adds all changed files at once.
- `git add filename` adds only one specific file.

---

## GIT COMMIT MESSAGES

I started using clearer commit messages that describe the main purpose of each commit.

### Common commit types

- `feat:` — a new feature or something new I added.
- `fix:` — a bug fix.
- `refactor:` — restructuring existing code without changing the main behavior.
- `docs:` — changes to documentation, README, or notes.
- `chore:` — technical or maintenance changes that are not features or bug fixes.

### Examples

- `feat: add new HTML file`
- `feat: add semantic HTML example`
- `fix: correct navbar spacing`
- `refactor: restructure navbar`
- `docs: update README.md and NOTES.md`
- `chore: clean up project files`

### Rule I follow

- I choose one main purpose for each commit message.
- If I change several related things in one commit, I still use one message that describes the whole change.
- Commit messages are short summaries, not a list of every single file or line changed.

---

### Detailed Multi-line Commits

For larger updates that include multiple related changes, I use a multi-line format (a short headline followed by bullet points). This keeps the Git history clean while providing clear context.

- **Headline:** A short imperative summary (under 50 characters).
- **Blank line:** Separates the headline from the body.
- **Body:** Bullet points describing exactly what was added, changed, or updated.

**Terminal syntax for multi-line commits (Windows PowerShell):**
Each `-m` flag creates a new paragraph or bullet point in the terminal. Use the backtick (`) character at the end of each line to continue the command on the next line.

```powershell
git commit -m "Add audio and video learning materials" `
           -m "- Add audio-and-video HTML page with examples" `
           -m "- Add explanation and guide in audio-and-video.md" `
           -m "- Update main README with the new section"
```

### What I learned

- Commit messages should summarize the change, not describe every detail.
- The commit type helps show what kind of change it is.
- I am starting to use this format as a more organized Git practice.

---

## FIXING MISTAKES BEFORE PUSHING

Personal notes on how to fix a commit if a file was forgotten or a mistake was made, **before** running `git push`.

### The Amend Method

If you already made a commit but forgot to include a file (like `README.md`) or made a typo, you can modify the very last commit instead of creating a new one.

#### Scenario A: You forgot to include a changed file

1. Stage the forgotten file:
    ```git
    git add filename.ext
    ```
2. Inject the file into the last commit without changing the original commit message:
    ```git
    git commit --amend --no-edit
    ```

#### Scenario B: You just want to fix a typo in the last commit message

If the files are correct but you want to rewrite the headline or body:

```git
git commit --amend -m "New correct commit message headline" -m "- New correct bullet point"
```

### Important Rule to Follow

- **Only use `--amend` if you have NOT pushed yet.** Once you run `git push`, the commit is public on GitHub and you should not modify it. If it is already pushed, just make a regular new commit.

---

## FIXING MISTAKES AFTER RUNNING GIT PUSH

If you have already pushed your commits to GitHub, the golden rule in a professional environment is to leave the past commits alone. Do not use `--amend` or `--force`. Instead, you fix the mistake by creating a new forward-moving commit.

However, for personal portfolio repositories where you are the only developer, you can choose to clean up your history so it looks better.

### Scenario 1: You forgot to include a file or made a text mistake (Standard Way)

Simply make the changes, stage them, and create a new commit with a descriptive message.

1. Add the forgotten changes:
    ```git
    git add README.md
    ```
2. Commit with a prefix like `docs:` or `fix:` to show it is a correction:
    ```git
    git commit -m "docs: add missing global attributes section to README"
    ```
3. Push normally:
    ```git
    git push
    ```

### Scenario 2: Surgically editing an older pushed commit (Advanced Portfolio Cleanup)

If you need to change the message or files of a specific commit that is already pushed, you can use an interactive rebase to target its unique ID (hash). Changing any text inside a commit will automatically destroy the old commit and generate a completely new unique ID.

1. Start the interactive rebase by targeting the specific commit hash (add `~1` to edit that exact commit):
    ```git
    git rebase -i <commit_hash>~1
    ```
2. In the GitLens interface or text editor, change the keyword `pick` to `edit` (or `e`) next to the targeted commit. Save and close.
3. Overwrite the commit message or files using the `--amend` flag. Use the backtick (`) to break lines in the terminal:
    ```git
    git commit --amend -m "Add HTML practice showcase master project" `
    -m "- Add master index.html combining all learned HTML elements in one place" `
    -m "- Update project README.md with showcase documentation" `
    -m "- Update logs.md with the work done today" `
    -m "- Update README.md with the completed HTML checklist"
    ```
4. Tell Git to finish the rebase process and return to the present:
    ```git
    git rebase --continue
    ```
5. Safe force push to GitHub to overwrite the remote history with your new commit ID:
    ```git
    git push --force-with-lease
    ```

### Scenario 3: You introduced a major bug and need to completely undo a pushed commit

If a pushed commit broke the application and you need to safely roll it back without erasing the history, use the `git revert` command. This creates a new commit that does the exact opposite of the bad commit.

1. Find the ID (hash) of the bad commit using `git log`.
2. Run the revert command:
    ```git
    git revert a1b2c3d4
    ```
3. Push the reversion to GitHub:
    ```git
    git push
    ```

### Why this is the industry standard:

- **Preserves History**: It keeps a transparent log of what went wrong and how it was fixed.
- **Team Safe**: It prevents synchronization conflicts for other developers working on the same project.
- **Force with Lease**: Using `--force-with-lease` instead of a blunt `--force` is a better professional habit because it checks if anyone else has pushed code to the server before overwriting it.

---

## CHECK BEFORE I COMMIT

- `git add` → look → `git commit`. I run them one by one, not all at once.
- `git status` shows which files changed and which will be committed.
- `git diff` shows changes that are not added yet. It does not show new files.
- `git diff --staged` shows what will go into the next commit.
- If the terminal shows `(END)` or `:`, I press `q` to get out.
- I never commit passwords or tokens.

---

## KEY CONCEPTS

- `cd` = change directory, used to navigate folders in terminal.
- `git clone` = downloads a repo to local machine.
- `git add` = stages changes for commit.
- `git commit` = saves a snapshot with a message.
- `git push` = sends commits to GitHub.
- Global Git config = saved on the PC and applies to all projects.
- Personal Access Token = GitHub password replacement, expires after a set time.

---

## CLAUDE IN VS CODE

Notes on how I connected Claude to VS Code and how I use it.

### Why I did this

- AI is becoming a normal part of development work, and I want to learn to use it properly.
- I want to stay up to date, but I don't want AI to replace my own understanding.
- I still write and understand the code myself, so I can tell when AI is wrong.
- Claude can read my files directly, so I don't have to copy code into a chat.

### How I set it up

1. Installed the **Claude Code** extension by Anthropic in VS Code.
2. Opened my project folder and clicked the orange Claude icon.
3. Signed in with **Claude.ai subscription**, which uses my Pro plan. Anthropic Console is paid separately.
4. Changed the mode from **Auto** to **Manual**, so Claude asks before it changes a file.
5. Created `CLAUDE.md` in the main folder with my rules. Claude reads it at the start of every new chat.

### How I use it

- I try first, then ask for a hint.
- I ask for a review before I commit, and fix the problems myself.
- I use `@` and a file name to point Claude to a file.
- I start a new chat for each topic: `Ctrl+Shift+P` → `Claude Code: Open in New Tab`.
- I check that the mode says **Manual** in every new chat.
- I don't commit code I can't explain.
