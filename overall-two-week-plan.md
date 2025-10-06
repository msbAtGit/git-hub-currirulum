# 🚀 10-Day Git & GitHub Bootcamp Curriculum

**For:** Freshworks STS Software Academy Tech Coaches

**Target Audience:** Students new to development tools (some HTML/CSS/Python exposure).

**Overall Goal:** Ensure students are job-ready by mastering the industry-standard Git Branch-Pull Request-Merge workflow.

---

## Week 1: Local & Remote Basics (The Individual Save)

**Focus:** Students must understand and execute the **Save, Stage, Commit, and Push** cycle, and host a portfolio project.

| Day | Topic Focus | Key Concepts & Analogy | CLI Commands / Action | GUI (GitHub Desktop / VS Code) |
| :--- | :--- | :--- | :--- | :--- |
| **Day 1** | **Introduction & Local Setup** | Git is the **Time Machine** (Version Control). The three areas: **Working**, **Staging**, **Repo**. | 1. Install Git/VS Code/Desktop. <br> 2. `git config --global user.name "Name"`<br> 3. `git init`<br> 4. `git add .`<br> 5. `git commit -m "initial commit"` | **VS Code:** Use the integrated **Terminal**. <br> **VS Code Source Control:** Click **"+"** to Stage, type message, click **"Commit"**. |
| **Day 2** | **The Core Local Workflow** | Commit messages are the **Logbook entries**. Focus on small, frequent commits. Use `git status` as your GPS. | 1. `git status` (Always check!)<br> 2. `git log --oneline`<br> 3. Create a `.gitignore` file (e.g., for Python `.venv`). | **GitHub Desktop:** View commit history clearly in the left panel.<br>**Activity:** Make 4 small, distinct commits to practice descriptive messaging. |
| **Day 3** | **Connecting to GitHub** | GitHub is the **Remote Backup** and **Portfolio**. Pushing sends local work online. | 1. **GitHub Action:** Create an empty repo online. <br> 2. `git remote add origin <URL>` <br> 3. `git branch -M main` <br> 4. `git push -u origin main` | **GitHub Desktop:** Use the **Publish repository** button, which handles remote setup automatically. |
| **Day 4** | **Cloning & Syncing** | **Cloning** = starting a project on a new machine. **Pulling** = downloading teammate updates. **(Always pull before you start working!)** | 1. `git clone <URL> my-new-folder`<br> 2. `git pull origin main`<br> **Drill:** Push a change from folder A; pull it into folder B. | **GitHub Desktop:** **File** $\rightarrow$ **Clone Repository**. <br> The **Fetch/Pull** button appears when updates are ready. |
| **Day 5** | **Hosting & Portfolio** | A live portfolio is crucial for job applications. Introduce basic **Markdown** for `README.md`. | 1. Commit a professional `README.md`. <br> 2. **GitHub Action:** Go to **Settings** $\rightarrow$ **Pages** $\rightarrow$ Select `main` branch $\rightarrow$ Save. | **VS Code:** Use Markdown Preview to format their `README.md`.<br>**Assessment:** Students must host a basic HTML/CSS project and share the live GitHub Pages URL. |

---

## Week 2: Collaboration & Job-Ready Skills (The Team Workflow)

**Focus:** Students must successfully navigate the collaborative **Branch-PR-Merge** cycle and resolve a conflict.

| Day | Topic Focus | Key Concepts & Analogy | CLI Commands / Action | GUI (GitHub Desktop / VS Code) |
| :--- | :--- | :--- | :--- | :--- |
| **Day 6** | **Branching (The Sandbox)** | A branch is a **safe, temporary workspace** for a new feature. **Never** work on `main` directly in a team. | 1. Clone the Team Repo. <br> 2. `git checkout -b feature/contact-form` (Create & Switch) <br> 3. `git push -u origin <branch-name>` | **VS Code/Desktop:** Use the branch selector on the bottom bar to **Create New Branch**. <br> **Desktop:** Click **Publish branch**. |
| **Day 7** | **The Pull Request (PR)** | The PR is a **formal request for code review**. You are asking the team to pull your code into `main`. | 1. Make several feature commits on the branch. <br> 2. `git push` <br> 3. **GitHub Action:** Create PR from the browser. | **GitHub Desktop:** A prompt appears to **"Create Pull Request"** after pushing a new branch. <br> **Activity:** Students create their first PRs and review a peer's PR description. |
| **Day 8** | **Merging & Cleanup** | Merging integrates the feature. Always pull to get merged changes. Clean up old branches. | 1. **GitHub Action:** Coach/Peer merges the PR. <br> 2. `git checkout main` <br> 3. `git pull origin main` (To get the merged code) <br> 4. `git branch -d <branch-name>` (Local cleanup) | **Desktop:** Switch to `main` then click **Pull**. <br> **Activity:** Students confirm their teammate's code is now on their local `main` branch. |
| **Day 9** | **Merge Conflicts** | A conflict is when two people change the **exact same lines**. You must manually choose which code to keep. | 1. Force a conflict (Coach-led demo). <br> 2. **Manually** edit the file to remove conflict markers (`<<<<<<<`, etc.). <br> 3. `git add .` <br> 4. `git commit -m "Conflict resolved"` | **VS Code:** The IDE provides friendly GUI buttons (**Accept Current**, **Accept Incoming**) to resolve the conflict visually. Commit the resolution. |
| **Day 10** | **Final Assessment** | The full **Job-Ready Workflow** must be automatic: **Clone $\rightarrow$ Branch $\rightarrow$ Code $\rightarrow$ Commit $\rightarrow$ Push $\rightarrow$ Create PR $\rightarrow$ Merge.** | **Mock Scenario:** Students complete a simple feature in a team repo using the full Branch/PR/Merge cycle. | **Focus:** Coach should assess the *process* (correct branching, clear commits, clean conflict resolution) over code complexity. Reinforce that this is the **industry standard**. |

---
