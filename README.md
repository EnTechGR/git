<<<<<<< HEAD
![Logo](github-mark-white.png)https://platform.zone01.gr/git/mkouvara/git

## Setting Up Git
- Install Git on your local machine by following the instructions for your operating system on the official Git website.
- Configure Git with your username and email address.
```
<git config --global user.email marinoskouvaras@gmail.com>
<git config --global user.name "mkouvara">
```

## Git commits to commit
- Within the *work* directory, establish a subdirectory named hello. Inside this directory, generate a file titled hello.sh and input the following content:
echo "Hello, World"
```
<mkdir work/hello>
<touch work/hello/hello.sh>
<echo "echo Hello, World" | cat > ./work/hello/hello.sh>
```
- Initialize the git repository in the hello directory.
```
<cd hello>
<git init>
```
- Check the status and act accordingly with the output of the executed command.
```
<git status>
<git add hello.sh>
```
- Change the hello.sh content to the following:
```
#!/bin/bash

echo "Hello, $1"
```
- Stage the changed file and commit the changes, the working tree should be clean
```
<git add hello.sh>
<git commit -m "starting">
<git status>
```
- Modify the hello.sh file to include comments and stage it.
- The first commit should be for the comment in line 3
```
#!/bin/bash

# Default is "World"
echo "Hello, $1"
```
```
<git add hello.sh>
<git commit -m "line3">
```
- The second commit should include changes made to lines 4 and 5.
```
#!/bin/bash

# Default is "World"
name=${1:-"World"}
echo "Hello, $name"
```
```
<git add hello.sh>
<git commit -m "line4,5">
```
## History
- Show the history of the working directory.
```
<git log>
```
- Show One-Line History for a condensed view showing only commit hashes and messages.
```
<git log --oneline>
```
### Controlled Entries
- You need to customize the log output by specifying the number of entries or a time range. Customize it to display the last 2 entries and to view the commits made within the last 5 minutes
```
<git log -n 2 --since="5 minute ago">
```
### Personalized Format
- Show logs in a personalized format, including the commit hash, date, message, branch information, and author name, resembling * e4e3645 2023-06-10 | Added a comment (HEAD -> main) [John Doe]
```
<git log --format="* %h %ad | %s (%d) [%an]" --date=short>
```

## Check it out
### Restore First Snapshot
- Revert the working tree to its initial state, as captured in the first snapshot, and then print the content of the hello.sh file.
```
<git log --oneline>
<git checkout a75dbca -- hello.sh>
<cat hello.sh>
```
### Restore Second Recent Snapshot
- Revert the working tree to the second most recent snapshot and print the content of the hello.sh file.
```
<git log --oneline>
<git checkout 62501dd -- hello.sh>
<cat hello.sh>
```
### Return to Latest Version
```
<git checkout master -- hello.sh>
<cat hello.sh>
```
## TAG me
### Referencing Current Version
- Tag the current version of the repository as v1
```
<git tag v1>
```
### Tagging Previous Version
- Tag the version immediately prior to the current version as v1-beta, without relying on commit hashes to navigate through the history.
```
<git tag -a v1-beta -m "tagging one version previous"  HEAD~1>
```
### Navigating Tagged Versions
- Move back and forth between the two tagged versions, v1 and v1-beta
```
<git switch v1>
<git switch v1-beta>
<git switch v1>
```
### Listing Tags
- Display a list of all tags present in the repository to verify successful tagging.
```
<git tag>
```
## Changed your mind?
### Reverting Changes
- Modify the latest version of the file with unwanted comments, then revert it back to its original state before staging using a Git command.
```
<git restore hello.sh>
```
### Staging and Cleaning
- Introduce unwanted changes to the file, stage them, then clean the staging area to discard the changes.
```
<git add hello.sh>
<git restore --staged hello.sh>
<git restore hello.sh>
```
### Committing and Reverting
- Add the following unwanted changes again, stage the file, commit the changes, then revert them back to their original state.
```
<git add hello.sh>
<git commit -m "unwanted but committed change">
<git revert HEAD> or <git restore --source=<commit> <file>>
```
### Tagging and Removing Commits
- Tag the latest commit with **oops**, then remove commits made after the v1 version. Ensure that the HEAD points to v1.
```
<git tag oops>
<git reset --hard v1>
<git show HEAD> or <git log>
```
### Displaying Logs with Deleted Commits:
- Show the logs with the deleted commits displayed, particularly focusing on the commit tagged oops.
```
<git reflog>
<git show oops>
<git log --all --graph --decorate --reflog>
<git fsck --full --unreachable --lost-found | grep commit>
```
### Cleaning Unreferenced Commits
- Ensure that unreferenced commits are deleted from the history, meaning there should be no logs for these deleted commits.
```
<git fsck --unreachable>
<git log --oneline>
<git reflog>
```
### Author information
- Add an author comment to the file and commit the changes.
```
<git add hello.sh>
<git commit -m "Add author information">
```
- Oops the author email was forgotten, update the file to include the email without making a new commit, but include the change in the last commit.
```
<git add hello.sh>
<git commit --amend --no-edit>
<git show HEAD>
```
**This process rewrites the history of the last commit. If you’ve already pushed this commit to a remote repository, you’ll need to force push**
## Move it
### Moving hello.sh
- Using Git commands, move the program hello.sh into a lib/ directory, and then commit the move.
```
<mkdir lib>
<git mv hello.sh ./lib/hello.sh>
<git commit -m "moving hello.sh">
```
- Create a Makefile in the root directory of the repository with the provided content and commit it to the repository.
```
<git rev-parse --show-toplevel>
<git add Makefile>
<git commit -m "Add Makefile to run the hello.sh script">

```
## blobs, trees and commits
### Exploring .git/ Directory
- Navigate to the .git/ directory in your project and examine its contents.You will have to explain the purpose of each subdirectory, including objects/, config, refs, and HEAD in the audit.
```
<ls -la .git>
```
| Subdirectory/File |                                         Purpose                                         |
|:-----------------:|:---------------------------------------------------------------------------------------:|
| objects/          | Stores all Git objects, such as commits, trees, blobs, and annotated tags.              |
| refs/             | Contains references to commits, including branches (refs/heads/) and tags (refs/tags/). |
| HEAD              | A file that points to the current branch or commit.                                     |
| config            | Repository-specific configuration file (e.g., remote repository URLs).                  |
| hooks/            | Contains scripts for automating actions (e.g., pre-commit, post-merge hooks).           |
| logs/             | Contains logs of reference updates (e.g., branch history).                              |
| index             | Staging area for changes to be committed.                                               |
| packed-refs       | A file storing packed references for branches and tags, used to optimize storage.       |
| description       | Repository description, often used in bare repositories.                                |
### Latest Object Hash:
- Find the latest object hash within the .git/objects/ directory using Git commands and print the type and content of this object using Git commands.
```
<ls -R .git/objects/>
<git log -1>
<git cat-file -t $(git log -1 --pretty=format:"%H")>
<git cat-file -p $(git log -1 --pretty=format:"%H")>
```
### Dumping Directory Tree:
- Use Git commands to dump the directory tree referenced by this commit.
```
<git rev-parse HEAD>
<git cat-file -p b8af6e3fd1184e1115e55fb148538a165aa500d1>
<git ls-tree 8f9f976d92fb83910410302ad23ce223d4f77282>
```
- Dump the contents of the lib/ directory and the hello.sh file using Git commands.
```
<git ls-tree HEAD:lib/>
<git cat-file -p 84a3d9f6511bb898ddac3549ed14f3f779c9bcbe>
```
## Branching
### Create and Switch to New Branch:
- Create a local branch named *greet* and switch to it.
- In the lib directory, create a new file named *greeter.sh* and add the provided code to it. Commit these changes.
- Update the lib/hello.sh file by adding the content below, stage and commit the changes.
- Update the Makefile with the following comment and commit the changes.
- Switch back to the main branch, compare and show the differences between the main and greet branches for Makefile, hello.sh, and greeter.sh files.
- Generate a README.md file for the project with the provided content. Commit this file.
- Draw a commit tree diagram illustrating the diverging changes between all branches to demonstrate the branch history.
```
<git branch greet>
<git switch greet>
<git add lib/greeter.sh>
<git commit -m "greeter">
<git add lib/hello.sh>
<git commit -m "hello">
<git add Makefile>
<git commit -m "makefile">
<git checkout master>
<git diff master greet -- Makefile lib/hello.sh lib/greeter.sh>
<git log --graph --oneline --all --decorate>

```
## Conflicts, merging and rebasing
### Conflicts, merging and rebasing
- Start by merging the changes from the main branch into the greet branch.
- Switch to main branch and make the changes below to the hello.sh file, save and commit the changes.
```
<git switch greet>
<git merge master>
<git switch master>
<git add lib/hello.sh>
<git commit -m "merge_2">
<git log --graph --oneline --all --decorate>
```
### Merging Main into Greet Branch (Conflict):
- Attempt to merge the main branch into greet. Bingooo! There you have it, a conflict.
- Resolve the conflict (manually or using graphical merge tools), accept changes from main branch, then commit the conflict resolution.
```
<git switch greet>
<git merge master>
<git add <conflicted-file>>
<git commit -m "Merge main into greet and resolve conflict">
```
### Rebasing Greet Branch:
- Go back to the point before the initial merge between main and greet.
- Rebase the greet branch on top of the latest changes in the main branch.
```
<git rebase master>
optional
<git rebase --continue>
```
### Merging Greet into Main:
- Merge the changes from the greet branch into the main branch.
```
<git switch master>
<git merge greet>
```
### Understanding Fast-Forwarding and Differences:
- Explain fast-forwarding and the difference between merging and rebasing.
```
Fast-Forwarding:
Definition: A fast-forward occurs when the branch being merged has no additional commits compared to the current branch. Git moves the branch pointer forward to the latest commit.
Example: If greet is ahead of main and main hasn’t diverged, merging greet into main will result in a fast-forward merge.
Difference Between Merging and Rebasing:
| Aspect            | Merging                                                                  | Rebasing                                                                     |
|:-----------------:|:------------------------------------------------------------------------:|:----------------------------------------------------------------------------:|
| History           | Creates a new merge commit, preserving the branching history.            | Rewrites history by replaying commits from one branch onto another.          |
| Use Case          | Useful when you want to retain a complete record of feature development. | Ideal for cleaning up history before integrating changes into the mainline.  |
| Conflict Handling | Conflicts are resolved at the time of merging.                           | Conflicts are resolved as each commit is replayed during the rebase process. |
| Commit Hashes     | Commit hashes remain unchanged.                                          | Commit hashes change because of rewritten history.                           |

```
## Local and remote repositories
- In the work/ directory, make a clone of the repository hello as cloned_hello. (Do not use copy command)
```
<git clone ./hello cloned_hello>
```
- Show the logs for the cloned repository.
```
<cd cloned_hello>
<git log>
```
- Display the name of the remote repository and provide more information about it.
```
<git remote -v>
<git remote show origin>
```
- List all remote and local branches in the cloned_hello repository.
```
<git branch>
<git branch -r>
<git branch -a>
```
- Make changes to the original repository, update the README.md file with the provided content, and commit the changes.
```
<cd ../hello>
<git add README.md>
<git commit -m "Update README.md with Hello World example">
```
- Inside the cloned repository (cloned_hello), fetch the changes from the remote repository and display the logs. Ensure that commits from the hello repository are included in the logs.
```
<cd ../cloned_hello>
<git fetch origin>
<git log>
```
- Merge the changes from the remote main branch into the local main branch.
```
<git merge origin/main>
```
- Add a local branch named greet tracking the remote origin/greet branch.
```
<git checkout -b greet origin/greet>
```
- Add a remote to your Git repository and push the main and greet branches to the remote.
```
<git push origin main>
<git push origin greet>
```

-Be ready for this question in the audit!

-"What is the single git command equivalent to what you did before to bring changes from remote to local main branch?"

## Bare repositories
- What is a bare repository and why is it needed?
- Create a bare repository named hello.git from the existing hello repository.
```
<git clone --bare hello hello.git>
```
- Add the bare hello.git repository as a remote to the original repository hello.
```
<git remote add shared ../hello.git>
<git remote -v>
```
- Change the README.md file in the original repository with the provided content:

- Commit the changes and push them to the shared repository.
```
<git add README.md>
<git commit -m "Update README.md in the original repository">
<git push shared master>
```
- Switch to the cloned repository cloned_hello and pull down the changes just pushed to the shared repository.
```
<git pull ../hello.git master>
```
=======
This is the Hello World example from the git project.
>>>>>>> d99ce43 (README)
