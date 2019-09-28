Since we have 6 people all coding on this project, it's important we are organized and consistent on our branching and merging techniques across the team to avoid confusion.  

When you start working on a feature, follow these steps:

1. Pull master
2. Create/Checkout a new branch called something like "feature/EPIC-2" or "feature/CHILD-5"
3. As you make commits to your branch, start your commits with the sprint item name.  For example:

![image](https://user-images.githubusercontent.com/7231732/65822859-b117ec80-e210-11e9-81e2-8bb3aea2aed4.png)

  The first line of a commit is the title of the commit, and the lines underneath are the description. Remember, these commit messages are going to be read by the whole team and can give us important insight into **why** you made the changes you made.

4. Once you are done with your changes, make sure everything is committed.  Pay extra attention to any files you added, as you will probably have to manually add them to being tracked by git.
5. Someone might have pushed to master in the time in between when you started this feature branch and now, so we'll need to get the latest from master and resolve any merge conflicts.  Start by checking out the master branch and pulling.
6. Now checkout the feature branch you were in and merge master->feature.  Remember, merging is always from whatever branch you specify into the currently checked out branch.
7. If there are any merge conflicts, you will need to resolve them.
8. Now that your code is up to date with master, you should push your branch to GitHub
9. On the github website, create a new pull request setting the compare branch to the branch you just pushed.  You should set Devin as the reviewer since he is the git master.  Once the PR is created, you might send him a pm with a link to the PR so that he knows to review and merge.
10. Once the branch has been merged to master, everyone should pull the latest into their master branch