# Lab 4 Questions

## Question 1
The --global option makes the Git configuration apply to all repositories for my user account. Without --global, the setting would apply only to the current repository.

## Question 2
The .git directory appeared with ls -a but was hidden from the normal ls output. It contains Git's internal information, including the repository history, configuration, and other data Git uses to track the project.

## Question 3
Git was offering to track the files and folders already present in the coding-cafe directory. The .venv folder contained many files that were not part of my own lab work and was therefore something that should not be tracked.

## Question 4
After creating .gitignore, the files inside .venv/ no longer appeared in git status. The ignore rules told Git not to show those files as untracked.

## Question 5
.gitignore should be committed rather than ignored. It contains the rules that tell Git which files and folders should be ignored, so the repository needs to keep this file for the rules to be shared and applied consistently.

## Question 6
README.md moved from the list of untracked files to the list of changes to be committed after I ran git add README.md. In the three-places model, the file moved from the working tree to the staging area.

## Question 7
After the commit, Git printed information showing that a new commit had been created, including the commit hash and the commit message. It also reported how many files were changed in that commit.

## Question 8
The first seven characters of a commit hash are a shortened form of the commit's unique SHA-1 identifier. They provide a convenient way to refer to a particular commit in Git history.

## Question 9
The four steps are edit, stage, commit, and check the history. This is the repetitive Git loop used to save and track changes.

## Question 10
README.md gets a special name because GitHub recognizes it as the main introduction to a repository. Keeping it at the top level allows GitHub to display it prominently on the repository's front page.

## Question 11
gh auth login authenticated the GitHub CLI with my GitHub account and stored the authentication credentials. This allows Git to authenticate with GitHub without asking for my GitHub password every time I push.

## Question 12
The README.md file is shown on the front page of the GitHub repository. GitHub automatically recognizes a top-level README.md file and renders its Markdown as formatted text.

## Question 13
No, pushing did not change my local Git history. The commits shown by git log --oneline remained the same; git push copied the local commits to the remote GitHub repository.

## Question 14
A private repository exists on GitHub but only people who have been given access can view it. If a repository does not exist on GitHub, there is no online repository or repository history there for anyone to access.
