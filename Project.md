Project Title: “Linux User & File Access Management System”

🎯 Objective

Students will simulate a small company’s Linux environment by:

Creating users and groups

Assigning correct permissions

Organizing project files securely

Practicing command-line administration



---

🏗️ Scenario

You (the instructor) can say:

> “Imagine you’re the system admin of a small startup called TechNova. The company has two teams — devteam and analystteam. Each team should have its own workspace, private data, and shared folders with proper permissions. You need to set up this environment securely.”




---

🔧 Tasks Breakdown

Task 1: Setup Team Structure

1. Create two groups:

devteam

analystteam



2. Create 3 users for each group (e.g. dev1, dev2, dev3, analyst1, etc.)


3. Assign users to their respective groups.



Commands to practice:
groupadd, useradd, passwd, usermod, groups


---

Task 2: Create Workspace Folders

1. Create /company directory in /home


2. Inside /company, create:

/company/dev_projects

/company/analyst_reports

/company/shared_docs




Commands to practice:
mkdir, ls -l, tree


---

Task 3: Manage Permissions

1. Give full access of dev_projects to the devteam only.


2. Give full access of analyst_reports to the analystteam only.


3. Give read-only access of shared_docs to both groups.


4. Ensure no unauthorized user can modify others’ data.



Commands to practice:
chmod, chown, chgrp, numeric/symbolic permissions


---

Task 4: File Handling Practice

Inside each folder:

1. Create a few text files (project plans, notes, etc.)


2. Test copying, moving, and deleting files within and across folders.



Commands to practice:
touch, cat, cp, mv, rm, nano, vi


---

Task 5: Verification & Reporting

1. Use ls -lR /company to show permissions.


2. Try accessing folders as different users.


3. Write a short report file (report.txt) summarizing:

What users/groups were created

Folder structure

Permissions setup

Any challenges faced





---

🏁 Deliverables

Each student submits:

A screenshot or terminal recording of their setup

The report.txt summary

Optional: Script file (setup.sh) automating everything



---
