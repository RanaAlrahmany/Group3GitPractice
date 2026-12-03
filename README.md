1. Project Overview
This project is a practical group exercise designed to learn and practice Git and GitHub version control workflows.
The project contains a simple HTML page where all team members add their names to a shared list while practicing collaborative development.
2. Technologies Used
•	HTML
•	Git
•	GitHub
•	Visual Studio Code (VS Code)
3. Team Members
1.	Rana Alrahmany
2.	Ola Hesham
3.	Radwa Adel
4.	Yasmin Ali
5.	Basma Ramadan
6.	Rana Saad Abdelgaliil Saad Alrahmany
4. Session 1: Basic Git & GitHub Workflow
Step 1: Clone the Repository
Download the remote repository to your local machine:
git clone https://github.com/RanaAlrahmany/Group3GitPractice.git
Navigate to the project directory:
cd Group3GitPractice
Open the project in VS Code:
code .
Step 2: Modify index.html
Each team member adds their name inside the <ul> element using an <li> tag.
Example:
<ul>
    <li>This is the team:</li>
    <li>Rana Alrahmany</li>
    <li>Ola Hesham</li>
    <li>radwa adel </li>
    <li>Yasmine Ali</li>
     <li>Basmala Ramadan</li>
    
</ul>
Step 3: Check Repository Status
git status
Displays modified files and the current state of the working directory.
Step 4: Stage Changes
git add index.html
Stages the modified file and prepares it for committing.
Step 5: Commit Changes
git commit -m "Add Ola Hesham to the list"
Saves a snapshot of the staged changes with a descriptive commit message.
Step 6: Push Changes
git push
Uploads local commits to the remote GitHub repository.
________________________________________
5. Session 2: Branching and Merging Workflow
In this session, we practice working with separate branches instead of making changes directly to the main branch.
Step 1: Update the Main Branch
git pull origin main
Fetches and integrates the latest changes from the remote main branch.
Step 2: Create a New Branch
git switch -c ola-branch
Creates a new branch named ola-branch and switches to it.
Step 3: List Available Branches
git branch
Displays all local branches. The asterisk (*) indicates the currently active branch.
Step 4: Modify index.html
Add your name inside the existing team list without deleting other members' names.
Step 5: Stage Changes
git add index.html
Prepares the modified file for committing.
Step 6: Commit Changes
git commit -m "Add Ola Hesham to the list"
Saves the changes in the local repository.
Step 7: Push the New Branch
git push -u origin ola-branch
Uploads the new branch to GitHub and sets its upstream tracking branch.
Step 8: Switch Back to Main
git switch main
Returns to the main branch.
Step 9: Update Main
git pull origin main
Gets the latest changes from the remote main branch.
Step 10: Merge Branches
git merge ola-branch
Integrates the changes from ola-branch into the main branch.
Step 11: Push the Updated Main Branch
git push origin main
Uploads the merged changes to the remote main branch on GitHub.
________________________________________
6. Git Commands Cheat Sheet
Command	Description
git clone	Downloads a remote repository
git status	Checks repository status
git add	Stages changes
git commit	Saves changes locally
git push	Uploads commits to GitHub
git pull	Fetches and integrates remote changes
git branch	Lists local branches
git switch	Switches between branches
git switch -c	Creates and switches to a new branch
git merge	Integrates one branch into another
7. Learning Outcomes
Through this project, we practice:
•	Understanding Git and GitHub fundamentals.
•	Cloning remote repositories.
•	Working with local and remote repositories.
•	Tracking and staging file modifications.
•	Creating meaningful commits.
•	Pushing changes to GitHub.
•	Creating and managing branches.
•	Switching between branches.
•	Merging branches into the main branch.
•	Collaborating with team members using version control.
________________________________________
8. Repository Information
Repository Name: Group3GitPractice
GitHub Repository: Group3GitPractice
Team: Group 3
Project Type: Git & GitHub Practical Training

