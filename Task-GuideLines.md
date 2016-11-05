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

1. Move task to corresponding place in the Projects tab

1. git checkout dev

1. git pull

1. git checkout name\_of\_task

4. git merge dev (joins changes of dev with name\_of\_task)

5. Solve conflicts using a mergetool or as you wish

6. git push origin name\_of\_task

6. [DESIGNERS] Open Unity to generate .meta files of your models. If the textures aren't assigned to material, go to the material that needs the texture and click the circle with the option "Albedo", then you can select the texture for that material. After that add all the generated .meta files with "git add .", commit everything and push it again to name\_of\_task 

6. Go to GitHub webpage, inside our repo click "Pull Requests"

7. Click "New Pull Request"

8. [IMPORTANT] **base : dev** ... compare : name\_of\_task

9. Click "Create pull request" (Write some comments to the pull request - see [Pull Request Guidelines](Pull-Request-GuideLines))

10. Go to "Files Changed" and there's a dropdown with the list of files. Did you change all these files? If not, check first if you're merging against dev or master (should be dev). 

11. [NOTE] If you're merging against dev and you see files that you didn't really change, don't worry. Grab terminal and type "git reset dev -- pathToFileThatShouldntBePushed". Do this for all the files you didn't think you changed (you can also reset _whole folders to shorten your work_ -- generally you'll just use "git reset dev -- \*.mat\*" from the root folder to uncheck .mat files and their metas). After the checkout, add-commit-push the changes and the PR should be updated.

10. Wait for someone to accept your pull request and fix everything that's commented on your code.

11. [IMPORTANT] After you have received an approval review, there'll be a button that says "Merge pull request", **click the arrow on its side** and select "Squash and Merge".

11. If someone has made changes since you created the pull request on dev branch, you might have to fix the conflicts before it lets you merge. If the conflicts can be fixed easily there'll be a button "Update Branch". Press it.

12. Click "Squash and Merge" + edit commit message + click "Confirm Squash and Merge"

13. Click "Delete Branch"

14. Move issue to done in Projects tab.

15. Close the issue.

16. You're done! Yay!