#Issues

1. Create an issue of the task (also add description)

2. Put the Label of your corresponding team

3. Put Milestone of the corresponding team

4. Put the issue in the Kanban of your team (Projects tab)

#Git

Each time you have to start a task do:

1. git checkout dev (changes to branch dev)

1. git pull (be up to date with dev)

2. git checkout -b name\_of\_task (creates new branch called name\_of\_task and changes to it)

3. Do task. All commits and push go on that branch (git push origin name\_of\_task)

***

After having finished your task:

1. Move task to corresponding place of Kanban in the Projects tab inside our project in the GitHub webpage

1. git checkout dev

1. git pull

1. git checkout name\_of\_task

4. git merge dev (joins changes of dev with name\_of\_task)

5. Solve conflicts using a mergetool or as you wish

6. Go to GitHub webpage, inside our repo click "Pull Requests"

7. Click "New Pull Request"

8. base : dev ... compare : name\_of\_task

9. Click "Create pull request" (Write some comments to the pull request - see [Pull Request Guidelines](Pull-Request-GuideLines))

10. [IMPORTANT] Wait for someone to accept your pull request and fix everything that's commented on your code.

11. [IMPORTANT] After Travis finished its checks, there'll be a button that says "Merge pull request", **click the arrow on its side** and select "Squash and Merge".

12. Click "Squash and Merge" + edit commit message + click "Confirm Squash and Merge"

13. Click "Delete Branch"

14. Move issue to done in the Kanban and close it.