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

3. Do task. All commits and push go on that branch

***

After having finished your task:

1. git checkout dev

1. git pull

1. git checkout name\_of\_task

4. git merge dev (joins changes of dev with name_\of\_task)

5. Solve conflicts using a mergetool or as you wish

6. Go to GitHub webpage, inside our repo click "Pull Requests"

7. Click "New Pull Request"

8. base : dev ... compare : name\_of\_task

9. Click "Create pull request" (Write some comments to the pull request - see "About Pull Requests")

10. [IMPORTANT] Wait for someone to accept your pull request and fix everything that's commented on your code.

11. [IMPORTANT] After Travis finished its checks, there'll be a button that says "Merge pull request", **click the arrow on its side** and select "Squash and Merge".

12. Click "Squash and Merge" + edit commit message + click "Confirm Squash and Merge"

13. Click "Delete Branch"

14. You're done! Yay!

#About Pull Requests (PR)

* When a PR is created, **most members of the corresponding team** (let's say 2-3 people) SHOULD accept the code/design that is about to be merged. Review the code/design, don't just accept the PR blindly. Otherwise, if faulty code/design is pushed, the **accepter shares guilt with the coder/designer** of the feature. Keep that in mind.

* While there are open reviews, no one should accept the PR.

* When someone accepts the PR, the one who created it is reponsible for merging and closing the feature branch.

###Programmers PR

* When creating a PR make a link to the issue by typing #issue_number , so that everyone will know what the task was about before reviewing.

* To see changed files and comment on specific lines of code, go to PR, click "Files Changed". 
Here, you can click on the + button that appears when moving the mouse over a line of code to add your comments (and creating a review).

###Designers PR

* When creating a PR make a link to the issue by typing #issue_number , so that everyone will know what the task was about before reviewing.

* When creating the PR, designers **MUST include an image** of the model they are about the push.

* In your case, you can comment generally on the initial page of the pull request, since design files are all binary.