# Azure DevOps: Beginner Notes

Learn Azure DevOps from zero by building one small app, **TaskManagementApp**. Every part follows the same pattern:

> **What** (the idea) → **Steps** (what to do) → **Our values** (what we used) → **Check** (how to confirm)

---

## Start Here: New to All This?

**DevOps** means one smooth path from an idea to a running app: plan it, write it, check it, release it. Think of a restaurant: take the order, cook, taste, serve.

| Stage | Restaurant example | Tool we use |
|---|---|---|
| Plan | Write the orders | Azure Boards |
| Store the code | Keep the recipe book | Git + Azure Repos |
| Build and test | Cook and taste | Azure Pipelines |
| Pack | Put food in a box | Docker |
| Create servers | Set up the kitchen | Terraform |
| Run for users | Serve the customer | AWS |

**Words you will meet**

| Word | Simple meaning |
|---|---|
| Code | Instructions written for a computer |
| Frontend | The screens the user sees |
| Backend | The part behind the screens that does the work |
| Database | Where information is saved |
| Server | A computer that runs the app for other people |
| Cloud | Servers you rent over the internet |
| Git | A tool that remembers every change to your files |
| Repo (repository) | A project folder that Git is tracking |
| Clone | Your own linked copy of a repo on your PC |
| Commit | A saved snapshot of your changes, with a short message |
| Branch | A separate line of work, so `main` stays safe |
| Push / Pull | Send your commits online / bring new ones to your PC |
| Pull request | Asking to add your branch into `main`, after a check |
| Work item | One piece of work on the board, with an ID |
| Sprint | A fixed period, here two weeks, for selected work |
| Pipeline | Steps that a machine in Azure runs for you |
| Test | Code that checks your code |
| Deploy | Put the app on a server so people can use it |

**How to use these notes**

1. Go in order, Step 1 to Step 13.
2. Read **What**, do the **Steps** yourself, then tick the **Check**.
3. **Our values** shows what we used. Your IDs and run numbers will be different.
4. At the end of each step, answer **Check Yourself** before reading the answers.

---

## The Whole Path

| Step | You learn | The flow to remember |
|---|---|---|
| 1–4 | Set up | Account → Subscription → Organization → Project |
| 5 | **Boards**: plan | Epic → Features → Stories → Tasks → Sprints → Capacity → Track |
| 6 | **Repos**: code | Clone → Branch → Commit → Push → Pull request → Merge |
| 7 | **Pipelines**: check | YAML file → Run → Read log → Protect `main` → Test more |
| 8 | The whole cycle again | Database → API → Page → Read a red run → Close and tag |
| 9 | Variables and secrets | Settings in one place, secrets hidden |
| 10 | Saved build output | Build once, keep the result |
| 11 | Stages | Test first, then deploy |
| 12 | Sprint end | Check → Review → Retro → Plan the next |
| 13 | Approvals | A person says yes before deploy |

Steps 5 to 7 build **login**. Step 8 builds **tasks**. Steps 9 to 13 improve the pipeline and the teamwork.

Steps 1–4 are short set-up steps with one summary at the end. From Step 5, every step has the same shape: **Before You Start → Parts → Summary → Check Yourself**.

---

## The Big Picture

```text
Microsoft Account                → your login
└── Azure DevOps Organization    → company workspace (suganthanaadhi)
    └── Project                  → one application (TaskManagementApp)
        ├── Overview     → summary, dashboards, wiki
        ├── Boards       → plan tasks and bugs
        ├── Repos        → store code
        ├── Pipelines    → build and deploy automatically
        ├── Test Plans   → manage testing
        └── Artifacts    → store packages
```

- **Azure:** cloud platform for servers, databases and other resources.
- **Azure DevOps:** platform to plan, code, test and deliver software.
- **Azure subscription:** billing account for paid or metered services.

### Azure DevOps Free Tier

| Included free | Limit |
|---|---|
| Basic users | First 5 |
| Stakeholder users | Unlimited, with limited access |
| Azure Boards | Work item tracking and boards |
| Azure Repos | Unlimited private Git repositories |
| Azure Artifacts storage | 2 GiB per organization |
| Microsoft-hosted pipeline job | 1 job, up to 30 hours per month |
| Self-hosted pipeline job | 1 job |

### Practice Project: TaskManagementApp

| Component | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js + Express |
| Database | PostgreSQL |
| Version control and code hosting | Git + Azure Repos |
| Project management | Azure Boards |
| CI/CD | Azure Pipelines |
| Containers | Docker |
| Infrastructure as Code | Terraform |
| Cloud deployment | AWS (connect it to Azure DevOps with a service connection) |

---

# Step 1: Create a Microsoft Account

**What:** one login for Microsoft services. Skip this if you already have one.

**Steps**

1. Open https://signup.live.com/
2. Enter your email, or create an Outlook email.
3. Set a password and finish the verification.

**Our values**

| Item | Value |
|---|---|
| Account | Your own email, used as a Microsoft account |

**Check**

- [ ] You can sign in.

---

# Step 2: Check Your Azure Subscription

**What:** a subscription is a billing account. You need an active one to create a **new** organization, even if you stay in the free tier.

**Steps**

1. Open https://portal.azure.com/ and sign in.
2. Search for **Subscriptions**.
3. Look for one marked **Active**.

**Our values**

| Item | Value |
|---|---|
| Subscription | Azure for Students (not every subscription type is accepted) |

**Check**

- [ ] You can see an active subscription.

---

# Step 3: Create an Organization

**What:** the top-level workspace that holds your projects and users. Think of it as the company.

**Steps**

1. Open https://dev.azure.com/ and sign in.
2. Select **New organization**. If you already have one, open it and go to Step 4.
3. Enter a unique name.
4. Choose the hosting location and the subscription.
5. Select **Continue**.

**Our values**

| Setting | Value |
|---|---|
| Organization | suganthanaadhi |
| Location | India |
| Subscription | Azure for Students |

**Check**

- [ ] `https://dev.azure.com/suganthanaadhi` opens.

---

# Step 4: Create a Project

**What:** a workspace for one application: its tasks, code, pipelines and tests.

**Steps**

1. Open your organization.
2. Select **New project**. A new organization may show the form directly.
3. Enter the name and description.
4. Choose **Private**.
5. Open **Advanced**, if shown, and choose **Git** and **Agile**.
6. Select **Create**.

**Our values**

| Setting | Value |
|---|---|
| Project name | TaskManagementApp |
| Description | Task management app for DevOps practice |
| Visibility | Private (only people you allow can see it) |
| Version control | Git (a clone includes the history) |
| Work item process | Agile (gives Epic, Feature, User Story, Task, Bug, Issue) |

**Check**

- [ ] The project opens, with its services in the left menu.

---

# Set Up Summary

```text
Microsoft account → subscription → organization → project
```

## Check Yourself

1. Why do we need an Azure subscription?
2. What is the difference between an organization and a project?
3. What does **Private** mean?

**Answers**

1. It is needed to create a new organization.
2. The **organization** is the company workspace. A **project** is one application inside it.
3. Only people you allow can see the project.

---

# Step 5: Azure Boards – Plan the Work

## Before You Start: Understand Boards

**Work item hierarchy (Agile)**

```text
Epic          → big goal (weeks or months)    → root iteration
└── Feature   → big part users can see        → root iteration
    └── User Story → what the user needs      → planned into a sprint
        └── Task / Bug → technical work       → planned into a sprint
```

The upper item is the **parent**; the lower item is the **child**. We manage Bugs with Tasks. The iteration choices are common practice, not a system rule.

**Pages in Boards**

| Page | Use | Simple example |
|---|---|---|
| Work items | Search and open any item | Search box |
| Backlogs | List and order all the work | Full to-do list |
| Boards | Move cards to show progress | Sticky notes on a wall |
| Sprints | Plan and track a fixed period | This sprint's list |

All four show the **same** work items. Create an item in one place and it appears everywhere.

💡 Every work item gets a unique ID automatically. IDs are never reused, so they may not start at 1 or be in order.

---

## Part A: Check the Team Settings

**What:** The project creates some settings automatically. Look at them once so you know where new items go.

**Steps**

1. Open **Project settings** (bottom left).
2. Under **Boards**, select **Team configuration**.
3. Open the **Iterations** tab, then the **Areas** tab.

**Our values**

| Item | Value | Meaning |
|---|---|---|
| Area | TaskManagementApp | Which team or part of the product |
| Iterations | Iteration 1, 2, 3 (no dates) | Empty sprints |
| Default iteration | @CurrentIteration | Where new items go |
| Backlog iteration | TaskManagementApp | Root of the team's backlog |

**Check**

- [ ] You can see these values. Change nothing yet.

---

## Part B: Team Settings – Epics, Working Days, Bugs

**What:** One-time team choices: which backlog levels show, which days are working days, and where Bugs live.

**Steps**

1. Open **Boards → Backlogs**.
2. Select the **⚙️ gear icon** (Team Settings).
3. Under **Backlog navigation levels**, tick **Epics** (Features and Stories are already ticked).
4. Under **Working days**, keep **Monday to Friday** ticked.
5. Scroll down to **Working with bugs** and select **Bugs are managed with tasks**.
6. Select **Save**. If Save is grey, everything was already set, so select **Cancel**.

**Our values**

| Setting | Value |
|---|---|
| Backlog navigation levels | Epics, Features, Stories |
| Working days | Monday to Friday |
| Working with bugs | Bugs are managed with tasks |

**The three bug options**

| Option | Where a Bug appears |
|---|---|
| Managed with requirements | On the backlog, like a User Story |
| **Managed with tasks** (ours) | Under a Story, like a Task, and on the Taskboard |
| Not managed on backlogs and boards | Only in queries |

**Check**

- [ ] The level dropdown shows Epics, Features and Stories, and **Bugs are managed with tasks** is selected.

---

## Part C: Create the Epic

**What:** The Epic is the big goal: the whole application.

**Steps**

1. Go to **Boards → Backlogs** and choose the **Epics** level.
2. Select **+ New Work Item**.
3. Type the title and select **Add to top**.
4. Open the Epic and fill in all the fields (see the table).
5. Select **Save**. The unsaved marker disappears.

**Field meanings**

| Field | Meaning |
|---|---|
| Assigned To | Owner |
| Iteration | Root `TaskManagementApp`, because an Epic spans many sprints |
| Description | What is included and how |
| Priority | 1 = highest |
| Risk | 1 - High, 2 - Medium, 3 - Low |
| Effort | Size of the work |
| Business Value | How much it matters (we use 1 to 100) |
| Time Criticality | How urgent it is (we use 1 to 100) |
| Start / Target Date | Planned period. The date format follows your settings |
| Tags | Labels. Type and press **Enter** |

**Our values**

| Field | Epic 19 |
|---|---|
| Title | Task Management System |
| Assigned To | suganthan aadhi |
| Iteration | TaskManagementApp |
| Priority | 1 |
| Risk | 2 - Medium |
| Effort | 40 |
| Business Value | 100 |
| Time Criticality | 50 |
| Start → Target | 8 Dec 2026 → 31 Jan 2027 |
| Tags | mvp |

**Description:** A web app where users sign in and manage daily tasks (create, view, edit, delete). Stack: React, Node.js + Express, PostgreSQL. Goal: practise the full Azure DevOps flow.

**Check**

- [ ] Epic 19 shows at Order 1, State **New**, with all fields filled in.

---

## Part D: Create Features under the Epic

**What:** A Feature is a big part of the product that users can see.

**Steps**

1. Stay on the **Epics** level.
2. **Hover** over the Epic row and select the **+** on the row. A **New Feature** form opens, already linked to the Epic as parent.
3. Type the title.
4. Fill in all the fields (same fields as the Epic).
5. Select **Save and Close**.
6. Repeat for the second Feature.

**Our values**

| Field | Feature 20 | Feature 21 |
|---|---|---|
| Title | User Login | Task CRUD |
| Assigned To | suganthan aadhi | suganthan aadhi |
| Iteration | TaskManagementApp | TaskManagementApp |
| Priority | 1 | 2 |
| Risk | 1 - High | 2 - Medium |
| Effort | 13 | 21 |
| Business Value | 90 | 80 |
| Time Criticality | 80 | 60 |
| Start → Target | 8 Dec → 31 Dec 2026 | 1 Jan → 31 Jan 2027 |
| Tags | mvp, security | mvp, crud |

CRUD means Create, Read, Update, Delete.

**Descriptions**

- **Feature 20:** Register, sign in and sign out. React login page, Express login API, hashed passwords in PostgreSQL, JWT sessions.
- **Feature 21:** Create, view, edit and delete your own tasks (title, description, due date, status). REST API, PostgreSQL table, React list and form.

💡 **Prioritizing tip:** work with higher value and urgency and lower effort is usually built first. You still set Priority yourself, and dependencies matter too.

**Check**

- [ ] On the Epics level, expand the Epic. Both Features show under it, with all fields filled in.

---

## Part E: Create User Stories under the Features

**What:** A User Story says what a user needs:

> **As a** (user), **I want** (action), **so that** (benefit).

- **Story Points:** the relative size of the story (1, 2, 3, 5, 8, 13…). They are **not** hours.
- **Acceptance Criteria:** the rules that decide whether the story is done. Pattern: **Given** (situation), **When** (action), **Then** (result).

**Steps**

1. Go to **Boards → Backlogs** and choose the **Features** level.
2. **Hover** over the Feature row and select the **+** on the row. A **New User Story** form opens, already linked to the Feature as parent.
3. Type the title.
4. Set **Assigned To**. Leave **Iteration** as the root for now; we plan it into a sprint in Part J.
5. Write the **Description**.
6. Write the **Acceptance Criteria** (one rule per line).
7. Fill in **Story Points**, **Priority**, **Risk** and **Value area**.
8. Add the tags.
9. Select **Save and Close**.
10. Repeat for the second story.

**Our values**

| Field | Story 22 | Story 23 |
|---|---|---|
| Parent | Feature 20: User Login | Feature 21: Task CRUD |
| Title | As a user, I want to log in with my email and password | As a user, I want to create, view, edit and delete my tasks |
| Assigned To | suganthan aadhi | suganthan aadhi |
| Story Points | 5 | 8 |
| Priority | 1 | 2 |
| Risk | 1 - High | 2 - Medium |
| Value area | Business | Business |
| Tags | mvp, security | mvp, crud |

**Descriptions**

- **Story 22:** Registered users need to sign in so that only they can see and manage their own tasks. The login page (React) sends email and password to the login API (Node.js + Express). The API checks the hashed password in PostgreSQL and returns a JWT token on success.
- **Story 23:** Signed-in users need to manage their daily work in one place. Each task has a title, description, due date and status (To Do / In Progress / Done). The React task list and form call a REST API (Node.js + Express) that saves tasks in PostgreSQL. Users only see their own tasks.

**Acceptance Criteria: Story 22 (Log in)**

1. Given valid email and password, when I click Login, then I am taken to my task list.
2. Given a wrong password, when I click Login, then I see 'Invalid email or password' and stay on the login page.
3. Given an empty email or password, the Login button shows a 'required' message.
4. Passwords are stored hashed (bcrypt), never in plain text.
5. After login, the JWT token is kept and sent with every API request.

**Acceptance Criteria: Story 23 (Task CRUD)**

1. Given I am signed in, when I add a task with a title, then it appears in my task list with status To Do.
2. Given a task with an empty title, when I click Save, then I see 'Title is required' and nothing is saved.
3. When I edit a task's title, due date or status and save, then the change shows after a page refresh.
4. When I delete a task and confirm, then it is removed from the list.
5. I can never see, edit or delete another user's tasks (API returns 403/404).

**Check**

- [ ] On the **Features** level, expand each Feature. Each one shows its Story, and each Story has 5 acceptance criteria.

---

## Part F: Create Tasks under each Story

**What:** A Task is one piece of technical work, measured in **hours**.

| Field | Meaning |
|---|---|
| Activity | Kind of work: Deployment, Design, Development, Documentation, Requirements, Testing |
| Original Estimate | First guess in hours. It does not change |
| Remaining Work | Hours still left. Lower it every day. The burndown uses it |
| Completed Work | Hours already spent |

**Steps**

1. Go to **Boards → Backlogs** and choose the **Stories** level.
2. **Hover** over the Story row and select the **+** on the row. A **New Task** form opens, already linked to the Story as parent.
3. Type the title.
4. Set **Assigned To**.
5. Write a short **Description** (what to build).
6. Set **Activity** and **Priority**.
7. Enter the hours in **Original Estimate** and **Remaining Work** (the same number at the start).
8. Add the tag.
9. Select **Save and Close**.
10. Repeat for every task.

**Our values**

**Story 22 tasks (all Priority 1)**

| ID | Task | Activity | Hours | Tag |
|---|---|---|---:|---|
| 28 | Create users table (PostgreSQL) | Development | 2 | database |
| 29 | Create login API (Express + bcrypt + JWT) | Development | 5 | backend, security |
| 30 | Build login page (React) | Development | 4 | frontend |
| 31 | Write tests for login (API + UI) | Testing | 4 | testing |
| | **Total** | | **15** | |

**Story 23 tasks (all Priority 2)**

| ID | Task | Activity | Hours | Tag |
|---|---|---|---:|---|
| 24 | Create tasks table (PostgreSQL) | Development | 3 | database |
| 25 | Create tasks REST API (Node.js + Express) | Development | 6 | backend |
| 26 | Build task list and task form (React) | Development | 8 | frontend |
| 27 | Write tests for task CRUD (API + UI) | Testing | 5 | testing |
| | **Total** | | **22** | |

**Check**

- [ ] On the **Stories** level, select **+** (Expand). Each story shows its 4 tasks.

---

## Part G: Name the Sprints

**What:** A **sprint** is a fixed period (we use 2 weeks) in which the team finishes selected work. Azure DevOps calls it an **Iteration**.

- **Project configuration → Iterations:** where you create, rename and date sprints.
- **Team configuration → Iterations:** where the team selects which sprints it uses.

**Steps**

1. Open **Project settings** (bottom left).
2. Under **Boards**, select **Project configuration**, then the **Iterations** tab.
3. Hover over `Iteration 1` and select **⋯ → Edit**.
4. Change the name to `Sprint 1` and select **Save and close**.
5. Do the same for `Iteration 2` → `Sprint 2`.
6. Open **Team configuration → Iterations** and check that Sprint 1 and Sprint 2 are listed.

**Our values**

| Old name | New name |
|---|---|
| Iteration 1 | Sprint 1 |
| Iteration 2 | Sprint 2 |
| Iteration 3 | (unchanged, spare) |

⚠️ After a rename, the list re-sorts. Check the row name before you select **⋯**.

**Check**

- [ ] The list shows Sprint 1, Sprint 2 and Iteration 3.

---

## Part H: Set the Sprint Dates

**What:** Dates decide which sprint is the **current** one, and let Azure DevOps count working days for capacity and the burndown.

**Steps**

1. Stay in **Project configuration → Iterations**.
2. Hover over `Sprint 1` and select **⋯ → Edit**.
3. Enter the **Start date** and **End date** (`M/d/yyyy`).
4. Select **Save and close**.
5. Do the same for `Sprint 2`.

**Our values**

| Sprint | Start | End | Length |
|---|---|---|---|
| Sprint 1 | Mon 14 Dec 2026 | Fri 25 Dec 2026 | 2 weeks |
| Sprint 2 | Mon 28 Dec 2026 | Fri 8 Jan 2027 | 2 weeks |
| Iteration 3 | (no dates) | | spare |

⚠️ After you set dates, the list re-sorts (dated sprints first). Check the row name before you select **⋯**.

**Check**

- [ ] Both sprints show their Start Date and End Date.

---

## Part I: Set the Capacity

**What:** Capacity is the time each person can spend on sprint work. It shows whether the planned work fits.

**Steps**

1. Go to **Boards → Sprints**.
2. Pick **Sprint 1** from the sprint dropdown.
3. Open the **Capacity** tab.
4. On your row, set **Activity** to `Development`.
5. Set **Capacity per day** to `6`.
6. Select **Team days off** (the `0 days` link).
7. Select **Add additional days off**, enter the holiday as **Start** and **End**, then select **OK**.
8. Select **Save**.
9. Repeat for **Sprint 2**.

**Our values**

| Sprint | Capacity | Team day off | Working days | Total |
|---|---|---|---:|---:|
| Sprint 1 | 6 h/day, Development | 25 Dec (Christmas) | 9 | 54 h |
| Sprint 2 | 6 h/day, Development | 1 Jan (New Year) | 9 | 54 h |

- **Days off (your row):** only you are off, for example sick leave.
- **Team days off:** everyone is off, for example a holiday.

💡 **Tip:** if Capacity per day stays at **0**, the Work details bars show nothing. Always set it.

**Check**

- [ ] The top right shows **9 work days** for each sprint.

---

## Part J: Move the Stories into the Sprints

**What:** Commit each Story to the sprint in which it will be built.

**Steps**

1. Go to **Boards → Backlogs** and choose the **Stories** level.
2. Hover over **Story 22** and select **⋯** on the row.
3. Select **Move to iteration → Sprint 1**.
4. Hover over **Story 23** and select **⋯ → Move to iteration → Sprint 2**.

**Our values**

| Story | Sprint | Remaining work | Capacity |
|---|---|---:|---:|
| 22: Log in | Sprint 1 | 15 h | 54 h ✅ |
| 23: Task CRUD | Sprint 2 | 22 h | 54 h ✅ |

💡 The child Tasks move with the Story automatically. The Epic and Features stay in the root iteration.

**Check**

- [ ] Open **Boards → Sprints → Backlog** for each sprint and select **+** (Expand). The story and its 4 tasks show.

---

## Part K: Track the Sprint

**What:** Three views show how the sprint is going: the Taskboard, Work details and the burndown chart.

**Steps**

**1. Taskboard**

1. Go to **Boards → Sprints** and open the **Taskboard** tab.
2. Each row is a Story; its Tasks are cards.
3. When you start a task, drag it to **Active**.
4. Each day, lower its **Remaining Work** (the number on the card).
5. When it is finished and checked, drag it to **Closed**.

⚠️ **Note:** the Taskboard shows a **Resolved** column, but in the Agile process a **Task** only uses **New → Active → Closed**. **Resolved** is used by Stories and Bugs.

**2. Work details**

1. On the Taskboard, select the **View options** button (sliders icon).
2. Under **Side pane**, select **Work details**.

**Our values**

| Sprint 1 bar | Hours |
|---|---|
| Team | 15 of 54 |
| Development | 11 of 54 |
| Testing | 4 (no Testing capacity set, so no bar) |
| suganthan aadhi | 15 of 54 |

🟢 Green means the work fits. 🔴 Red means too much work.

**3. Burndown**

1. Open the sprint's **Analytics** tab.
2. Scroll down to the chart.

| Line | Meaning |
|---|---|
| Ideal Trend | Planned pace down to zero |
| Remaining | Actual hours left each day |
| Remaining Capacity | Hours the team still has available |

The chart starts filling in after the sprint begins. If Remaining is above the Ideal Trend, you are behind plan.

**Check**

- [ ] You can open the Taskboard, Work details and the burndown chart.

---

# Boards Summary

## Your Plan Tree

```text
👑 Epic 19: Task Management System              (root, P1)
├── 🏆 Feature 20: User Login                   (root, P1)
│   └── 📘 Story 22: Log in (5 pts)             → Sprint 1
│       ├── 28 Users table             2h
│       ├── 29 Login API               5h
│       ├── 30 Login page              4h
│       └── 31 Login tests             4h
└── 🏆 Feature 21: Task CRUD                    (root, P2)
    └── 📘 Story 23: Task CRUD (8 pts)          → Sprint 2
        ├── 24 Tasks table             3h
        ├── 25 Tasks REST API          6h
        ├── 26 Task list and form      8h
        └── 27 CRUD tests              5h
```

## The Flow to Remember

```text
Epic → Features → Stories → Tasks → Sprints → Dates → Capacity → Move into sprint → Track
```

## Check Yourself

1. What is the difference between a Feature and a User Story?
2. What is the difference between Story Points and hours?
3. Why do we set capacity?
4. What does Remaining Work show?

**Answers**

1. A **Feature** is a big part of the product (User Login). A **Story** is one user need inside it (log in with email and password).
2. **Story Points** measure the size of a Story compared with others (5 vs 8). **Hours** are the real time estimate for a Task.
3. **Capacity** shows whether the planned work fits in the sprint, so the team is not overloaded.
4. **Remaining Work** is the hours still left on a task. It drives the burndown chart.

---

# Step 6: Azure Repos – Store the Code

## Before You Start: Understand Repos

**What:** Azure Repos keeps your code and remembers every change. `main` is the good copy. You never work on it directly.

```text
Your PC                         Azure Repos (online)
branch → change → commit  ── push ──▶  your branch ── pull request ──▶ main
                          ◀── pull ──
```

**Pages in Repos**

| Page | Use |
|---|---|
| Files | See the code of a branch |
| Commits | History of saved changes |
| Branches | All branches, and the rules for `main` |
| Pull requests | Review and merge |

**Install on your PC first.** Each command should show a version number.

```powershell
git --version
```

```powershell
node --version
```

Git: https://git-scm.com/ · Node.js (we use version 22 or newer): https://nodejs.org/

**The parts of Step 6**

| Part | You practise | Task |
|---|---|---|
| A | First files and `main` | |
| B | Clone to your PC | |
| C | Branch linked to a task | 28 |
| D | Change, commit, push | 28 |
| E | Pull request and merge | 28 |
| F | Update your PC and clean up | |
| G | Protect `main` | |
| H | Fix a merge conflict | |
| I | Login API | 29 |
| J | Login page | 30 |
| K | Tests | 31 |

💡 **A task stays Active here.** You close it in Step 7, when the pipeline has proved that the code works.

---

## Part A: Add the First Files

**What:** A **repo** (repository) is a project folder that Git tracks. An empty one was created with your project. The first files create `main`.

**Steps**

1. Open **Repos → Files**.
2. Scroll to **Initialize main branch with a README or gitignore**.
3. Keep **Add a README** ticked.
4. Under **Add a .gitignore**, choose **Node**.
5. Select **Initialize**.

**Our values**

| Item | Value | Meaning |
|---|---|---|
| Branch | main | The good copy of the code |
| README.md | Template text | Explains the project |
| .gitignore | Node | Files Git must not save, such as `node_modules` |

**Check**

- [ ] Repos → Files shows `README.md` and `.gitignore` on `main`.

---

## Part B: Clone the Repo to Your PC

**What:** **Cloning** copies the online repo to your PC, with its history, and keeps the two linked.

**Steps**

1. Open **PowerShell**.
2. Clone (copy the address from **Repos → Files → Clone** if yours is different):

```powershell
git clone https://suganthanaadhi@dev.azure.com/suganthanaadhi/TaskManagementApp/_git/TaskManagementApp "$HOME\Projects\TaskManagementApp"
```

3. Sign in if a window opens. It may be behind other windows.
4. Go into the folder. **Run all later commands from here.**

```powershell
Set-Location "$HOME\Projects\TaskManagementApp"
```

```powershell
git status
```

| You see | Meaning |
|---|---|
| `On branch main` | You are on the good copy |
| `up to date with 'origin/main'` | Your copy matches the online one. `origin` is the online repo |
| `nothing to commit, working tree clean` | You have not changed anything |

**If it stays on "Cloning into..."** Git is waiting for sign-in. Press **Ctrl+C**, then clone with a one-time code:

```powershell
git -c credential.msauthFlow=devicecode -c credential.msauthUseBroker=false clone https://suganthanaadhi@dev.azure.com/suganthanaadhi/TaskManagementApp/_git/TaskManagementApp "$HOME\Projects\TaskManagementApp"
```

Open the address Git shows, enter the code and sign in. Only enter a code from a command you started yourself, and never share it.

**Our values**

| Item | Value |
|---|---|
| Repo | `TaskManagementApp` |
| Folder on PC | `$HOME\Projects\TaskManagementApp` |
| Branch after cloning | `main` |

**Check**

- [ ] The folder has `README.md` and `.gitignore`.

---

## Part C: Create a Branch for Task 28

**What:** A **branch** is a separate line of work, so `main` stays safe. Like editing a photocopy first.

**Steps**

1. **Boards → Sprints → Taskboard**: drag Task 28 to **Active**. Open Story 22 and set it to **Active** too.
2. Open Task 28. Under **Development**, select **Create a branch**.
3. Name `feature/28-users-table`, based on `main`, then **Create**.
4. On your PC:

```powershell
git fetch
```

```powershell
git switch feature/28-users-table
```

| Command | Meaning |
|---|---|
| `git fetch` | Ask Azure DevOps what is new |
| `git switch` | Move to another branch |

**Our values**

| Item | Value |
|---|---|
| Task | 28, **Active** |
| Story | 22, **Active** |
| Branch | `feature/28-users-table` |

**Check**

- [ ] `git status` shows the new branch, and Task 28 lists it under **Development**.

---

## Part D: Change Files, Commit and Push

**What:** A **commit** saves a snapshot on your PC. A **push** sends it to Azure DevOps.

```text
Edit files → git add (choose) → git commit (save) → git push (send)
```

**Steps**

1. Create the folder and the two files:

```powershell
New-Item -ItemType Directory -Force database
```

```powershell
notepad database\001_create_users.sql
```

```powershell
notepad database\seed.sql
```

2. Paste the text and press **Ctrl+S**.

**File: `database/001_create_users.sql`**

```sql
CREATE TABLE users (
    id            SERIAL PRIMARY KEY,
    email         VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    name          VARCHAR(100),
    created_at    TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

**File: `database/seed.sql`**

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

INSERT INTO users (email, password_hash, name)
VALUES ('test@example.com', crypt('made-up-test-password', gen_salt('bf')), 'Test User');
```

The password in `seed.sql` is made up for testing. **Never put a real password in code.**

3. Check the file was saved, then commit and push:

```powershell
Get-Content database\001_create_users.sql
```

```powershell
git add database
```

```powershell
git commit -m "Add users table and test user #28"
```

```powershell
git push
```

| You see | Meaning |
|---|---|
| `insertions(+)` above 0 | Your text is in the commit |
| `0 insertions` | The files were empty. Save them and commit again |
| `Everything up-to-date` | There was nothing new to send |

**How `#number` links to the board**

| What you do | What happens |
|---|---|
| Commit only | Nothing on the board. The commit is only on your PC |
| Commit with `#28`, then push | The commit shows under **Development** on Task 28 |
| Plain `#28` | The task **State** does not change |
| `Fixes #28` | Can close the task when it reaches `main`, if the repo setting allows it (we have not tried this) |

If no link appears, check **Project settings → Repositories → your repo → Settings → Commit mention linking**.

**Our values**

| Item | Value |
|---|---|
| Branch | `feature/28-users-table` |
| Files | `database/001_create_users.sql`, `database/seed.sql` |
| Commit message | `Add users table and test user #28` |

**Check**

- [ ] **Repos → Files**, on your branch, shows the SQL, and Task 28 shows the commit.

---

## Part E: Pull Request and Merge

**What:** A **pull request (PR)** asks to bring your branch into `main`, with a check first. Like handing in a draft for review.

**Steps**

1. **Repos → Pull requests → New pull request**.
2. Choose your branch **into** `main`.
3. Add a title and description, link work item **28**, then **Create**.
4. Read the **Files** tab. Green lines are new.
5. Select **Approve**, then **Complete**. (In a team, someone else approves.)
6. **Untick** *Complete associated work items*. Keep *Delete source branch* ticked.
7. Select **Complete merge**.

**Our values**

| Item | Value |
|---|---|
| Pull request | 1 |
| Task 28 | Stays **Active** |

**Check**

- [ ] The PR shows **Completed** and `main` has the `database` folder.

---

## Part F: Update Your PC and Clean Up

**What:** The merge happened online. Bring it to your PC and remove the finished branch. **Do this after every merge.**

**Steps**

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git fetch --prune
```

```powershell
git branch -d feature/28-users-table
```

| Command | Meaning |
|---|---|
| `git switch main` | Go back to the good copy |
| `git pull` | Bring the merged changes to your PC |
| `git fetch --prune` | Forget online branches that were deleted |
| `git branch -d` | Delete a merged branch. Git refuses if it is not merged |

**Our values**

| Item | Value |
|---|---|
| Branch kept | `main` |
| Branch deleted | `feature/28-users-table` |

**Check**

- [ ] `git branch` no longer lists the branch, and the `database` folder is on `main`.

---

## Part G: Protect `main`

**What:** **Branch policies** are rules for `main`. Changes get in only through a pull request that passes them.

**Steps**

1. **Repos → Branches**.
2. On `main`, select **⋯ → Branch policies**.
3. Turn these on:

**Our values**

| Policy | Our setting |
|---|---|
| Minimum number of reviewers | 1, and allow approving your own changes (only because you work alone) |
| Check for linked work items | Required |
| Check for comment resolution | Required |

**Test it** with an empty commit (no file changes):

```powershell
git commit --allow-empty -m "Test branch policy"
```

```powershell
git push
```

The push is rejected: `TF402455: ... you must use a pull request`. That is success. Remove the test commit, **once**:

```powershell
git reset --soft HEAD~1
```

**Check**

- [ ] The push is rejected, and `git status` says you are up to date with `origin/main`.

---

## Part H: Fix a Merge Conflict

**What:** Two branches changed the same line differently. Git cannot choose, so you decide.

**Steps**

1. Make the first branch:

```powershell
git switch -c practice/about-a main
```

```powershell
Set-Content about.md "A task app for students"
```

```powershell
git add about.md
```

```powershell
git commit -m "Add about text"
```

```powershell
git push -u origin practice/about-a
```

2. Make the second branch from `main`, with a **different** line:

```powershell
git switch -c practice/about-b main
```

```powershell
Set-Content about.md "A task app for teams"
```

```powershell
git add about.md
```

```powershell
git commit -m "Add another about text"
```

```powershell
git push -u origin practice/about-b
```

3. Merge the **first** branch with a pull request (link work item 28). The pull request for the second then shows **merge conflicts**.
4. Fix it on the second branch:

```powershell
git pull --no-rebase origin main
```

```powershell
Get-Content about.md
```

The file shows both versions:

```text
<<<<<<< HEAD
A task app for teams          (your branch)
=======
A task app for students       (from main)
>>>>>>> 4707d73
```

5. Write the final text, then add, commit and push:

```powershell
Set-Content about.md "A task app for students and teams"
```

```powershell
git add about.md
```

```powershell
git commit -m "Resolve conflict in about text #28"
```

```powershell
git push
```

6. Complete the second pull request, then update your PC (Part F).

**Our values**

| Item | Value |
|---|---|
| Branches | `practice/about-a`, `practice/about-b` |
| File | `about.md` |
| Final line | `A task app for students and teams` |

**Check**

- [ ] Both pull requests are **Completed**, and `about.md` on `main` shows the final line.

---

## The Daily Task Flow (used in Parts I, J and K)

1. Read the task **Description**. It says what "done" means.
2. Set the task to **Active**.
3. `git switch main`, `git pull`, then `git switch -c <branch>`.
4. Write the code and check it on your PC.
5. `git add <folder>`, `git commit -m "Message #<task>"`, `git push -u origin <branch>`.
6. On the task, update **Remaining** and **Completed** hours and add a comment: what is tested and what is **not**.
7. Pull request → link the task → **Approve** → **Complete** (untick *Complete associated work items*).
8. Update your PC (Part F).

---

## Part I: Login API (Task 29)

**What:** the **API** is the part behind the screen. It receives the email and password, and answers with a **token** (a signed entry pass) or an error.

**Steps**

Follow the daily task flow with branch `feature/29-login-api`.

1. Create the folders:

```powershell
New-Item -ItemType Directory -Force backend\src, backend\test
```

2. Create these files with Notepad.

**File: `backend/package.json`**

```json
{
  "name": "taskmanagement-backend",
  "version": "0.1.0",
  "private": true,
  "main": "src/server.js",
  "scripts": {
    "start": "node src/server.js",
    "test": "jest"
  },
  "dependencies": {
    "bcryptjs": "^3.0.3",
    "express": "^5.3.0",
    "jsonwebtoken": "^9.0.3",
    "pg": "^8.23.1"
  },
  "devDependencies": {
    "jest": "^30.5.2",
    "supertest": "^7.3.2"
  }
}
```

**File: `backend/src/app.js`**

```js
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');

// findUserByEmail is passed in, so tests can run without a database.
function createApp({ findUserByEmail, jwtSecret }) {
  const app = express();
  app.use(express.json());

  app.post('/api/auth/login', async (req, res) => {
    const { email, password } = req.body || {};
    if (typeof email !== 'string' || typeof password !== 'string' || !email || !password) {
      return res.status(400).json({ error: 'Email and password are required' });
    }

    const user = await findUserByEmail(email);
    const ok = user && (await bcrypt.compare(password, user.password_hash));
    if (!ok) {
      return res.status(401).json({ error: 'Invalid email or password' });
    }

    const token = jwt.sign({ sub: String(user.id), email: user.email }, jwtSecret, {
      expiresIn: '1h',
    });
    return res.json({ token });
  });

  return app;
}

module.exports = { createApp };
```

**File: `backend/src/auth.js`**

```js
const jwt = require('jsonwebtoken');

// Protects a route: the request must send "Authorization: Bearer <token>".
function requireLogin(jwtSecret) {
  return (req, res, next) => {
    const [type, token] = (req.headers.authorization || '').split(' ');
    if (type !== 'Bearer' || !token) {
      return res.status(401).json({ error: 'Login required' });
    }
    try {
      req.user = jwt.verify(token, jwtSecret, { algorithms: ['HS256'] });
    } catch {
      return res.status(401).json({ error: 'Login required' });
    }
    return next();
  };
}

module.exports = { requireLogin };
```

**File: `backend/src/server.js`**

```js
const { Pool } = require('pg');
const { createApp } = require('./app');

// Secrets come from environment variables, never from the code.
const { DATABASE_URL, JWT_SECRET, PORT = 3000 } = process.env;
if (!DATABASE_URL || !JWT_SECRET) {
  console.error('Set DATABASE_URL and JWT_SECRET before starting the app.');
  process.exit(1);
}

const pool = new Pool({ connectionString: DATABASE_URL });

async function findUserByEmail(email) {
  const result = await pool.query(
    'SELECT id, email, password_hash FROM users WHERE email = $1',
    [email],
  );
  return result.rows[0];
}

createApp({ findUserByEmail, jwtSecret: JWT_SECRET }).listen(PORT, () => {
  console.log(`API running on port ${PORT}`);
});
```

3. Install the packages. This also creates `package-lock.json`. **Commit it too**, the pipeline needs it.

```powershell
Set-Location backend
```

```powershell
npm install
```

```powershell
Set-Location ..
```

4. Commit `backend` with `#29`, push, and open the pull request.

| File | Job |
|---|---|
| `app.js` | The login rules: 400 missing field, 401 wrong, 200 with token |
| `auth.js` | Blocks requests that have no valid token |
| `server.js` | Connects to the database and starts the API |

**Secrets rule:** the database address and token key come from **environment variables**. They are never written in the code.

**Answer codes:** 200 = OK, 400 = something missing, 401 = not allowed.

**Our values**

| Item | Value |
|---|---|
| Pull request | 4 |

**Check**

- [ ] `main` has the `backend` folder, and Task 29 shows the commit and pull request.

---

## Part J: Login Page (Task 30)

**What:** the **page** (frontend) is what the user sees. It sends the email and password to the API and keeps the token.

**Steps**

Follow the daily task flow with branch `feature/30-login-page`.

1. Create the folders:

```powershell
New-Item -ItemType Directory -Force frontend\src, frontend\test
```

2. Create these files.

**File: `frontend/package.json`**

```json
{
  "name": "taskmanagement-frontend",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest run"
  },
  "dependencies": {
    "react": "^19.3.1",
    "react-dom": "^19.3.1"
  },
  "devDependencies": {
    "@testing-library/dom": "^10.4.2",
    "@testing-library/react": "^16.3.3",
    "@vitejs/plugin-react": "^6.4.0",
    "jsdom": "^31.3.0",
    "vite": "^8.4.5",
    "vitest": "^5.1.2"
  }
}
```

**File: `frontend/index.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Task Management</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

**File: `frontend/vite.config.js`**

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  // While developing, requests to /api go to the backend.
  server: { proxy: { '/api': 'http://localhost:3000' } },
});
```

**File: `frontend/src/main.jsx`**

```jsx
import { createRoot } from 'react-dom/client';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(<App />);
```

**File: `frontend/src/App.jsx`**

```jsx
import { useState } from 'react';
import LoginPage from './LoginPage.jsx';

export default function App() {
  const [token, setToken] = useState(() => localStorage.getItem('token'));

  function handleLogin(newToken) {
    localStorage.setItem('token', newToken);
    setToken(newToken);
  }

  function handleLogout() {
    localStorage.removeItem('token');
    setToken(null);
  }

  if (!token) {
    return <LoginPage onLogin={handleLogin} />;
  }

  return (
    <main>
      <h1>My tasks</h1>
      <p>The task list comes in Story 23.</p>
      <button onClick={handleLogout}>Logout</button>
    </main>
  );
}
```

**File: `frontend/src/LoginPage.jsx`**

```jsx
import { useState } from 'react';

export default function LoginPage({ onLogin }) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});

  async function handleSubmit(event) {
    event.preventDefault();

    const found = {};
    if (!email) found.email = 'Email is required';
    if (!password) found.password = 'Password is required';
    setErrors(found);
    if (found.email || found.password) return;

    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password }),
      });
      if (response.status === 401) {
        setErrors({ form: 'Invalid email or password' });
        return;
      }
      if (!response.ok) throw new Error('Login failed');
      const { token } = await response.json();
      onLogin(token);
    } catch {
      setErrors({ form: 'Something went wrong. Try again.' });
    }
  }

  return (
    <main>
      <h1>Login</h1>
      <form onSubmit={handleSubmit} noValidate>
        <p>
          <label>
            Email{' '}
            <input type="email" value={email} onChange={(e) => setEmail(e.target.value)} />
          </label>{' '}
          {errors.email && <span role="alert">{errors.email}</span>}
        </p>
        <p>
          <label>
            Password{' '}
            <input type="password" value={password} onChange={(e) => setPassword(e.target.value)} />
          </label>{' '}
          {errors.password && <span role="alert">{errors.password}</span>}
        </p>
        {errors.form && <p role="alert">{errors.form}</p>}
        <button type="submit">Login</button>
      </form>
    </main>
  );
}
```

3. Install and build:

```powershell
Set-Location frontend
```

```powershell
npm install
```

```powershell
npm run build
```

```powershell
Set-Location ..
```

4. Commit `frontend` with `#30`, push, and open the pull request.

| File | Job |
|---|---|
| `LoginPage.jsx` | Email, password, messages, call to the API |
| `App.jsx` | Shows Login or "My tasks", and Logout |
| `vite.config.js` | Sends `/api` requests to the API on your PC |

**Our values**

| Item | Value |
|---|---|
| Pull request | 5 |

**Check**

- [ ] The build succeeds and `main` has the `frontend` folder.

---

## Part K: Tests (Task 31)

**What:** a **test** is code that checks your code. Like a checklist the computer runs every time.

**Steps**

Follow the daily task flow with branch `feature/31-login-tests`.

1. Create these files.

**File: `backend/test/login.test.js`**

```js
const crypto = require('node:crypto');
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const request = require('supertest');
const { createApp } = require('../src/app');
const { requireLogin } = require('../src/auth');

// Made-up values, created fresh for every test run.
const jwtSecret = crypto.randomBytes(32).toString('hex');
const password = crypto.randomBytes(12).toString('hex');
const user = { id: 1, email: 'test@example.com', password_hash: bcrypt.hashSync(password, 10) };

const findUserByEmail = async (email) => (email === user.email ? user : undefined);
const login = (body, app = createApp({ findUserByEmail, jwtSecret })) =>
  request(app).post('/api/auth/login').send(body);

describe('POST /api/auth/login', () => {
  test('valid login returns 200 and a token that expires in 1 hour', async () => {
    const response = await login({ email: user.email, password });

    expect(response.status).toBe(200);
    const claims = jwt.verify(response.body.token, jwtSecret);
    expect(claims.email).toBe(user.email);
    expect(claims.exp - claims.iat).toBe(3600);
  });

  test('wrong password returns 401', async () => {
    const response = await login({ email: user.email, password: `${password}x` });

    expect(response.status).toBe(401);
    expect(response.body.error).toBe('Invalid email or password');
  });

  test('unknown email returns the same 401', async () => {
    const response = await login({ email: 'nobody@example.com', password });

    expect(response.status).toBe(401);
    expect(response.body.error).toBe('Invalid email or password');
  });

  test.each([[{}], [{ email: user.email }], [{ password }]])(
    'missing field returns 400: %#',
    async (body) => {
      expect((await login(body)).status).toBe(400);
    },
  );

  test('a password saved as plain text is not accepted', async () => {
    const app = createApp({
      findUserByEmail: async () => ({ ...user, password_hash: password }),
      jwtSecret,
    });

    expect((await login({ email: user.email, password }, app)).status).toBe(401);
  });
});

describe('protected route', () => {
  const app = express();
  app.get('/private', requireLogin(jwtSecret), (req, res) => res.json({ email: req.user.email }));

  test('without a token returns 401', async () => {
    expect((await request(app).get('/private')).status).toBe(401);
  });

  test('with a valid token returns 200', async () => {
    const token = jwt.sign({ email: user.email }, jwtSecret);
    const response = await request(app).get('/private').set('Authorization', `Bearer ${token}`);

    expect(response.status).toBe(200);
  });
});
```

**File: `frontend/test/login.test.jsx`**

```jsx
// @vitest-environment jsdom
import { afterEach, describe, expect, test, vi } from 'vitest';
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import App from '../src/App.jsx';

afterEach(() => {
  cleanup();
  localStorage.clear();
  vi.unstubAllGlobals();
});

function fillAndSubmit() {
  fireEvent.change(screen.getByLabelText('Email'), { target: { value: 'test@example.com' } });
  fireEvent.change(screen.getByLabelText('Password'), { target: { value: 'made-up-value' } });
  fireEvent.click(screen.getByRole('button', { name: 'Login' }));
}

describe('login page', () => {
  test('empty fields show required messages and send nothing', () => {
    const fetchMock = vi.fn();
    vi.stubGlobal('fetch', fetchMock);
    render(<App />);

    fireEvent.click(screen.getByRole('button', { name: 'Login' }));

    expect(screen.getByText('Email is required')).toBeTruthy();
    expect(screen.getByText('Password is required')).toBeTruthy();
    expect(fetchMock).not.toHaveBeenCalled();
  });

  test('401 shows an error and stays on the login page', async () => {
    vi.stubGlobal('fetch', vi.fn().mockResolvedValue({ status: 401, ok: false }));
    render(<App />);

    fillAndSubmit();

    expect(await screen.findByText('Invalid email or password')).toBeTruthy();
    expect(screen.getByRole('heading', { name: 'Login' })).toBeTruthy();
  });

  test('success keeps the token and shows the task list, and Logout clears it', async () => {
    vi.stubGlobal(
      'fetch',
      vi.fn().mockResolvedValue({ status: 200, ok: true, json: async () => ({ token: 'abc' }) }),
    );
    render(<App />);

    fillAndSubmit();

    expect(await screen.findByRole('heading', { name: 'My tasks' })).toBeTruthy();
    expect(localStorage.getItem('token')).toBe('abc');

    fireEvent.click(screen.getByRole('button', { name: 'Logout' }));

    expect(localStorage.getItem('token')).toBeNull();
    expect(screen.getByRole('heading', { name: 'Login' })).toBeTruthy();
  });
});
```

2. Run both:

```powershell
Set-Location backend
```

```powershell
npm test
```

```powershell
Set-Location ..\frontend
```

```powershell
npm test
```

```powershell
Set-Location ..
```

3. Commit both test folders with `#31`, push, and open the pull request.

**Our values**

| Item | Value |
|---|---|
| API tests | Jest and Supertest, 9 passed |
| Page tests | Testing Library and Vitest, 3 passed |
| Not covered yet | The real database (Step 7) |
| Pull request | 6 |

**Check**

- [ ] `npm test` passes in both folders.

---

## Repos Summary

```text
main (protected)
 └── branch → commit #task → push → pull request → approve → merge → pull → delete branch
```

## Check Yourself

1. What is the difference between commit and push?
2. Why do we not work directly on `main`?
3. What does `#29` in a commit message do?
4. Who fixes a merge conflict, and why can Git not do it?

**Answers**

1. **Commit** saves on your PC. **Push** sends it online.
2. So a half-finished or broken change does not reach the good copy.
3. After the push, it links the commit to work item 29.
4. **You** do. Git cannot know which of two different lines is right.

---

# Step 7: Azure Pipelines – Check the Code Automatically

## Before You Start: Understand Pipelines

**What:** a **pipeline** is a list of steps that a machine in Azure runs for you. Like a washing machine: set the program once, and it does the same steps every time.

- **CI** (continuous integration): every change is built and tested automatically. **This step.**
- **CD** (continuous delivery): the tested app is deployed. **Later, with Docker and AWS.**

**Words in the pipeline file** (`azure-pipelines.yml`, written in **YAML**; spaces at the start of a line matter)

| Word | Meaning |
|---|---|
| `trigger` | When to run |
| `pool` / `vmImage` | Which machine to use. It is new every run and deleted after |
| `steps` | Run from top to bottom. If one fails, the rest do not run |
| `task` | A ready-made step, such as installing Node.js |
| `script` | A command you write, such as `npm ci` |
| `workingDirectory` | The folder to run it in |
| `displayName` | The name shown in the log |

**The kinds of test**

| Test | Checks | Kitchen example |
|---|---|---|
| Unit test | One piece, with pretend data | Taste each ingredient |
| Database and login test | API and database together | Cook the dish |
| End-to-end test | Everything, as a user sees it | A customer eats it |

---

## Part A: Check Your Build Agent

**What:** an **agent** is the machine that runs the pipeline.

**Steps**

1. Open **Organization settings → Parallel jobs**.
2. Look for a free **Microsoft-hosted** job.

**Our values**

| Item | Value |
|---|---|
| Microsoft-hosted | 1 free job, 1800 minutes a month |

If you see no free job, request free parallelism, or set up a self-hosted agent on your PC.

**Check**

- [ ] You know which agent you will use.

---

## Part B: Create the Task

**What:** pipeline work is also planned on the board.

**Steps**

1. Open Story 22 → **Related Work → Add link → New item**.
2. Set **Link type** to **Child** (it shows Parent first) and type **Task**.
3. Title `Set up CI pipeline`. Fill every field and save.

**Our values**

| Item | Value |
|---|---|
| Task | 32, Activity Deployment, 3 hours, tag devops |

**Check**

- [ ] Task 32 shows under Story 22.

---

## Part C: Write the Pipeline File

**What:** the file tells the machine what to do. It lives in the root of the repo.

**Steps**

1. `git switch main`, `git pull`, `git switch -c feature/32-ci-pipeline`.
2. Set Task 32 to **Active**.
3. Create `azure-pipelines.yml`:

```yaml
# CI: install, test and build on every change to main.
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: UseNode@1
  inputs:
    version: '22.x'
  displayName: Install Node.js

- script: npm ci
  workingDirectory: backend
  displayName: Install API packages

- script: npm test
  workingDirectory: backend
  displayName: Test the API

- script: npm ci
  workingDirectory: frontend
  displayName: Install page packages

- script: npm test
  workingDirectory: frontend
  displayName: Test the page

- script: npm run build
  workingDirectory: frontend
  displayName: Build the page
```

4. `git add azure-pipelines.yml`, `git commit -m "Add CI pipeline file #32"`, `git push -u origin feature/32-ci-pipeline`.

**Our values**

| Item | Value |
|---|---|
| Branch | `feature/32-ci-pipeline` |
| File | `azure-pipelines.yml` |
| Commit message | `Add CI pipeline file #32` |

**Check**

- [ ] Repos → Files, on your branch, shows the file.

---

## Part D: Create and Run the Pipeline

**What:** tell Azure where your YAML file is, then run it.

**Steps**

1. **Pipelines → Create Pipeline → Azure Repos Git →** your repo.
2. **Existing Azure Pipelines YAML file** → choose your **branch** → `/azure-pipelines.yml`.
3. Select **Run**.
4. Open **Job** and read each step's log.

**Reading the log:** `added ... packages` appears every run, because the machine is new. Warnings from test tools are normal here. Do not run `npm audit fix --force`, it can change tool versions.

**Our values**

| Item | Value |
|---|---|
| YAML file | `/azure-pipelines.yml` |
| Branch | `feature/32-ci-pipeline` |
| Tests in the log | 9 passed (API), 3 passed (page) |

**Check**

- [ ] The run is green, and you can find "9 passed" and "3 passed" in the logs.

---

## Part E: Merge It

**What:** put the pipeline file into `main`.

**Steps**

1. Open a pull request into `main` and link **32**.
2. **Approve** → **Complete**.
3. Update your PC (Step 6 Part F).

**Our values**

| Item | Value |
|---|---|
| Pull request | 7 |

**Check**

- [ ] The merge starts a run by itself, labelled **Individual CI**.

---

## Part F: Every Pull Request Must Pass

**What:** **build validation** runs the pipeline **before** the merge. **Complete** stays blocked until it is green.

**Why:** `trigger: main` runs only after the merge, when broken code is already in.

**Steps**

1. **Repos → Branches →** policies of `main`.
2. Under **Build Validation**, select **+**.
3. Choose your pipeline, keep **Automatic** and **Required**, name it, **Save**.

**Prove it:** on a new branch add one line to `README.md`, push, and open a pull request linked to 32.

**Our values**

| Item | Value |
|---|---|
| Policy name | CI - test and build |
| Proof | Pull request 8 |

**Before merge and after merge**

| When | What the pipeline answers |
|---|---|
| Before merge | Is my change safe to add? |
| After merge | Is the real `main` still good? |

**Check**

- [ ] The pull request shows the build in its checks, and **Complete** appears only after it is green.

---

## Part G: Test With a Real Database

**What:** the pipeline starts a temporary PostgreSQL database, runs your SQL, and tries a real login. The database is deleted after the run.

**Steps**

On branch `feature/28-pipeline-database`, change `azure-pipelines.yml`.

1. Add this **between** `pool` and `steps`:

```yaml
# A temporary PostgreSQL database. It is deleted when the run ends.
# No password: it holds only test data and lives only inside this run.
resources:
  containers:
  - container: postgres
    image: postgres:16
    ports:
    - 5432:5432
    env:
      POSTGRES_HOST_AUTH_METHOD: trust

services:
  postgres: postgres
```

2. Add these two steps **after** "Test the API":

```yaml
- script: |
    set -e
    for i in $(seq 1 30); do
      pg_isready -h localhost -U postgres && break
      sleep 2
    done
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/001_create_users.sql
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/seed.sql
    psql -h localhost -U postgres -c "SELECT email, left(password_hash, 4) AS hash_starts_with FROM users;"
  displayName: Run the SQL in a real database

- script: |
    set -e
    export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
    export JWT_SECRET=$(openssl rand -hex 32)
    node src/server.js &
    API=$!
    trap 'kill $API' EXIT
    sleep 3
    # The password below is the made-up test value from database/seed.sql.
    check() {
      code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Content-Type: application/json' \
        -d "{\"email\":\"test@example.com\",\"password\":\"$1\"}" http://localhost:3000/api/auth/login)
      echo "$2: got $code, expected $3"
      [ "$code" = "$3" ]
    }
    check made-up-test-password "Correct password" 200
    check wrong-value "Wrong password" 401
  workingDirectory: backend
  displayName: Log in against the real database
```

3. Commit with `#28`, push, open the pull request, read the logs, merge.

`POSTGRES_HOST_AUTH_METHOD: trust` means no password. Use it **only** for a throwaway test database.

**Our values**

| Item | Value |
|---|---|
| Pull request | 9 |
| SQL log | `CREATE TABLE`, `INSERT 0 1`, stored password starts with `$2a$` (hashed) |
| Login log | Correct password 200, wrong password 401 |

**Check**

- [ ] Read both logs. A green tick alone is not proof.

---

## Part H: Test the Whole Login in a Real Browser

**What:** an **end-to-end test**. A real browser in the pipeline uses your login page, which calls your real API and database.

**Steps**

Work on branch `feature/30-login-e2e`.

1. Create the folder `frontend\e2e` and this file.

**File: `frontend/e2e/login.e2e.mjs`**

```js
// End-to-end test: a real browser uses the login page,
// which calls the real API, which reads the real database.
import assert from 'node:assert/strict';
import { chromium } from 'playwright-core';

const url = 'http://localhost:5173';
// Made-up test values from database/seed.sql.
const email = 'test@example.com';
const password = 'made-up-test-password';

// Use the Google Chrome already installed on the pipeline machine.
const browser = await chromium.launch({ channel: 'chrome' });
try {
  const page = await browser.newPage();
  page.setDefaultTimeout(15000);
  await page.goto(url);
  const loginButton = page.getByRole('button', { name: 'Login' });

  await loginButton.click();
  await page.getByText('Email is required').waitFor();
  await page.getByText('Password is required').waitFor();
  console.log('PASS 1: empty fields show "required"');

  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill('wrong-value');
  await loginButton.click();
  await page.getByText('Invalid email or password').waitFor();
  console.log('PASS 2: wrong password shows the message and stays on Login');

  await page.getByLabel('Password').fill(password);
  await loginButton.click();
  await page.getByRole('heading', { name: 'My tasks' }).waitFor();
  console.log('PASS 3: correct password opens "My tasks"');

  const token = await page.evaluate(() => localStorage.getItem('token'));
  assert.ok(token, 'no token was kept');
  console.log('PASS 4: the token is kept in the browser');
} finally {
  await browser.close();
}
```

2. Add this step at the **end** of `azure-pipelines.yml`:

```yaml
- script: |
    set -e
    export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
    export JWT_SECRET=$(openssl rand -hex 32)
    node ../backend/src/server.js &
    API=$!
    # Start Vite with node, not npx, so that kill stops the server itself.
    node node_modules/vite/bin/vite.js --port 5173 --strictPort &
    PAGE=$!
    trap 'kill $API $PAGE' EXIT
    curl -s -o /dev/null --retry 30 --retry-delay 1 --retry-connrefused http://localhost:5173
    # Installed only for this run. It drives the Chrome already on the machine.
    npm install --no-save playwright-core@1
    node e2e/login.e2e.mjs
  workingDirectory: frontend
  displayName: Log in through the page in a real browser
```

3. Commit with `#30`, push, open the pull request, read the log, merge.

💡 **Read warnings even in a green run.** Ours warned **STDIO streams did not close**: the page server was still running. Starting it with `node` instead of `npx` fixed it.

**Our values**

| Item | Value |
|---|---|
| Pull request | 10 |
| Log | Four `PASS` lines |

**Check**

- [ ] The log shows four `PASS` lines.

---

## Part I: Close the Finished Work

**What:** close a task only when there is **proof**.

**Steps**

1. Open the task and set **Completed** hours.
2. Write a comment with the proof.
3. Set **State: Closed** and press `Ctrl+S`. Azure then locks **Remaining** hours.

**Our values**

| Task | Proof |
|---|---|
| 28 users table | SQL ran in PostgreSQL |
| 29 login API | 200 and 401 against the real database |
| 30 login page | Browser test; Logout in the page tests |
| 31 tests | All tests passed in the pipeline |
| 32 CI pipeline | Pull request 8 was checked before merge |

**Story 22 stays Active.** Rule 5 says the token is sent with every API request, and there is no second request yet. It comes with Story 23.

**Check**

- [ ] Tasks 28–32 are **Closed** and Story 22 is **Active**.

---

## The Full Pipeline File

This is the file at the **end of Step 7**. Later steps add more; the final file is near the end of these notes.

```yaml
# CI: install, test and build on every change to main.
trigger:
- main

pool:
  vmImage: ubuntu-latest

# A temporary PostgreSQL database. It is deleted when the run ends.
# No password: it holds only test data and lives only inside this run.
resources:
  containers:
  - container: postgres
    image: postgres:16
    ports:
    - 5432:5432
    env:
      POSTGRES_HOST_AUTH_METHOD: trust

services:
  postgres: postgres

steps:
- task: UseNode@1
  inputs:
    version: '22.x'
  displayName: Install Node.js

- script: npm ci
  workingDirectory: backend
  displayName: Install API packages

- script: npm test
  workingDirectory: backend
  displayName: Test the API

- script: |
    set -e
    for i in $(seq 1 30); do
      pg_isready -h localhost -U postgres && break
      sleep 2
    done
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/001_create_users.sql
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/seed.sql
    psql -h localhost -U postgres -c "SELECT email, left(password_hash, 4) AS hash_starts_with FROM users;"
  displayName: Run the SQL in a real database

- script: |
    set -e
    export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
    export JWT_SECRET=$(openssl rand -hex 32)
    node src/server.js &
    API=$!
    trap 'kill $API' EXIT
    sleep 3
    # The password below is the made-up test value from database/seed.sql.
    check() {
      code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Content-Type: application/json' \
        -d "{\"email\":\"test@example.com\",\"password\":\"$1\"}" http://localhost:3000/api/auth/login)
      echo "$2: got $code, expected $3"
      [ "$code" = "$3" ]
    }
    check made-up-test-password "Correct password" 200
    check wrong-value "Wrong password" 401
  workingDirectory: backend
  displayName: Log in against the real database

- script: npm ci
  workingDirectory: frontend
  displayName: Install page packages

- script: npm test
  workingDirectory: frontend
  displayName: Test the page

- script: npm run build
  workingDirectory: frontend
  displayName: Build the page


- script: |
    set -e
    export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
    export JWT_SECRET=$(openssl rand -hex 32)
    node ../backend/src/server.js &
    API=$!
    # Start Vite with node, not npx, so that kill stops the server itself.
    node node_modules/vite/bin/vite.js --port 5173 --strictPort &
    PAGE=$!
    trap 'kill $API $PAGE' EXIT
    curl -s -o /dev/null --retry 30 --retry-delay 1 --retry-connrefused http://localhost:5173
    # Installed only for this run. It drives the Chrome already on the machine.
    npm install --no-save playwright-core@1
    node e2e/login.e2e.mjs
  workingDirectory: frontend
  displayName: Log in through the page in a real browser
```

---

## Pipelines Summary

```text
pull request → install → unit tests → database → login → build → browser test
            → green + approval → merge → the same checks run again on main
```

It **checks** the app. It does **not deploy** it yet.

## Check Yourself

1. What is CI?
2. Why does the pipeline run both before and after a merge?
3. What is the difference between a unit test and an end-to-end test?
4. Why is a green tick not enough proof?

**Answers**

1. Every change is built and tested automatically.
2. Before: is the change safe? After: is `main` still good?
3. A **unit test** checks one piece. An **end-to-end test** checks everything together, like a user.
4. A step may not test what you think, or may have warnings. Read the log.

---

## Where You Are After Step 7

```text
Story → tasks → branch → commit → pull request → pipeline → approval → merge → proof → Closed

📘 Story 22: Log in        → Active (rule 5 needs Story 23)
   ├── ✅ 28 · ✅ 29 · ✅ 30 · ✅ 31 · ✅ 32
📘 Story 23: Task CRUD     → New
   └── ⬜ 24 · ⬜ 25 · ⬜ 26 · ⬜ 27
```

---

# Step 8: Task CRUD – The Whole Cycle Again

## Before You Start: Understand This Step

**What:** you build the task list with the same cycle as login, and learn to read a red pipeline, undo a commit, close stories and tag a version. CRUD means **C**reate, **R**ead, **U**pdate, **D**elete.

**Everyday example:** you cooked one dish with help. Now you cook a second one with the same method.

**The parts of Step 8**

| Parts | You practise | Task |
|---|---|---|
| A–D | Tasks table, tested in the pipeline | 24 |
| E–H | Tasks API and its tests | 25 |
| I–L | Task page and its tests | 26 |
| M–P | Red pipeline, read the log, `git revert` | 27 |
| Q–S | Close stories and features, tag, add a backlog story | |

## Part A: Start Task 24 and Make Its Branch

**What:** say on the board that work has started, then make a separate branch for it.

**Steps**

1. Open Story **23** → **State: Active** → Save.
2. Open Task **24** → **State: Active** → Save.
3. On Task 24, under **Development**, select **create a branch**. Name `feature/24-tasks-table`, based on `main`. Task 24 is already linked. **Create**.
4. On your PC:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git fetch
```

```powershell
git switch feature/24-tasks-table
```

**Our values**

| Item | Value |
|---|---|
| Branch | `feature/24-tasks-table` |
| Story states | New, Active, Resolved, Closed |
| Task states | New, Active, Closed |

**Check**

- [ ] `git status` shows the branch, and Task 24 lists it under **Development**.

---

## Part B: Write the Tasks Table (Task 24)

**What:** a **migration script** is a SQL file that changes the database. The number in the name gives the order: `001` first, then `002`.

**Steps**

1. Read Task 24's **Description**.
2. On branch `feature/24-tasks-table`, create the file:

**File: `database/002_create_tasks.sql`**

```sql
CREATE TABLE tasks (
    id          SERIAL PRIMARY KEY,
    user_id     INTEGER NOT NULL REFERENCES users (id),
    title       VARCHAR(200) NOT NULL,
    description TEXT,
    due_date    DATE,
    status      VARCHAR(20) NOT NULL DEFAULT 'To Do'
                CHECK (status IN ('To Do', 'In Progress', 'Done')),
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Makes "show my tasks" fast.
CREATE INDEX tasks_user_id_idx ON tasks (user_id);
```

3. Commit and push:

```powershell
git add database\002_create_tasks.sql
```

```powershell
git commit -m "Add tasks table #24"
```

```powershell
git push
```

| Line | Meaning |
|---|---|
| `id SERIAL PRIMARY KEY` | A unique number for each task, filled in automatically |
| `user_id ... REFERENCES users (id)` | Whose task it is. It must be a real user |
| `NOT NULL` | Cannot be empty |
| `DEFAULT 'To Do'` | Used when no status is given |
| `CHECK (status IN ...)` | Only these three words are accepted |
| `CREATE INDEX` | Like a book index: finds one user's tasks fast |

**Our values**

| Item | Value |
|---|---|
| Task | 24, 3 hours |
| Branch | `feature/24-tasks-table` |
| File | `database/002_create_tasks.sql` |
| Commit message | `Add tasks table #24` |

**Check**

- [ ] **Repos → Files**, on your branch, shows the file, and Task 24 shows the commit. The SQL has **not been run yet**. Part C does that.

---

## Part C: Prove the SQL in the Pipeline

**What:** the pipeline runs the SQL files **by name**, so a new file must be added to it. Then we test that a bad value is refused.

**Steps**

1. On the same branch, in `azure-pipelines.yml`, add this line after the `001_create_users.sql` line:

```yaml
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/002_create_tasks.sql
```

2. Add these lines at the end of the same step, before `displayName`:

```yaml
    # A wrong status must be refused by the table.
    if psql -h localhost -U postgres -c "INSERT INTO tasks (user_id, title, status) VALUES (1, 'Check', 'Finished');"; then
      echo "FAIL: the wrong status was saved"
      exit 1
    fi
    echo "PASS: the wrong status was refused"
```

3. Commit with `#24`, push, and open a pull request into `main` linked to 24.
4. Wait for the check, then read the log of **Run the SQL in a real database**.

💡 The log shows an `ERROR` line here, and that is **good**: it is the database refusing `Finished`. This is called a **negative test**.

**Our values**

| Item | Value |
|---|---|
| Pull request | 11 |
| Run | 20261223.11 |

**Check**

- [ ] The log has `CREATE TABLE`, `CREATE INDEX` and `PASS: the wrong status was refused`.

---

## Part D: Merge and Close Task 24

**What:** finish the cycle: merge, close with proof, update your PC.

**Steps**

1. On the pull request: **Approve** → **Complete**. Untick *Complete associated work items*, keep *Delete source branch* ticked → **Complete merge**.
2. Open Task 24: set **Completed** hours, write the proof as a comment, **State: Closed**, `Ctrl+S`.
3. Check **Pipelines**: a new run on `main` starts by itself. It must be green.
4. On your PC:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git fetch --prune
```

```powershell
git branch -d feature/24-tasks-table
```

**Our values**

| Item | Value |
|---|---|
| Run on `main` | 20261223.12, passed |
| Task 24 | **Closed**, Completed 3 hours |
| Story 23 | **Active** (tasks 25, 26 and 27 are still open) |

**Check**

- [ ] The pull request shows **Completed**, Task 24 is **Closed**, and `git status` shows `main`.

---

## Part E: Start Task 25 (Tasks API)

**What:** the **API** is the part that adds, reads, changes and deletes tasks. Read the task before writing any code.

**Steps**

1. Open Task **25**, read the **Description**, set **State: Active**, save.
2. Under **Development → create a branch**: `feature/25-tasks-api`, based on `main`.
3. On your PC: `git fetch`, then `git switch feature/25-tasks-api`.

**What Task 25 asks for**

| Request | Meaning |
|---|---|
| `GET /api/tasks` | List my tasks |
| `GET /api/tasks/:id` | Show one task |
| `POST /api/tasks` | Create |
| `PUT /api/tasks/:id` | Update |
| `DELETE /api/tasks/:id` | Delete |

**Rules:** every request needs the login token; title is required; each user sees only their own tasks; another user's task answers **404** (not found).

**Our values**

| Item | Value |
|---|---|
| Task | 25, 6 hours |
| Branch | `feature/25-tasks-api` |

**Check**

- [ ] Task 25 is **Active** and shows the branch under **Development**.

---

## Part F: Write the Tasks API (Task 25)

**What:** the rules and database queries for tasks, plus tests that use a pretend database.

**Steps**

Work on branch `feature/25-tasks-api`.

1. Create the new files and replace `app.js` and `server.js` with these.

**File: `backend/src/tasks.js`**

```js
const express = require('express');

const STATUSES = ['To Do', 'In Progress', 'Done'];

function isRealDate(text) {
  if (typeof text !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(text)) return false;
  const date = new Date(`${text}T00:00:00Z`);
  return !Number.isNaN(date.getTime()) && date.toISOString().startsWith(text);
}

// Checks what the user sent. Returns either { error } or { task }.
function readTask(body, defaultStatus) {
  const { title, description, due_date: dueDate, status = defaultStatus } = body || {};

  if (typeof title !== 'string' || !title.trim()) return { error: 'Title is required' };
  if (title.trim().length > 200) return { error: 'Title is too long (200 characters at most)' };
  if (description != null && typeof description !== 'string') {
    return { error: 'Description must be text' };
  }
  if (dueDate && !isRealDate(dueDate)) return { error: 'Due date must look like 2026-12-31' };
  if (!STATUSES.includes(status)) return { error: `Status must be one of: ${STATUSES.join(', ')}` };

  return {
    task: {
      title: title.trim(),
      description: description || null,
      due_date: dueDate || null,
      status,
    },
  };
}

// store is passed in, so tests can run without a database.
// Every store function gets the user id, so a user only reaches their own tasks.
function createTaskRoutes(store) {
  const router = express.Router();
  const notFound = (res) => res.status(404).json({ error: 'Task not found' });
  // An id that is not a small whole number cannot exist.
  const validId = (id) => /^[1-9]\d{0,8}$/.test(id);

  router.get('/', async (req, res) => {
    res.json(await store.list(req.userId));
  });

  router.get('/:id', async (req, res) => {
    if (!validId(req.params.id)) return notFound(res);
    const task = await store.get(req.userId, Number(req.params.id));
    return task ? res.json(task) : notFound(res);
  });

  router.post('/', async (req, res) => {
    const { error, task } = readTask(req.body, 'To Do');
    if (error) return res.status(400).json({ error });
    return res.status(201).json(await store.create(req.userId, task));
  });

  // An update replaces the whole task, so the status must be sent.
  router.put('/:id', async (req, res) => {
    if (!validId(req.params.id)) return notFound(res);
    const { error, task } = readTask(req.body);
    if (error) return res.status(400).json({ error });
    const saved = await store.update(req.userId, Number(req.params.id), task);
    return saved ? res.json(saved) : notFound(res);
  });

  router.delete('/:id', async (req, res) => {
    if (!validId(req.params.id)) return notFound(res);
    const removed = await store.remove(req.userId, Number(req.params.id));
    return removed ? res.status(204).end() : notFound(res);
  });

  return router;
}

module.exports = { createTaskRoutes };
```

**File: `backend/src/taskStore.js`**

```js
// The database side of tasks. Every query filters by user_id.
// $1, $2 keep the user's text apart from the SQL (no SQL injection).
const COLUMNS = "id, title, description, to_char(due_date, 'YYYY-MM-DD') AS due_date, status";

function createTaskStore(pool) {
  const rows = async (sql, values) => (await pool.query(sql, values)).rows;

  return {
    list: (userId) => rows(`SELECT ${COLUMNS} FROM tasks WHERE user_id = $1 ORDER BY id`, [userId]),

    get: async (userId, id) =>
      (await rows(`SELECT ${COLUMNS} FROM tasks WHERE user_id = $1 AND id = $2`, [userId, id]))[0],

    create: async (userId, t) =>
      (
        await rows(
          `INSERT INTO tasks (user_id, title, description, due_date, status)
           VALUES ($1, $2, $3, $4, $5) RETURNING ${COLUMNS}`,
          [userId, t.title, t.description, t.due_date, t.status],
        )
      )[0],

    update: async (userId, id, t) =>
      (
        await rows(
          `UPDATE tasks
           SET title = $3, description = $4, due_date = $5, status = $6,
               updated_at = CURRENT_TIMESTAMP
           WHERE user_id = $1 AND id = $2 RETURNING ${COLUMNS}`,
          [userId, id, t.title, t.description, t.due_date, t.status],
        )
      )[0],

    remove: async (userId, id) =>
      (await rows('DELETE FROM tasks WHERE user_id = $1 AND id = $2 RETURNING id', [userId, id]))
        .length > 0,
  };
}

module.exports = { createTaskStore };
```

**File: `backend/src/app.js`**

```js
const express = require('express');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const { requireLogin } = require('./auth');
const { createTaskRoutes } = require('./tasks');

// findUserByEmail is passed in, so tests can run without a database.
function createApp({ findUserByEmail, jwtSecret, tasks }) {
  const app = express();
  app.use(express.json());

  app.post('/api/auth/login', async (req, res) => {
    const { email, password } = req.body || {};
    if (typeof email !== 'string' || typeof password !== 'string' || !email || !password) {
      return res.status(400).json({ error: 'Email and password are required' });
    }

    const user = await findUserByEmail(email);
    const ok = user && (await bcrypt.compare(password, user.password_hash));
    if (!ok) {
      return res.status(401).json({ error: 'Invalid email or password' });
    }

    const token = jwt.sign({ sub: String(user.id), email: user.email }, jwtSecret, {
      expiresIn: '1h',
    });
    return res.json({ token });
  });

  // Every task request must carry a valid login token.
  const whoAmI = (req, res, next) => {
    req.userId = Number(req.user.sub);
    next();
  };
  app.use('/api/tasks', requireLogin(jwtSecret), whoAmI, createTaskRoutes(tasks));

  return app;
}

module.exports = { createApp };
```

**File: `backend/src/server.js`**

```js
const { Pool } = require('pg');
const { createApp } = require('./app');
const { createTaskStore } = require('./taskStore');

// Secrets come from environment variables, never from the code.
const { DATABASE_URL, JWT_SECRET, PORT = 3000 } = process.env;
if (!DATABASE_URL || !JWT_SECRET) {
  console.error('Set DATABASE_URL and JWT_SECRET before starting the app.');
  process.exit(1);
}

const pool = new Pool({ connectionString: DATABASE_URL });

async function findUserByEmail(email) {
  const result = await pool.query(
    'SELECT id, email, password_hash FROM users WHERE email = $1',
    [email],
  );
  return result.rows[0];
}

const tasks = createTaskStore(pool);

createApp({ findUserByEmail, jwtSecret: JWT_SECRET, tasks }).listen(PORT, () => {
  console.log(`API running on port ${PORT}`);
});
```

**File: `backend/test/tasks.test.js`**

```js
const crypto = require('node:crypto');
const jwt = require('jsonwebtoken');
const request = require('supertest');
const { createApp } = require('../src/app');

const jwtSecret = crypto.randomBytes(32).toString('hex');

// A pretend database kept in memory, so no PostgreSQL is needed.
function memoryStore() {
  let tasks = [];
  let nextId = 1;
  const mine = (userId) => (t) => t.userId === userId;
  const view = ({ userId, ...task }) => task;
  return {
    list: async (userId) => tasks.filter(mine(userId)).map(view),
    get: async (userId, id) => tasks.filter(mine(userId)).map(view).find((t) => t.id === id),
    create: async (userId, data) => {
      const task = { id: nextId++, userId, ...data };
      tasks.push(task);
      return view(task);
    },
    update: async (userId, id, data) => {
      const task = tasks.find((t) => t.userId === userId && t.id === id);
      if (!task) return undefined;
      Object.assign(task, data);
      return view(task);
    },
    remove: async (userId, id) => {
      const before = tasks.length;
      tasks = tasks.filter((t) => !(t.userId === userId && t.id === id));
      return tasks.length < before;
    },
  };
}

let app;
beforeEach(() => {
  app = createApp({ findUserByEmail: async () => undefined, jwtSecret, tasks: memoryStore() });
});

// Sends a request as the given user.
const as = (userId) => {
  const token = jwt.sign({ sub: String(userId) }, jwtSecret);
  const send = (method) => (url) => request(app)[method](url).set('Authorization', `Bearer ${token}`);
  return { get: send('get'), post: send('post'), put: send('put'), delete: send('delete') };
};

const addTask = async (userId = 1) =>
  (await as(userId).post('/api/tasks').send({ title: 'Buy milk' })).body;

describe('tasks API', () => {
  test('without a token every request is refused', async () => {
    expect((await request(app).get('/api/tasks')).status).toBe(401);
    expect((await request(app).post('/api/tasks').send({ title: 'x' })).status).toBe(401);
  });

  test('a new task starts as To Do and is listed', async () => {
    const created = await as(1).post('/api/tasks').send({ title: 'Buy milk' });

    expect(created.status).toBe(201);
    expect(created.body.status).toBe('To Do');
    expect((await as(1).get('/api/tasks')).body).toHaveLength(1);
  });

  test('an empty title is refused and nothing is saved', async () => {
    const response = await as(1).post('/api/tasks').send({ title: '   ' });

    expect(response.status).toBe(400);
    expect(response.body.error).toBe('Title is required');
    expect((await as(1).get('/api/tasks')).body).toHaveLength(0);
  });

  test.each([[{ status: 'Finished' }], [{ due_date: '2026-02-30' }]])(
    'a wrong value is refused: %j',
    async (wrong) => {
      const response = await as(1).post('/api/tasks').send({ title: 'x', ...wrong });

      expect(response.status).toBe(400);
    },
  );

  test('a task can be changed', async () => {
    const task = await addTask();
    const response = await as(1)
      .put(`/api/tasks/${task.id}`)
      .send({ title: 'Buy bread', status: 'Done', due_date: '2026-12-31' });

    expect(response.status).toBe(200);
    expect((await as(1).get(`/api/tasks/${task.id}`)).body).toMatchObject({
      title: 'Buy bread',
      status: 'Done',
      due_date: '2026-12-31',
    });
  });

  test('a task can be deleted', async () => {
    const task = await addTask();

    expect((await as(1).delete(`/api/tasks/${task.id}`)).status).toBe(204);
    expect((await as(1).get(`/api/tasks/${task.id}`)).status).toBe(404);
  });

  test("another user cannot see, change or delete my task", async () => {
    const task = await addTask(1);
    const url = `/api/tasks/${task.id}`;

    expect((await as(2).get('/api/tasks')).body).toHaveLength(0);
    expect((await as(2).get(url)).status).toBe(404);
    expect((await as(2).put(url).send({ title: 'x', status: 'Done' })).status).toBe(404);
    expect((await as(2).delete(url)).status).toBe(404);
    expect((await as(1).get(url)).body.title).toBe('Buy milk');
  });

  test('an id that is not a number gives 404', async () => {
    expect((await as(1).get('/api/tasks/abc')).status).toBe(404);
  });
});
```

2. Test, commit and push:

```powershell
Set-Location backend
```

```powershell
npm test
```

```powershell
Set-Location ..
```

```powershell
git add backend/src backend/test/tasks.test.js
```

```powershell
git commit -m "Add tasks API with tests #25"
```

```powershell
git push
```

| File | Job |
|---|---|
| `tasks.js` | The five requests and the checks on what the user sends |
| `taskStore.js` | The database queries. Each one filters by `user_id` |
| `app.js` | Puts the login check in front of every task request |
| `tasks.test.js` | 9 tests, including "another user cannot touch my task" |

**History:** **Repos → Commits** (choose your branch) lists every saved change, newest first.

**Our values**

| Item | Value |
|---|---|
| Tests | 18 passed (9 login + 9 tasks) |

**Check**

- [ ] `npm test` passes and Task 25 shows the commit. The API has **not** run against a real database yet.

---

## Part G: Prove the Tasks API With the Real Database

**What:** the Part F tests used a pretend database. Now the pipeline runs the real queries.

**Steps**

Work on branch `feature/25-tasks-api`.

1. Create the folder `backend\e2e` and this file.

**File: `backend/e2e/tasks.e2e.mjs`**

```js
// Uses the tasks API the way the page will, against the real database.
import assert from 'node:assert/strict';

const url = 'http://localhost:3000/api';

async function call(method, path, token, body) {
  const response = await fetch(url + path, {
    method,
    headers: {
      'Content-Type': 'application/json',
      ...(token && { Authorization: `Bearer ${token}` }),
    },
    body: body && JSON.stringify(body),
  });
  const text = await response.text();
  return { status: response.status, body: text ? JSON.parse(text) : null };
}

// Made-up test users. The first comes from database/seed.sql.
async function login(email, password) {
  const response = await call('POST', '/auth/login', null, { email, password });
  assert.equal(response.status, 200, `login failed for ${email}`);
  return response.body.token;
}
const me = await login('test@example.com', 'made-up-test-password');
const other = await login('other@example.com', 'made-up-other-password');

assert.equal((await call('GET', '/tasks')).status, 401);
console.log('PASS 1: no token is refused (401)');

const created = await call('POST', '/tasks', me, { title: 'Buy milk' });
assert.equal(created.status, 201);
assert.equal(created.body.status, 'To Do');
console.log('PASS 2: a task is created as To Do');

assert.equal((await call('POST', '/tasks', me, { title: '' })).status, 400);
assert.equal((await call('GET', '/tasks', me)).body.length, 1);
console.log('PASS 3: an empty title is refused and nothing is saved');

const path = `/tasks/${created.body.id}`;
const change = { title: 'Buy bread', status: 'Done', due_date: '2026-12-31' };
assert.equal((await call('PUT', path, me, change)).status, 200);
const saved = (await call('GET', path, me)).body;
assert.deepEqual([saved.title, saved.status, saved.due_date], ['Buy bread', 'Done', '2026-12-31']);
console.log('PASS 4: the change is saved');

assert.equal((await call('GET', '/tasks', other)).body.length, 0);
assert.equal((await call('GET', path, other)).status, 404);
assert.equal((await call('PUT', path, other, change)).status, 404);
assert.equal((await call('DELETE', path, other)).status, 404);
console.log('PASS 5: another user cannot see, change or delete it (404)');

assert.equal((await call('DELETE', path, me)).status, 204);
assert.equal((await call('GET', path, me)).status, 404);
console.log('PASS 6: the task is deleted');
```

2. In `azure-pipelines.yml`, add this step **after** "Log in against the real database":

```yaml
- script: |
    set -e
    # A second made-up user, to prove that users cannot touch each other's tasks.
    psql -h localhost -U postgres -v ON_ERROR_STOP=1 -c "INSERT INTO users (email, password_hash) VALUES ('other@example.com', crypt('made-up-other-password', gen_salt('bf')));"
    export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
    export JWT_SECRET=$(openssl rand -hex 32)
    node src/server.js &
    API=$!
    trap 'kill $API' EXIT
    sleep 3
    node e2e/tasks.e2e.mjs
  workingDirectory: backend
  displayName: Use the tasks API with the real database
```

3. Commit with `#25`, push, open a pull request into `main` linked to 25.
4. Read the log of **Use the tasks API with the real database**.

**Our values**

| Item | Value |
|---|---|
| Pull request | 12 |
| Run | 20261223.13, six `PASS` lines |

**Check**

- [ ] The log shows six `PASS` lines. `PASS 5` proves users cannot touch each other's tasks.

---

## Part H: Merge and Close Task 25

**What:** the same finish as Part D.

**Steps**

1. **Approve** → **Complete** (untick *Complete associated work items*, keep *Delete source branch* ticked).
2. Task 25: set **Completed** hours, write the proof, **State: Closed**, `Ctrl+S`.
3. **Pipelines**: the run on `main` must be green.
4. On your PC: `git switch main`, `git pull`, `git fetch --prune`, `git branch -d feature/25-tasks-api`.

**Our values**

| Item | Value |
|---|---|
| Run on `main` | 20261223.14, passed |
| Task 25 | **Closed**, Completed 6 hours |

**Check**

- [ ] Task 25 is **Closed**. Story 23 stays **Active**: tasks 26 and 27 are open.

---

## Part I: Start Task 26

**What:** the start of the page task, the same way as Part E.

**Steps**

1. Open Task 26, read the description, set **State: Active**, `Ctrl+S`.
2. In **Development**, **create a branch** named `feature/26-task-page`, based on `main`.
3. On your PC:

```powershell
git fetch
```

```powershell
git switch feature/26-task-page
```

**Our values**

| Item | Value |
|---|---|
| Task | 26, 8 hours |
| Branch | `feature/26-task-page` |

**Check**

- [ ] Task 26 is **Active**, shows the branch, and `git status` names it.

---

## Part J: Write the Task Page (Task 26)

**What:** the screen to add, edit and delete tasks, with tests that use a pretend API.

**Steps**

Work on branch `feature/26-task-page`.

1. Create `TaskPage.jsx` and `tasks.test.jsx`, and replace `App.jsx` and `login.test.jsx`.

**File: `frontend/src/TaskPage.jsx`**

```jsx
import { useEffect, useState } from 'react';

const STATUSES = ['To Do', 'In Progress', 'Done'];
const EMPTY = { title: '', description: '', due_date: '', status: 'To Do' };

export default function TaskPage({ token, onLogout }) {
  const [tasks, setTasks] = useState([]);
  const [form, setForm] = useState(EMPTY);
  const [editingId, setEditingId] = useState(null);
  const [error, setError] = useState('');

  // Every request to the tasks API carries the login token.
  async function call(method, path, body) {
    const response = await fetch(`/api/tasks${path}`, {
      method,
      headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${token}` },
      body: body && JSON.stringify(body),
    });
    // The token is old or wrong: go back to Login.
    if (response.status === 401) {
      onLogout();
      return null;
    }
    const data = response.status === 204 ? {} : await response.json();
    if (!response.ok) throw new Error(data.error);
    return data;
  }

  // Runs one action and shows a message if it fails.
  async function run(action) {
    setError('');
    try {
      await action();
    } catch (problem) {
      setError(problem.message || 'Something went wrong. Try again.');
    }
  }

  async function load() {
    const list = await call('GET', '');
    if (list) setTasks(list);
  }

  // Show my tasks when the page opens.
  useEffect(() => {
    run(load);
  }, []);

  function change(name) {
    return (event) => setForm({ ...form, [name]: event.target.value });
  }

  function reset() {
    setForm(EMPTY);
    setEditingId(null);
    setError('');
  }

  function edit(task) {
    setEditingId(task.id);
    setForm({
      title: task.title,
      description: task.description || '',
      due_date: task.due_date || '',
      status: task.status,
    });
    setError('');
  }

  function save(event) {
    event.preventDefault();
    if (!form.title.trim()) {
      setError('Title is required');
      return;
    }
    run(async () => {
      const saved = editingId
        ? await call('PUT', `/${editingId}`, form)
        : await call('POST', '', form);
      if (!saved) return;
      reset();
      await load();
    });
  }

  function remove(task) {
    if (!window.confirm(`Delete "${task.title}"?`)) return;
    run(async () => {
      if (!(await call('DELETE', `/${task.id}`))) return;
      if (editingId === task.id) reset();
      await load();
    });
  }

  return (
    <main>
      <h1>My tasks</h1>
      <button onClick={onLogout}>Logout</button>

      <h2>{editingId ? 'Edit task' : 'Add task'}</h2>
      <form onSubmit={save} noValidate>
        <p>
          <label>
            Title <input value={form.title} maxLength={200} onChange={change('title')} />
          </label>
        </p>
        <p>
          <label>
            Description <textarea value={form.description} onChange={change('description')} />
          </label>
        </p>
        <p>
          <label>
            Due date <input type="date" value={form.due_date} onChange={change('due_date')} />
          </label>
        </p>
        <p>
          <label>
            Status{' '}
            <select value={form.status} onChange={change('status')}>
              {STATUSES.map((status) => (
                <option key={status}>{status}</option>
              ))}
            </select>
          </label>
        </p>
        {error && <p role="alert">{error}</p>}
        <button type="submit">Save</button>{' '}
        {editingId && (
          <button type="button" onClick={reset}>
            Cancel
          </button>
        )}
      </form>

      {tasks.length === 0 ? (
        <p>No tasks yet.</p>
      ) : (
        <table>
          <thead>
            <tr>
              <th>Title</th>
              <th>Due date</th>
              <th>Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            {tasks.map((task) => (
              <tr key={task.id}>
                <td>{task.title}</td>
                <td>{task.due_date || '-'}</td>
                <td>{task.status}</td>
                <td>
                  <button onClick={() => edit(task)}>Edit</button>{' '}
                  <button onClick={() => remove(task)}>Delete</button>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      )}
    </main>
  );
}
```

**File: `frontend/src/App.jsx`**

```jsx
import { useState } from 'react';
import LoginPage from './LoginPage.jsx';
import TaskPage from './TaskPage.jsx';

export default function App() {
  const [token, setToken] = useState(() => localStorage.getItem('token'));

  function handleLogin(newToken) {
    localStorage.setItem('token', newToken);
    setToken(newToken);
  }

  function handleLogout() {
    localStorage.removeItem('token');
    setToken(null);
  }

  if (!token) {
    return <LoginPage onLogin={handleLogin} />;
  }

  return <TaskPage token={token} onLogout={handleLogout} />;
}
```

**File: `frontend/test/tasks.test.jsx`**

```jsx
// @vitest-environment jsdom
import { afterEach, beforeEach, describe, expect, test, vi } from 'vitest';
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import TaskPage from '../src/TaskPage.jsx';

// A pretend tasks API kept in memory.
let tasks;
let fetchMock;

const answer = (status, body) => ({ status, ok: status < 300, json: async () => body });

beforeEach(() => {
  tasks = [{ id: 1, title: 'Buy milk', description: null, due_date: null, status: 'To Do' }];
  fetchMock = vi.fn(async (url, { method, body }) => {
    const id = Number(url.split('/')[3]);
    if (method === 'POST') tasks = [...tasks, { id: 2, ...JSON.parse(body) }];
    if (method === 'PUT') tasks = tasks.map((t) => (t.id === id ? { id, ...JSON.parse(body) } : t));
    if (method === 'DELETE') tasks = tasks.filter((t) => t.id !== id);
    if (method === 'DELETE') return answer(204);
    return answer(200, method === 'GET' ? tasks : {});
  });
  vi.stubGlobal('fetch', fetchMock);
});

afterEach(() => {
  cleanup();
  vi.unstubAllGlobals();
});

const type = (label, value) =>
  fireEvent.change(screen.getByLabelText(label), { target: { value } });
const click = (name) => fireEvent.click(screen.getByRole('button', { name }));
const open = async () => {
  render(<TaskPage token="abc" onLogout={() => {}} />);
  await screen.findByText('Buy milk');
};

describe('task page', () => {
  test('shows my tasks and sends the token', async () => {
    await open();

    expect(fetchMock.mock.calls[0][1].headers.Authorization).toBe('Bearer abc');
  });

  test('an empty title shows a message and saves nothing', async () => {
    await open();

    click('Save');

    expect(screen.getByText('Title is required')).toBeTruthy();
    expect(fetchMock).toHaveBeenCalledTimes(1);
  });

  test('a new task appears with status To Do', async () => {
    await open();

    type('Title', 'Buy bread');
    click('Save');

    expect(await screen.findByText('Buy bread')).toBeTruthy();
    expect(tasks[1].status).toBe('To Do');
  });

  test('Edit fills the form and Save changes the task', async () => {
    await open();

    click('Edit');
    type('Title', 'Buy eggs');
    click('Save');

    expect(await screen.findByText('Buy eggs')).toBeTruthy();
    expect(screen.queryByText('Buy milk')).toBeNull();
  });

  test('Delete asks first, and No keeps the task', async () => {
    vi.stubGlobal('confirm', vi.fn().mockReturnValue(false));
    await open();

    click('Delete');

    expect(window.confirm).toHaveBeenCalled();
    expect(screen.getByText('Buy milk')).toBeTruthy();
    expect(fetchMock).toHaveBeenCalledTimes(1);
  });

  test('Delete removes the task after Yes', async () => {
    vi.stubGlobal('confirm', vi.fn().mockReturnValue(true));
    await open();

    click('Delete');

    expect(await screen.findByText('No tasks yet.')).toBeTruthy();
  });

  test('an old token goes back to Login', async () => {
    fetchMock.mockResolvedValue(answer(401, {}));
    const onLogout = vi.fn();
    render(<TaskPage token="old" onLogout={onLogout} />);

    await vi.waitFor(() => expect(onLogout).toHaveBeenCalled());
  });
});
```

**File: `frontend/test/login.test.jsx`**

```jsx
// @vitest-environment jsdom
import { afterEach, describe, expect, test, vi } from 'vitest';
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import App from '../src/App.jsx';

afterEach(() => {
  cleanup();
  localStorage.clear();
  vi.unstubAllGlobals();
});

function fillAndSubmit() {
  fireEvent.change(screen.getByLabelText('Email'), { target: { value: 'test@example.com' } });
  fireEvent.change(screen.getByLabelText('Password'), { target: { value: 'made-up-value' } });
  fireEvent.click(screen.getByRole('button', { name: 'Login' }));
}

describe('login page', () => {
  test('empty fields show required messages and send nothing', () => {
    const fetchMock = vi.fn();
    vi.stubGlobal('fetch', fetchMock);
    render(<App />);

    fireEvent.click(screen.getByRole('button', { name: 'Login' }));

    expect(screen.getByText('Email is required')).toBeTruthy();
    expect(screen.getByText('Password is required')).toBeTruthy();
    expect(fetchMock).not.toHaveBeenCalled();
  });

  test('401 shows an error and stays on the login page', async () => {
    vi.stubGlobal('fetch', vi.fn().mockResolvedValue({ status: 401, ok: false }));
    render(<App />);

    fillAndSubmit();

    expect(await screen.findByText('Invalid email or password')).toBeTruthy();
    expect(screen.getByRole('heading', { name: 'Login' })).toBeTruthy();
  });

  test('success keeps the token and shows the task list, and Logout clears it', async () => {
    // Login gives a token; the task list that opens next is empty.
    const ok = (body) => ({ status: 200, ok: true, json: async () => body });
    vi.stubGlobal(
      'fetch',
      vi.fn(async (url) => ok(url === '/api/auth/login' ? { token: 'abc' } : [])),
    );
    render(<App />);

    fillAndSubmit();

    expect(await screen.findByRole('heading', { name: 'My tasks' })).toBeTruthy();
    expect(localStorage.getItem('token')).toBe('abc');

    fireEvent.click(screen.getByRole('button', { name: 'Logout' }));

    expect(localStorage.getItem('token')).toBeNull();
    expect(screen.getByRole('heading', { name: 'Login' })).toBeTruthy();
  });
});
```

2. Test, build, commit and push:

```powershell
Set-Location frontend
```

```powershell
npm test
```

```powershell
npm run build
```

```powershell
Set-Location ..
```

```powershell
git add frontend/src frontend/test
```

```powershell
git commit -m "Add task list and task form #26"
```

```powershell
git push
```

**Our values**

| Item | Value |
|---|---|
| Tests | 10 passed (3 login + 7 tasks) |

**Check**

- [ ] Tests and build pass, and Task 26 shows the commit. The page has **not** been used with the real API yet.

---

## Part K: Prove the Task Page in a Real Browser

**What:** a robot drives Chrome through the real page, API and database.

**Steps**

Work on branch `feature/26-task-page`.

1. Create this file.

**File: `frontend/e2e/tasks.e2e.mjs`**

```js
// End-to-end test: a real browser adds, changes and deletes a task,
// through the real API and the real database.
import { chromium } from 'playwright-core';

const url = 'http://localhost:5173';
// Made-up test values from database/seed.sql.
const email = 'test@example.com';
const password = 'made-up-test-password';

const browser = await chromium.launch({ channel: 'chrome' });
try {
  const page = await browser.newPage();
  page.setDefaultTimeout(15000);
  await page.goto(url);
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Login' }).click();
  await page.getByText('No tasks yet.').waitFor();

  const button = (name) => page.getByRole('button', { name });
  // A table row that holds all of these words.
  const row = (...words) =>
    words.reduce((found, word) => found.filter({ hasText: word }), page.getByRole('row'));

  await button('Save').click();
  await page.getByText('Title is required').waitFor();
  console.log('PASS 1: an empty title shows "Title is required"');

  await page.getByLabel('Title').fill('Buy milk');
  await button('Save').click();
  await row('Buy milk', 'To Do').waitFor();
  console.log('PASS 2: a new task appears as To Do');

  await button('Edit').click();
  await page.getByLabel('Title').fill('Buy bread');
  await page.getByLabel('Due date').fill('2026-12-31');
  await page.getByLabel('Status').selectOption('Done');
  await button('Save').click();
  await row('Buy bread', '2026-12-31', 'Done').waitFor();
  await page.reload();
  await row('Buy bread', '2026-12-31', 'Done').waitFor();
  console.log('PASS 3: the change is still there after a refresh');

  page.once('dialog', (dialog) => dialog.dismiss());
  await button('Delete').click();
  await page.reload();
  await row('Buy bread').waitFor();
  console.log('PASS 4: answering No keeps the task');

  page.once('dialog', (dialog) => dialog.accept());
  await button('Delete').click();
  await page.getByText('No tasks yet.').waitFor();
  console.log('PASS 5: answering Yes deletes the task');
} finally {
  await browser.close();
}
```

2. In `azure-pipelines.yml`, in the step "Log in through the page in a real browser", add this line **after** `node e2e/login.e2e.mjs` (same indent):

```yaml
    node e2e/tasks.e2e.mjs
```

3. Commit with `#26`, push, open a pull request into `main` linked to 26.
4. Read the log of that step. Scroll to the bottom.

**Our values**

| Item | Value |
|---|---|
| Pull request | 13 |
| Run | 20261223.15, login 4 `PASS` + tasks 5 `PASS` |

**Check**

- [ ] All `PASS` lines are there, from empty title to delete.

---

## Part L: Merge and Close Task 26

**What:** the same finish as Part H.

**Steps**

1. **Approve** → **Complete** (untick *Complete associated work items*, keep *Delete source branch* ticked).
2. Task 26: set **Completed** hours, write the proof, **State: Closed**, `Ctrl+S`.
3. **Pipelines**: the run on `main` must be green.
4. On your PC: `git switch main`, `git pull`, `git fetch --prune`, `git branch -d feature/26-task-page`.

**Our values**

| Item | Value |
|---|---|
| Run on `main` | 20261223.16, passed |
| Task 26 | **Closed**, Completed 8 hours |

**Check**

- [ ] Task 26 is **Closed**. Story 23 stays **Active**: Task 27 is open.

---

## Part M: Start Task 27

**What:** the start of the testing task, the same way as Part I.

**Steps**

1. Open Task 27, read the description, set **State: Active**, `Ctrl+S`.
2. In **Development**, **create a branch** named `feature/27-task-tests`, based on `main`.
3. On your PC:

```powershell
git fetch
```

```powershell
git switch feature/27-task-tests
```

**Our values**

| Item | Value |
|---|---|
| Task | 27, 5 hours |
| Branch | `feature/27-task-tests` |

**Check**

- [ ] Task 27 is **Active**, shows the branch, and `git status` names it.

---

## Part N: A Red Pipeline and How to Read It

**What:** break one message on purpose, to learn what a failed check looks like.

**Steps**

Work on branch `feature/27-task-tests`.

1. In `backend/src/tasks.js`, change `'Title is required'` to `'Title required'`.
2. Commit and push:

```powershell
git add backend\src\tasks.js
```

```powershell
git commit -m "Practice: break the title message on purpose #27"
```

```powershell
git push
```

   Then open a pull request into `main`, linked to 27.
3. The pull request shows **1 of 3 required checks failed**, so it cannot be completed.
4. Open the failed step (red ✗). Read from the first `FAIL` line.

| In the log | It tells you |
|---|---|
| `FAIL test/tasks.test.js` | Which file failed |
| `an empty title is refused...` | Which test |
| `Expected` / `Received` | What should happen / what happened |
| `tasks.test.js:69` | The exact line |

Steps after the failed one are **skipped**.

**Our values**

| Item | Value |
|---|---|
| Pull request | 14 |
| Run | 20261223.17, failed: 1 failed, 17 passed |

**Check**

- [ ] You can name the file, the test and the wrong message from the log.

---

## Part O: Fix It With `git revert`

**What:** undo the broken commit with a new commit. History keeps both, so everyone can see what happened.

**Steps**

Work on branch `feature/27-task-tests`.

1. Find the bad commit:

```powershell
git log --oneline -3
```

2. Undo it (use your commit number; ours was `3dfa82c`):

```powershell
git revert --no-edit 3dfa82c
```

3. Test and push:

```powershell
Set-Location backend
```

```powershell
npm test
```

```powershell
Set-Location ..
```

```powershell
git push
```

4. The same pull request runs the pipeline again by itself.

**Our values**

| Item | Value |
|---|---|
| Run | 20261223.18, passed |

**Check**

- [ ] The pull request shows **All required checks succeeded**.

---

## Part P: Merge and Close Task 27

**What:** the same finish as Part L.

**Steps**

1. **Approve** → **Complete** (untick *Complete associated work items*, keep *Delete source branch* ticked).
2. Task 27: set **Completed** hours, write the proof, **State: Closed**, `Ctrl+S`.
3. **Pipelines**: the run on `main` must be green.
4. On your PC: `git switch main`, `git pull`, `git fetch --prune`, `git branch -d feature/27-task-tests`.

**Our values**

| Item | Value |
|---|---|
| Run on `main` | 20261223.19, passed |
| Task 27 | **Closed**, Completed 5 hours |

**Check**

- [ ] Tasks 24 to 27 are all **Closed**. Next is closing Story 23.

---

## Part Q: Close the Stories

**What:** a story closes when its **acceptance criteria** are met, not just when its tasks are closed.

**Steps**

1. Open the story and read **Acceptance Criteria**.
2. For each rule, find the proof (a test or a pipeline log).
3. Write the proof in **Discussion**, set **State: Closed**, `Ctrl+S`.

**Our values**

| Item | Value |
|---|---|
| Story 22 (Log in, 5 points) | **Closed** |
| Story 23 (Task CRUD, 8 points) | **Closed** |
| Proof | Run 20261223.19 on `main` |

**Check**

- [ ] Both stories show **Closed** (green).

---

## Part R: Close Features and Tag a Version

**What:** close a parent only when **everything it promises** is done, then name this version.

**Steps**

1. Open each Feature and read its **Description**. Check every promise, not only the child states.
2. Feature done: write the proof, **State: Closed**, `Ctrl+S`.
3. Tag `main`:

```powershell
git switch main
```

```powershell
git pull
```

```powershell
git tag -a v0.1 -m "Version 0.1: login and task CRUD"
```

```powershell
git push origin v0.1
```

4. **Repos → Tags** shows it.

**Our values**

| Item | State | Why |
|---|---|---|
| Feature 21 (Task CRUD) | **Closed** | Everything delivered |
| Feature 20 (User Login) | Open | Its description also says **register**, which is not built |
| Epic 19 | Open | Feature 20 is open; Test Plans and Artifacts not done |
| Tag `v0.1` | On `main` | |

**Check**

- [ ] `v0.1` is in **Repos → Tags**.

---

## Part S: Add a Missing Story to the Backlog

**What:** when a feature promises something that is not built, record it as a story so it is not forgotten.

**Steps**

1. Open Feature 20 → **Related Work → Add link → New item**.
2. Link type **Child**, type **User Story**, give the title, **Add link**.
3. Fill every field below, then **Save and Close**.

**Our values**

| Field | Value |
|---|---|
| Title | As a new user, I want to register an account with my email and password |
| Description | Today users are added with database scripts. New users need a way to create their own account: a registration page (React) and API (Node.js + Express) that stores the password hashed in PostgreSQL. |
| Story Points | 5 |
| Priority / Risk | 2 / 2 - Medium |
| Value area | Business |
| Tags | mvp, security |
| Iteration | TaskManagementApp (no sprint yet = **backlog**) |

**Acceptance Criteria**

1. Given a new email and a password, when I click Register, then my account is created and I can log in.
2. Given an email that is already used, then I see 'Email already registered'.
3. Given an empty email or password, then I see a 'required' message.
4. The password must be at least 8 characters.
5. Passwords are stored hashed (bcrypt), never in plain text.

**Check**

- [ ] Story **33** shows under Feature 20 as **New**. Feature 20 and Epic 19 stay open.

---

## Task CRUD Summary

```text
database → test → API → test → page → test → merge → close story → tag
```

## Check Yourself

1. What is a migration script?
2. Why test with a pretend database and then a real one?
3. What does `git revert` do?
4. When can a story be closed?

**Answers**

1. A SQL file that changes the database. Its number gives the order.
2. Pretend is fast and checks the rules. Real proves the queries work.
3. It makes a new commit that undoes an old one. History keeps both.
4. When every acceptance criterion has proof.

---

# Step 9: Pipeline Variables and Secrets

## Before You Start: Understand Variables and Secrets

**What:** move a setting into a **variable**, and hide a value as a **secret**.

**Everyday example:** a shop writes today's price on one board and every worker reads it. That is a variable. The safe's code is not written on the board. That is a secret.

| Word | Meaning | Example |
|---|---|---|
| Variable | A named value, written once and used many times | Node.js version `22.x` |
| Secret | A hidden value. Not written in the code; the log shows `***` | A password |

**The parts of Step 9**

| Part | You practise |
|---|---|
| A | Board items and branch |
| B | Move the Node.js version into a variable |
| C | Add a made-up secret |
| D | Pull request, merge, close |

## Part A: Board Items and Branch

**What:** Plan the work on the board first, then make a branch from the Task.

**Steps**

1. Open Epic 19 → **Related Work** → **Add link** → **New item**. Link type **Child**, type **Feature**. Fill the fields and click **Save and Close**.
2. Open the new Feature and add a child **User Story** the same way.
3. Open the new Story and add a child **Task** the same way.
4. Open the Task, set **State** to **Active**, and press **Ctrl+S**. Set the Story to **Active** too.
5. On the Task, under **Development**, click **create a branch**. Base it on `main` and click **Create**.
6. On your PC, get the branch and switch to it:

```powershell
git fetch origin
```

```powershell
git switch feature/36-pipeline-variables
```

**Our values**

| Item | Values |
|---|---|
| Feature 34 | `CI/CD pipeline improvements`; Priority 2, Risk 2 - Medium, Effort 8, Business Value 50, Time Criticality 30, tag `devops` |
| Story 35 | `As a developer, I want pipeline settings and secrets kept outside the steps`; Story Points 3, Priority 2, Risk 3 - Low, Sprint 1, tag `devops` |
| Task 36 | `Use variables and a secret in the pipeline`; Activity Development, Original Estimate 3, Remaining 3, Sprint 1, tag `devops` |
| Branch | `feature/36-pipeline-variables` |

Story 35 acceptance criteria:

1. The Node.js version is set once, in a variable.
2. A secret is added on the pipeline screen, not in the YAML file.
3. The log shows `***` instead of the secret value.
4. All existing tests still pass.

Your item numbers may be different. Use your own Task number in the branch name.

**Check**

- [ ] Task 36 shows the branch under **Development**.
- [ ] Task 36 and Story 35 are **Active**.
- [ ] `git status` says you are on the new branch.

---

## Part B: Move the Node.js Version Into a Variable

**What:** Write the Node.js version once, at the top of the pipeline file, and let the step read it by name.

**Why:** To change the version later, you edit one clear line. You do not search inside the steps.

**Steps**

1. Open `azure-pipelines.yml`. Add this block under `pool`:

```yaml
# Settings used by the steps. Change a value here, not inside a step.
variables:
  nodeVersion: '22.x'
```

2. In the `UseNode@1` step, replace the number with the variable name:

```yaml
    version: $(nodeVersion)
```

`$(name)` means "put the value of this variable here".

3. Save, commit and push:

```powershell
git add azure-pipelines.yml
```

```powershell
git commit -m "Move the Node.js version into a pipeline variable #36"
```

```powershell
git push
```

4. A push to a feature branch does not start this pipeline. Start it by hand: **Pipelines** → **TaskManagementApp** → **Run pipeline** → choose branch `feature/36-pipeline-variables` → **Run**.
5. Open the run, then open the step **Install Node.js**.

**Our values**

| Item | Value |
|---|---|
| Variable | `nodeVersion` = `22.x` |
| Run | 20261223.20, passed |
| Line in the log | `Found tool in cache: node 22.24.0 x64` |

The log may also show `Selected Node version: Node24`. That is the Node.js that runs the Azure task itself, not the one your code uses.

**Check**

- [ ] `22.x` appears only once in the file, under `variables`.
- [ ] The run is green.
- [ ] The **Install Node.js** log shows a version that starts with `22`.

---

## Part C: Add a Secret

**What:** Save a hidden value on the pipeline screen and give it to one step.

**Why:** Everyone who can read the repo can read the YAML file, including its old versions. So a password must never be written there.

**Steps**

1. Add this step to `azure-pipelines.yml`, after **Install Node.js**:

```yaml
# Practice only. demoSecret holds a made-up word, saved on the pipeline screen.
# Never print a real secret. Azure hides it as ***, but do not rely on that.
- script: |
    case "$DEMO_SECRET" in
      ""|'$('*) echo "FAIL: the secret demoSecret is not set"; exit 1 ;;
    esac
    echo "The secret is: $DEMO_SECRET"
  env:
    DEMO_SECRET: $(demoSecret)
  displayName: Show that the secret stays hidden
```

A secret reaches a script only when you list it under `env`. The `case` lines stop the run with a clear message if the secret is missing.

2. Commit and push:

```powershell
git add azure-pipelines.yml
```

```powershell
git commit -m "Use a made-up secret in the pipeline #36"
```

```powershell
git push
```

3. Open **Pipelines** → **TaskManagementApp** → **Edit** → **Variables** → **New variable**.
4. Name `demoSecret`. Type a made-up word as the value. Tick **Keep this value secret**.
5. Click **OK**, then **Save**. Without **Save**, nothing is stored.
6. **Run pipeline** on your branch, then open the step **Show that the secret stays hidden**.

**Our values**

| Item | Value |
|---|---|
| Secret name | `demoSecret` (made-up value, not written anywhere) |
| Run | 20261223.21, passed |
| Line in the log | `The secret is: ***` |

**Variable or secret?**

| | Variable | Secret |
|---|---|---|
| Written | In the YAML file | On the pipeline screen |
| Who can read it | Anyone who reads the repo | Azure does not show it again |
| In the log | Shown | `***` |
| In a script | `$(name)` | Only through `env` |

**Check**

- [ ] The variables list shows `demoSecret` with a lock.
- [ ] The run is green.
- [ ] The log shows `***`, not your word.

---

## Part D: Pull Request, Merge and Close

**What:** Move the change into `main`, check it, then close the work on the board.

**Steps**

1. **Repos** → **Pull requests** → **New pull request**, from `feature/36-pipeline-variables` into `main`. Write a title and description, check that Task 36 is linked, and click **Create**.
2. Wait until the required checks pass. Click **Approve**.
3. Click **Complete**. Untick **Complete associated work items**, keep **Delete source branch** ticked, and click **Complete merge**.
4. Update your PC:

```powershell
git switch main
```

```powershell
git pull --prune
```

```powershell
git branch -d feature/36-pipeline-variables
```

5. **Pipelines**: wait until the new run on `main` is green.
6. Open the Task, set **Completed** to the hours you used, set **State** to **Closed**, and press **Ctrl+S**.
7. On the Story, write a comment with the proof, press **Ctrl+S**, then set it to **Closed**.
8. Set the Feature to **Active**, not Closed, because more work will come under it.

**Our values**

| Item | Value |
|---|---|
| Pull request | 15, `Use a variable and a secret in the pipeline #36` |
| Run on `main` | 20261223.23, passed |
| Task 36 | Completed 3, Closed |
| Story 35 | Comment with proof, Closed |
| Feature 34 | Active |

**Check**

- [ ] The pull request says **Completed**.
- [ ] `git log --oneline -1` shows the merge.
- [ ] The run on `main` is green.
- [ ] Task and Story are **Closed**.

---

## Variables and Secrets Summary

```text
variable → in the YAML file → $(name)
secret   → on the pipeline screen → env → *** in the log
```

## Check Yourself

1. What is the difference between a variable and a secret?
2. Why not write a password in the YAML file?
3. How does a script receive a secret?
4. Why did we start the run by hand on the branch?

**Answers**

1. A variable can be read by anyone who reads the repo. A secret is hidden.
2. Everyone with the repo can read it, including old versions.
3. You list it under `env`.
4. The `trigger` is only `main`.

---

# Step 10: Save the Build Output

## Before You Start: Understand Artifacts

**What:** the pipeline builds the page on a temporary machine, and that machine is deleted after the run. An **artifact** is a package kept with the run, so the built page is not lost.

**Everyday example:** you cook for later and put the food in a box in the fridge.

The **Artifacts** item in the left menu is different: it holds package feeds. A saved build output is found inside a pipeline run.

**The parts of Step 10**

| Part | You practise |
|---|---|
| A | Board items and branch |
| B | Add the publish step |
| C | Run it and open the saved files |
| D | Pull request, merge, close |

## Part A: Board Items and Branch

**What:** Plan the work under Feature 34, then make a branch from the Task.

**Steps**

Do the same as Step 9 Part A, starting from step 2 (the Feature already exists). Then get your branch:

```powershell
git fetch origin
```

```powershell
git switch feature/38-publish-page
```

**Our values**

| Item | Values |
|---|---|
| Story 37 | `As a developer, I want the built page saved by the pipeline`; Story Points 2, Priority 2, Risk 3 - Low, Sprint 1, tag `devops`, Active |
| Task 38 | `Publish the built page as a pipeline artifact`; Activity Development, Original Estimate 2, Remaining 2, Sprint 1, tag `devops`, Active |
| Branch | `feature/38-publish-page` |

Story 37 acceptance criteria:

1. A successful run saves the built page as an artifact named `page`.
2. The files can be seen in the run.
3. Nothing is saved if a test fails.
4. All existing tests still pass.

**Check**

- [ ] Task 38 shows the branch under **Development**.
- [ ] Story 37 and Task 38 are **Active**.
- [ ] `git status` says you are on the new branch.

---

## Part B: Add the Publish Step

**What:** Add one step at the end of the pipeline that saves the built page.

**Steps**

1. Open `azure-pipelines.yml` and add this at the very end:

```yaml
# Last step, so the page is saved only when every test has passed.
- publish: frontend/dist
  artifact: page
  displayName: Save the built page
```

| Line | Meaning |
|---|---|
| `publish: frontend/dist` | The folder to save. `npm run build` writes the page here |
| `artifact: page` | The name of the saved package |
| `displayName` | The step name you see in the run |

If a step fails, the pipeline stops, so the steps after it do not run. That is why this step is last.

2. Commit and push:

```powershell
git add azure-pipelines.yml
```

```powershell
git commit -m "Save the built page as a pipeline artifact #38"
```

```powershell
git push
```

**Our values**

| Item | Value |
|---|---|
| Folder saved | `frontend/dist` |
| Artifact name | `page` |
| Commit message | `Save the built page as a pipeline artifact #38` |

**Check**

- [ ] The new step is the last one in the file.
- [ ] `git status` shows nothing left to commit in the pipeline file.

---

## Part C: Run It and Open the Saved Files

**What:** Run the pipeline on your branch and look at what was saved.

**Steps**

1. **Pipelines** → **TaskManagementApp** → **Run pipeline** → choose `feature/38-publish-page` → **Run**.
2. Wait until the run is green.
3. On the run summary, next to **Related**, click **1 published**.
4. Click the arrow beside **page** to see the files.

To get a copy, use the **three dots** beside `page` → **Download artifacts**. You do not need this for the practice.

**Our values**

| Item | Value |
|---|---|
| Run | 20261223.24, passed |
| Artifact | `page`, 218 KB |
| Files | `index.html` and the `assets` folder |

**Check**

- [ ] The run says **1 published**.
- [ ] `page` contains `index.html` and `assets`.

---

## Part D: Pull Request, Merge and Close

**What:** Move the change into `main`, check it, then close the work.

**Steps**

Do the same as Step 9 Part D, with this branch and these items:

```powershell
git switch main
```

```powershell
git pull --prune
```

```powershell
git branch -d feature/38-publish-page
```

**Our values**

| Item | Value |
|---|---|
| Pull request | 16, `Save the built page as a pipeline artifact #38` |
| Run on `main` | 20261223.26, passed |
| Task 38 | Completed 2, Closed |
| Story 37 | Comment with proof, Closed |
| Feature 34 | Stays Active |

The comment on Story 37 says honestly that rule 3, "nothing is saved if a test fails", comes from the step order and was not tested with a failing run.

**Check**

- [ ] The pull request says **Completed**.
- [ ] The run on `main` is green.
- [ ] Task and Story are **Closed**.

---

## Build Output Summary

```text
build → publish (last step) → artifact "page" kept with the run
```

## Check Yourself

1. What is an artifact?
2. Why is the publish step last?
3. Is this the same as Azure Artifacts?

**Answers**

1. A package saved with a pipeline run.
2. If an earlier step fails, the page is not saved.
3. No. Azure Artifacts holds packages that many projects can reuse.

---

# Step 11: Stages – Test First, Then Deploy

## Before You Start: Understand Stages

**What:** a **stage** is a big section of the pipeline. We split it into two, so deploy runs only after the tests pass.

```text
Stage 1: Build and test   ── passes ──▶   Stage 2: Deploy (practice)
```

**Everyday example:** food is cooked and tasted first. Only then is it served.

| Word | Meaning |
|---|---|
| Stage | A big section, such as Build or Deploy |
| Job | Work that runs on one machine. A stage has one or more jobs |
| Step | One command or task inside a job |

**The parts of Step 11**

| Part | You practise |
|---|---|
| A | Board items and branch |
| B | Split the pipeline file into two stages |
| C | Run on the branch: Deploy is skipped |
| D | Merge and close: on `main` both stages run |

## Part A: Board Items and Branch

**What:** plan the work under Feature 34, then make a branch from the Task.

**Steps**

1. Open Feature 34 → **Related Work** → **Add link** → **New item** → **User Story**.
2. Fill the fields, **Save**, then set it **Active**.
3. Open the Story → **Add link** → **New item** → **Task**. Fill the fields and set it **Active**.
4. Open the Task → **Development** → **create a branch**, based on `main`.
5. On your PC:

```powershell
git fetch
```

```powershell
git switch feature/40-pipeline-stages
```

**Our values**

| Item | Value |
|---|---|
| Story 39 | `As a developer, I want deploy to run only after the tests pass`, 3 points, Priority 2, Risk Low, Sprint 1, tag `devops` |
| Acceptance criteria | 1. Two stages: Build and Deploy. 2. On a feature branch, Deploy is skipped. 3. On `main`, Deploy runs only after Build passes and lists the saved files. 4. All existing tests pass |
| Task 40 | `Split the pipeline into Build and Deploy stages`, Development, 2 hours, Sprint 1, tag `devops` |
| Branch | `feature/40-pipeline-stages` |

**Check**

- [ ] Story and Task are **Active**.
- [ ] Task 40 shows the branch under **Development**.

---

## Part B: Split the File into Two Stages

**What:** Put today's steps inside stage `Build`, and add a second stage `Deploy`.

**Steps**

1. In `azure-pipelines.yml`, replace the top-level `services:` and `steps:` with this shape. Put your old steps under `steps:`, moved to the right. The steps themselves do not change.

```yaml
stages:
- stage: Build
  displayName: Build and test
  jobs:
  - job: BuildAndTest
    services:
      postgres: postgres
    steps:
    # your old steps go here
```

2. Check the indent: spaces at the start of a line matter in YAML.
3. Add the `Deploy` stage at the end:

```yaml
- stage: Deploy
  displayName: Deploy (practice)
  dependsOn: Build
  # Run only when Build passed and the branch is main.
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  - job: PretendDeploy
    steps:
    - checkout: none
    - download: current
      artifact: page
      displayName: Download the saved page
    - script: ls -R "$(Pipeline.Workspace)/page"
      displayName: Pretend to deploy (list the files)
```

4. Commit and push:

```powershell
git add azure-pipelines.yml
```

```powershell
git commit -m "Split the pipeline into Build and Deploy stages #40"
```

```powershell
git push
```

5. Check the file: **Pipelines** → open the pipeline → **Edit** → choose the branch → **three dots** → **Validate**.

**Words**

| Word | Meaning |
|---|---|
| Stage | A big section, such as Build or Deploy |
| Job | Work that runs on one machine. A stage holds one or more jobs |
| Step | One command or task inside a job |
| `dependsOn` | Wait for that stage first |
| `condition` | Run only if this is true |
| `checkout: none` | Do not download the code |
| `download` | Fetch the saved page |

**Our values**

| Item | Value |
|---|---|
| Validate | Pipeline is valid |

**Check**

- [ ] Validate says **Pipeline is valid**.
- [ ] The branch is pushed. Nothing has run yet.

---

## Part C: Run on the Branch

**What:** Run the pipeline on your branch and see that deploy does not run.

**Steps**

1. **Pipelines** → **TaskManagementApp** → **Run pipeline** → choose `feature/40-pipeline-stages` → **Run**.
2. On the run summary, look at the two boxes under **Stages**.

**Our values**

| Item | Value |
|---|---|
| Run | 20261223.27, passed |
| Build and test | Green, 1 job, `page` published |
| Deploy (practice) | **Skipped due to conditions** |

**Why skipped:** the condition says the branch must be `main`. Skipped is not a failure.

**Check**

- [ ] `Build and test` is green.
- [ ] `Deploy` says **Skipped due to conditions**.

---

## Part D: Pull Request, Merge and Close

**What:** Move the change into `main`, prove both stages run there, then close the work.

**Steps**

Do the same as Step 9 Part D, with this branch and these items:

```powershell
git switch main
```

```powershell
git pull --prune
```

```powershell
git branch -d feature/40-pipeline-stages
```

To see that deploy got the files: open the run → **PretendDeploy** → **Pretend to deploy (list the files)**.

**Our values**

| Item | Value |
|---|---|
| Pull request | 17, `Split the pipeline into Build and Deploy stages #40` |
| Run on `main` | 20261223.29, both stages green |
| Deploy log | `index.html` and `assets/index-GAXR39hR.js` |
| Task 40 | Completed 2, Closed |
| Story 39 | Comment with proof, Closed |
| Feature 34 | Stays Active |

Not tested: a failing run on `main`. Deploy is blocked then by `succeeded()` in its condition.

**Check**

- [ ] The pull request says **Completed**.
- [ ] On `main`, both stages are green.
- [ ] Task and Story are **Closed**.

---

## Stages Summary

```text
Build and test → (passes and branch is main) → Deploy
```

## Check Yourself

1. What is the order: stage, job, step?
2. Why was Deploy skipped on the branch?
3. Why does Deploy download the page?

**Answers**

1. A stage holds jobs; a job holds steps.
2. Its condition allows only `main`.
3. Each job gets a new, empty machine.

---

# Step 12: Close a Sprint and Start the Next

## Before You Start: Understand the Sprint End

**What:** Azure has no "Close sprint" button. The team checks the sprint, learns from it and plans the next one.

**Everyday example:** at the end of a weekly to-do list, you tick what is done and carry the rest to next week.

**The parts of Step 12**

| Part | You practise |
|---|---|
| A | Check the old sprint |
| B | Review and retro |
| C | Check or create the next sprint |
| D | Move unfinished work and set capacity |

## Part A: Check Sprint 1

**What:** see what was finished and what was left.

**Steps**

1. **Boards** → **Sprints** → choose **Sprint 1**.
2. **Backlog** tab → click **+** (Expand one level) to see the tasks and their states.
3. **Analytics** tab → look at the **Burndown**.

**How to read the Burndown**

| Line | Meaning |
|---|---|
| Blue area | Hours of work left |
| Grey line | The ideal: hours going down evenly |
| Green dashed line | Hours the team had available |

Blue above grey means behind plan. Blue below grey means ahead.

**Our values**

| Item | Value |
|---|---|
| Sprint 1 | 14 Dec to 25 Dec 2026 |
| Stories | 4, all Closed |
| Tasks | 8, all Closed |
| To move to Sprint 2 | Nothing |
| Burndown | Flat until 21 Dec, 0 on 23 Dec |

**Check**

- [ ] You know how many items are done and how many are left.
- [ ] You can say what the blue area shows.

---

## Part B: Sprint Review and Retro

**What:** Two short meetings at the end of a sprint.

| Meeting | Question | About |
|---|---|---|
| Review | What did we build? Show it | The product |
| Retrospective (retro) | How did we work, and what will we change? | The team |

**Steps**

1. **Review:** list the finished stories and show them working.
2. **Retro:** write what went well, what went badly, and what you will improve.
3. Keep the improvements small, and try them in the next sprint.

**Our values**

**Our review (Sprint 1)**

| Finished story | What you can show |
|---|---|
| Log in with email and password | The login page and its tests |
| Pipeline settings and secrets | The variable, and `***` in the log |
| Built page saved | The `page` artifact in a run |
| Deploy only after tests | The two stages in a run |

**Our retro (Sprint 1)**

| | Note |
|---|---|
| Went well | All 4 stories and 8 tasks were finished |
| Went badly | Tasks did not close day by day: the Burndown was flat, then dropped |
| Went badly | The Step 8 task-list work was not in the sprint |
| Improve | Close each task the day it is finished |
| Improve | Give every story a sprint before starting it |

**Check**

- [ ] You can say the difference between review and retro.
- [ ] Each "went badly" line has an "improve" line.

---

## Part C: Create the Next Sprint

**What:** Add the next two weeks to the project, then give them to your team.

**Steps**

1. **Project settings** → **Boards** → **Project configuration** → **Iterations**. Check if the sprint is already there.
2. If not: select the project name → **New child** → name `Sprint 2`, start and end dates → **Save and close**.
3. **Project settings** → **Boards** → **Team configuration** → **Iterations**. Check if the team has it.
4. If not: **Select iteration(s)** → choose `Sprint 2` → **Save and close**.

**Two different places**

| Place | Meaning |
|---|---|
| Project configuration | The calendar for the whole project |
| Team configuration | The sprints this team works in |

**Our values**

| Item | Value |
|---|---|
| Sprint 2 | 28 Dec 2026 to 8 Jan 2027 |
| Project and team | Both already had it, so nothing was added |
| Default iteration | `@CurrentIteration` (new items go to the running sprint) |

**Check**

- [ ] Sprint 2 shows in **Boards** → **Sprints**.

---

## Part D: Move Unfinished Work and Set Capacity

**What:** Carry over what is not finished, then say how many hours you have.

**Steps**

1. **Boards** → **Sprints** → old sprint. For each unfinished item, change **Iteration** to the new sprint.
2. Open the new sprint → **Capacity** tab.
3. Set **Activity** and **Capacity per day** for each person.
4. Add personal **Days off**, and **Team days off** for holidays → **Save**.

**How capacity is counted**

```
9 work days x 6 hours a day = 54 hours
```

Do not plan more task hours than this.

**Our values**

| Item | Value |
|---|---|
| Moved from Sprint 1 | Nothing, all was Closed |
| Activity | Development |
| Capacity per day | 6 hours |
| Team day off | 1 Jan 2027 |
| Work days | 9 |

**Check**

- [ ] The Capacity tab shows your hours and the holiday.

---

## Sprint End Summary

```text
check sprint → review → retro → next sprint → move unfinished work → capacity
```

## Check Yourself

1. What is the difference between review and retro?
2. What does the blue area in the burndown show?
3. 9 work days at 6 hours a day is how many hours?

**Answers**

1. Review is about the product. Retro is about how the team works.
2. Hours of work left.
3. 54 hours.

---

# Step 13: Environments and Approvals

## Before You Start: Understand Approvals

**What:** the pipeline stops before deploy and waits until a person says yes.

```text
Build and test ── passes ──▶ Waiting ── Approve ──▶ Deploy (practice)
                                     └─ Reject  ──▶ stops
```

**Everyday example:** a bank transfer is ready, but it goes only after you confirm it.

| Word | Meaning |
|---|---|
| Environment | A named place you deploy to |
| Approval | A check that waits for a person |

**The parts of Step 13**

| Part | You practise |
|---|---|
| A | Board items and branch |
| B | Create the environment and the approval |
| C | Change the pipeline file |
| D | Merge, permit, approve and close |

## Part A: Board Items and Branch

**What:** plan the work under Feature 34, this time in Sprint 2.

**Steps**

Do the same as Step 11 Part A, but choose **Sprint 2**. If Sprint 2 is not in the Iteration list, click the arrow beside the project name. Then get your branch:

```powershell
git fetch
```

```powershell
git switch feature/42-approvals
```

**Our values**

| Item | Value |
|---|---|
| Story 41 | `As a team lead, I want to approve before deploy runs`, 3 points, Priority 2, Risk Low, Sprint 2, tag `devops` |
| Acceptance criteria | 1. A practice environment exists with an approval. 2. On `main`, Deploy waits until a person approves. 3. After approval, Deploy runs and lists the saved files. 4. All existing tests pass |
| Task 42 | `Add a practice environment with approval to the pipeline`, Development, 2 hours, Sprint 2, tag `devops` |
| Branch | `feature/42-approvals` |

**Check**

- [ ] Story and Task are **Active** and in **Sprint 2**.
- [ ] Task 42 shows the branch under **Development**.

---

## Part B: Create the Environment and the Approval

**What:** An environment is a named place you deploy to. The approval rule is set on it, not in the pipeline file.

**Steps**

1. **Pipelines** → **Environments** → **Create environment**.
2. Name `practice`, add a description, **Resource: None** → **Create**.
3. Open **Approvals and checks** → **+** → **Approvals** → **Next**.
4. **Approvers:** choose yourself. Add short instructions → **Create**.

**Our values**

| Item | Value |
|---|---|
| Environment | `practice`, `Practice deploy only. Nothing goes to a real server.` |
| Approver | Yourself |
| Instructions | `Check that the Build stage is green, then approve.` |
| Own runs | Allowed (under **Advanced**) |
| Timeout | 30 days |

In a real team, turn off "own runs" so that another person must approve.

**Check**

- [ ] **Approvals and checks** shows **All approvers must approve**.

---

## Part C: Use the Environment in the Pipeline

**What:** Change the Deploy job so it deploys to `practice`.

**Steps**

1. In `azure-pipelines.yml`, replace the Deploy job (`- job:`) with a deployment job:

```yaml
  jobs:
  - deployment: PretendDeploy
    environment: practice
    strategy:
      runOnce:
        deploy:
          steps:
          - download: current
            artifact: page
            displayName: Download the saved page
          - script: ls -R "$(Pipeline.Workspace)/page"
            displayName: Pretend to deploy (list the files)
```

2. Commit and push:

```powershell
git add azure-pipelines.yml
```

```powershell
git commit -m "Deploy to the practice environment with approval #42"
```

```powershell
git push
```

3. **Validate** the branch, as in Step 11 Part B.

**Words**

| Word | Meaning |
|---|---|
| `deployment` | A job that deploys. Azure records its history on the environment |
| `environment` | Where it deploys. Its checks, such as approval, apply |
| `runOnce` | Run the deploy steps one time |

`checkout: none` is gone, because a deployment job does not download the code by itself.

**Our values**

| Item | Value |
|---|---|
| Validate | Pipeline is valid |

**Check**

- [ ] Validate says **Pipeline is valid**.
- [ ] Nothing has run yet.

---

## Part D: Merge, Permit and Approve

**What:** Merge to `main`, then watch the run stop and wait for you.

**Steps**

1. Create the pull request, **Approve** it and **Complete** it, as in Step 9 Part D.
2. Update your PC:

```powershell
git switch main
```

```powershell
git pull --prune
```

```powershell
git branch -d feature/42-approvals
```

3. **Pipelines** → open the new run on `main`. **Deploy** shows **Waiting**.
4. The first time only: **View** → **Permit** → **Permit**.
5. **Review** → **Approve**.
6. Open **Deploy** → **Pretend to deploy (list the files)**.
7. Close the Task (**Completed** 2), add a proof comment on the Story and close it.

**Two gates**

| Gate | Question | How often |
|---|---|---|
| **Permit** | May this pipeline use `practice`? | Once |
| **Approve** | May this run deploy now? | Every run |

**Our values**

| Item | Value |
|---|---|
| Pull request | 18 |
| Run on `main` | `20261226.2` |
| Deploy log | `index.html` and `assets/index-GAXR39hR.js` |
| Proof comment | `Proof: run 20261226.2 on main. Build and test passed. Deploy waited until it was approved, then listed index.html and assets/index-GAXR39hR.js. All 4 acceptance criteria met.` |

**Check**

- [ ] **Build and test** and **Deploy** are green, with **1 checks passed**.
- [ ] Task and Story are **Closed**.

**Note:** We did not try **Reject**. A rejected run does not deploy.

---

## Approvals Summary

```text
merge → Build and test → Waiting → Permit (once) + Approve (each run) → Deploy
```

## Check Yourself

1. Where is the approval set?
2. What is the difference between Permit and Approve?
3. What happens if you reject?

**Answers**

1. On the environment in Azure DevOps, not in the YAML file.
2. Permit lets the pipeline use the environment, once. Approve lets one run deploy.
3. That run does not deploy.

---

# How Testing Works

**What:** a **test file** is code that checks your code. The **pipeline** runs all of them automatically.

```js
expect(response.body.error).toBe('Title is required');
```

This means "I expect this message". A different message makes the test **fail**.

## The Order of Checks

| Order | Check | Example | What is real |
|---|---|---|---|
| 1 | API tests (18) | Empty title → "Title is required" | API code; database is pretend |
| 2 | Database | Status `Finished` is refused | Database |
| 3 | Running API | Another user's task → 404 | API + database |
| 4 | Page tests (10) | Delete asks first | Page code; API is pretend |
| 5 | Build | `npm run build` makes the final page files | The backend has no build step |
| 6 | Browser tests (4 login + 5 tasks) | A robot logs in and adds a task | Page + API + database |

**When:** on every pull request (before merge) and again on `main` (after merge). If one step fails, the rest are skipped and the pull request cannot merge.

## The Test Files

| Code | Test file |
|---|---|
| `backend/src/app.js` (login) | `backend/test/login.test.js` |
| `backend/src/tasks.js` | `backend/test/tasks.test.js` |
| `frontend/src/LoginPage.jsx` | `frontend/test/login.test.jsx` |
| `frontend/src/TaskPage.jsx` | `frontend/test/tasks.test.jsx` |
| Running API + database | `backend/e2e/tasks.e2e.mjs` |
| Real browser | `frontend/e2e/login.e2e.mjs`, `frontend/e2e/tasks.e2e.mjs` |

`npm test` runs the `test` folders. The `e2e` files need the app running, so the pipeline runs them.

## The Final Pipeline File

**File: `azure-pipelines.yml`**

```yaml
# Stage Build tests and builds the app. Stage Deploy runs after it, only on main.
trigger:
- main

pool:
  vmImage: ubuntu-latest

# Settings used by the steps. Change a value here, not inside a step.
variables:
  nodeVersion: '22.x'

# A temporary PostgreSQL database. It is deleted when the run ends.
# No password: it holds only test data and lives only inside this run.
resources:
  containers:
  - container: postgres
    image: postgres:16
    ports:
    - 5432:5432
    env:
      POSTGRES_HOST_AUTH_METHOD: trust

stages:
- stage: Build
  displayName: Build and test
  jobs:
  - job: BuildAndTest
    services:
      postgres: postgres
    steps:
    - task: UseNode@1
      inputs:
        version: $(nodeVersion)
      displayName: Install Node.js

    # Practice only. demoSecret holds a made-up word, saved on the pipeline screen.
    # Never print a real secret. Azure hides it as ***, but do not rely on that.
    - script: |
        case "$DEMO_SECRET" in
          ""|'$('*) echo "FAIL: the secret demoSecret is not set"; exit 1 ;;
        esac
        echo "The secret is: $DEMO_SECRET"
      env:
        DEMO_SECRET: $(demoSecret)
      displayName: Show that the secret stays hidden

    - script: npm ci
      workingDirectory: backend
      displayName: Install API packages

    - script: npm test
      workingDirectory: backend
      displayName: Test the API

    - script: |
        set -e
        for i in $(seq 1 30); do
          pg_isready -h localhost -U postgres && break
          sleep 2
        done
        psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/001_create_users.sql
        psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/002_create_tasks.sql
        psql -h localhost -U postgres -v ON_ERROR_STOP=1 -f database/seed.sql
        psql -h localhost -U postgres -c "SELECT email, left(password_hash, 4) AS hash_starts_with FROM users;"
        # A wrong status must be refused by the table.
        if psql -h localhost -U postgres -c "INSERT INTO tasks (user_id, title, status) VALUES (1, 'Check', 'Finished');"; then
          echo "FAIL: the wrong status was saved"
          exit 1
        fi
        echo "PASS: the wrong status was refused"
      displayName: Run the SQL in a real database

    - script: |
        set -e
        export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
        export JWT_SECRET=$(openssl rand -hex 32)
        node src/server.js &
        API=$!
        trap 'kill $API' EXIT
        sleep 3
        # The password below is the made-up test value from database/seed.sql.
        check() {
          code=$(curl -s -o /dev/null -w '%{http_code}' -H 'Content-Type: application/json' \
            -d "{\"email\":\"test@example.com\",\"password\":\"$1\"}" http://localhost:3000/api/auth/login)
          echo "$2: got $code, expected $3"
          [ "$code" = "$3" ]
        }
        check made-up-test-password "Correct password" 200
        check wrong-value "Wrong password" 401
      workingDirectory: backend
      displayName: Log in against the real database

    - script: |
        set -e
        # A second made-up user, to prove that users cannot touch each other's tasks.
        psql -h localhost -U postgres -v ON_ERROR_STOP=1 -c "INSERT INTO users (email, password_hash) VALUES ('other@example.com', crypt('made-up-other-password', gen_salt('bf')));"
        export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
        export JWT_SECRET=$(openssl rand -hex 32)
        node src/server.js &
        API=$!
        trap 'kill $API' EXIT
        sleep 3
        node e2e/tasks.e2e.mjs
      workingDirectory: backend
      displayName: Use the tasks API with the real database

    - script: npm ci
      workingDirectory: frontend
      displayName: Install page packages

    - script: npm test
      workingDirectory: frontend
      displayName: Test the page

    - script: npm run build
      workingDirectory: frontend
      displayName: Build the page

    - script: |
        set -e
        export DATABASE_URL=postgresql://postgres@localhost:5432/postgres
        export JWT_SECRET=$(openssl rand -hex 32)
        node ../backend/src/server.js &
        API=$!
        # Start Vite with node, not npx, so that kill stops the server itself.
        node node_modules/vite/bin/vite.js --port 5173 --strictPort &
        PAGE=$!
        trap 'kill $API $PAGE' EXIT
        curl -s -o /dev/null --retry 30 --retry-delay 1 --retry-connrefused http://localhost:5173
        # Installed only for this run. It drives the Chrome already on the machine.
        npm install --no-save playwright-core@1
        node e2e/login.e2e.mjs
        node e2e/tasks.e2e.mjs
      workingDirectory: frontend
      displayName: Log in through the page in a real browser

    # Last step, so the page is saved only when every test has passed.
    - publish: frontend/dist
      artifact: page
      displayName: Save the built page

# Practice only: nothing is sent to a real server yet.
- stage: Deploy
  displayName: Deploy (practice)
  dependsOn: Build
  # Run only when Build passed and the branch is main.
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  jobs:
  # A deployment job deploys to an environment. The approval is set on
  # the environment "practice" in Azure DevOps, not in this file.
  - deployment: PretendDeploy
    environment: practice
    strategy:
      runOnce:
        deploy:
          steps:
          # Each job gets a new, empty machine, so fetch the page saved by Build.
          - download: current
            artifact: page
            displayName: Download the saved page

          - script: ls -R "$(Pipeline.Workspace)/page"
            displayName: Pretend to deploy (list the files)
```

**Check**

- [ ] Run `20261226.2` on `main` passed, after approval. The app is **not** on a real server yet.

---

# Progress

- [x] Steps 1–4: Account, subscription, organization, project
- [x] Step 5: Azure Boards
- [x] Step 6: Azure Repos
- [x] Step 7: Azure Pipelines
- [x] Step 8: Task CRUD (tag `v0.1`)
- [x] Step 9: Variables and secrets
- [x] Step 10: Saved build output
- [x] Step 11: Stages
- [x] Step 12: Close a sprint
- [x] Step 13: Approvals
- [ ] Next: Docker
- [ ] Later: Azure Artifacts, Test Plans, wiki and dashboards, users and permissions
- [ ] Later: Terraform and AWS (real deployment)
- [ ] Backlog: Story 33, register an account
