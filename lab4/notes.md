Question 1:
The --global option makes the Git name and email the default configuration for the current user on this computer. Without --global, the configuration applies only to the current repository.

Question 2:
The .git directory appeared when Git was initialized. It contains Git's internal repository information, including objects, references, configuration and other data used to track the project's history.

Question 3:
Git initially showed the project files that were not yet tracked. The files/folders shown as untracked included README.md and week02/. The project also contained .venv, which should not be tracked because it contains environment files.

Question 4:
After creating .gitignore, the files inside .venv no longer appeared in git status. The .gitignore file itself appeared as an untracked file because it is a normal file that Git should track.

Question 5:
.gitignore should be committed, not ignored. It tells Git which files and folders should be excluded from the repository, so keeping it in the repository lets the project consistently apply the same rules.

Question 6:
README.md moved from the "Untracked files" section to the "Changes to be committed" section after git add README.md. This means it moved from the working directory into the staging area.

Question 7:
The commit output showed that 2 files were changed and that .gitignore and README.md were created. The commit saved these staged files as the first version in Git history.

Question 8:
The first seven characters, such as 7155f50, are the short form of the commit hash. They identify a particular commit so Git can refer to that exact saved version.
