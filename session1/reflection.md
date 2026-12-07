\# Session 1 Reflection



\## Q1. Why is a commit history useful when maintaining software?



A commit history helps me track what changed in a file and when the change was made. For example, if I noticed an error in my student details in README.md, I could look at commit 8f4611b, titled Add student name to README. By comparing it with the previous commit, I could see the exact line I added and check what needs correcting.





\## Q2. What is the difference between Git and GitHub?



Git is the version control tool I used on my laptop to track changes in my `scm-lab-evidence` repository. For example, I used `git commit` to save a version of my README and `git log` to view its history. GitHub is the online platform where I uploaded that repository using `git push`. In my `skills-introduction-to-github` repository, I used GitHub to open pull request #2 and merge my profile file into `main`.





\## Q3. What risk does using a branch and a pull request reduce?



Using a branch reduces the risk of adding an unfinished or incorrect change to `main`. I added `PROFILE.md` on `my-first-branch`, so I could still correct the file while the change was separate from `main`. Pull request #2 gave me a chance to review the change and see whether the checks passed before merging it.





\## Q4. Which commands changed my computer, and which changed GitHub?



I used `git add` and `git commit` to record changes to `README.md` in the repository on my laptop. When I ran `git merge session1-notes`, it updated my local `main` branch. I used `git push` to send those commits to GitHub, and later used it again from the teammate folder to upload the commit that added `teammate.md`. Back in my original folder, I ran `git pull` to bring that commit from GitHub onto my laptop.





\## Git Concept Table



| Term | Meaning |

|---|---|

| Repository | A project repository stores files and their commit history so I can look back at earlier versions. |

| Working tree | The working tree contains the files I can open and edit in my project folder, such as `README.md`. |

| Staging area | The staging area holds the changes I select with `git add` for my next commit. |

| Commit | A commit records a snapshot of my staged work with a message, such as `Add Session 1 notes`. |

| Branch | A branch lets me work on a separate line of development, as I did with `session1-notes`. |

| Merge | A merge brings the work from one branch into another, as when I merged `session1-notes` into `main`. |

| Remote | A remote is a saved connection to another repository, such as `origin` pointing to my repository on GitHub. |

| Push | I use `git push` to send local commits to the remote repository. |

| Pull | I use `git pull` to download changes from the remote and bring them into my current branch. |

| Clone | I use `git clone` to create a local copy of a repository, as I did for the teammate folder. |

