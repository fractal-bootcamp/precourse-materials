What is git? Why do we need it?
    A.  Git is a version control system that tracks changes to files over time, stores snapshots (commits) of your project at each save point, and lets you revisit or restore any previous version.
What are the top 10 commands? What do they do?
    A.  1. git clone [url] - Download a repository from GitHub to your local machine
        2. git status - See what files have changed and what's staged for commit
        3. git add [file] - Stage a file (or git add . for all files) for your next commit
        4. git commit -m "message" - Save a snapshot of your staged changes with a description
        5. git push [remote] [branch] - Upload your commits to the remote repository (e.g., GitHub)
        6. git pull - Download and merge changes from the remote into your local branch
        7. git branch - List branches (or git branch [name] to create one)
        8. git checkout [branch] - Switch to a different branch
        9. git merge [branch] - Combine another branch's changes into your current branch
        10. git log - View commit history
How do you open a PR?
    A.  Push your branch to GitHub, then use the GitHub web interface (or gh pr create via GitHub CLI) to create a Pull Request comparing your branch to the target branch.