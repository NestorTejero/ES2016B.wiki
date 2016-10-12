#Issues

1. Create an issue of the task (also add description)

2. Put the Label of your corresponding team

3. Put Milestone of the corresponding team

4. Put the issue in the Kanban of your team (Projects tab)

#Git

###For programmers:

Each time you have to start a task do:

1. git checkout dev\_programming (changes to branch dev\_programming)

2. git checkout -b name\_of\_task (creates new branch called name\_of\_task and changes to it)

3. Do task. All commits and push go on that branch

***

After having finished your task:

1. git checkout dev\_programming

1. git pull

1. git checkout name\_of\_task

4. git merge dev\_programming (joins changes of dev\_programming with name_\of\_task)

5. Solve conflicts using a mergetool or as you wish

6. Go to GitHub webpage, inside our project click "Pull Requests"

7. Click "New Pull Request"

8. base : dev\_programming ... compare : name\_of\_task

9. Click "Create pull request" (Write some comments if you want to)

10. [OPTIONAL] Wait for someone to accept your pull request (sharing guilt with the one who accepted 😸)

11. [IMPORTANT] After Travis finished its checks, there'll be a button that says "Merge pull request", **click the arrow on its side** and select "Squash and Merge".

12. Click "Squash and Merge" + edit commit message + click "Confirm Squash and Merge"

13. Click "Delete Branch"

###For design people:

Each time you have to start a task do:

1. git checkout dev\_teamA (if you're already there, not needed)

2. Do your stuff in Blender and place them in folder Models

3. Commit and Push as needed
