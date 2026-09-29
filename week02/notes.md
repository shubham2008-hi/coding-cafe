Q1. What did pwd print?
Ans. /home/shubham

Q2. What did ls -a show that plain ls did not?
Ans. ls -a showed hidden files and directories that plain ls did not show, such as .bashrc, .cache, .config, and .profile.

Q3. Pick one line from ls -l. What do you think the first column means?
Ans. The first column shows the file type and permissions. For example, the first character d means the item is a directory.

Q4. Why does coding-cafe/week02 work from where you are standing? Which kind of path is it?
Ans. It works because I am in /home/shubham and coding-cafe/week02 is relative to my current directory. It is a relative path.

Q5. mv did two different jobs above. What were they?
Ans. mv was used first to move README-backup.md from coding-cafe into week01. It was then used to rename README-backup.md to
   old-readme.md. 

Q6. How many folders are on your `PATH`? (They are separated by `:`)
Ans. There are 23 folders on my PATH.

Q7. Write down exactly where your `python3` lives. You will need this again in a minute.
Ans. My python3 is located at /usr/bin/python3.

Q8. Compare your answer to 7 with the person next to you. Are they the same? If not, why might that be?
Ans. Yes, our paths are the same because we are both using the standard Python installation in WSL.

Q9. What exactly did the shell say? Explain the error in your own words, using the word **PATH**.
Ans. The error means that the command pyton3 does not exist because the command name is misspelled. I would fix it by typing 
   python3 instead.

Q10. `.venv` did not appear with plain `ls`. Why not? 
Ans. .venv did not appear with plain ls because it is a hidden directory. Files and directories beginning with . are
   hidden, and ls -a shows them.

Q11. What changed about your prompt?
ANs. The prompt changed by adding (.venv) at the beginning. This shows that the virtual environment is currently active.

Q12. Compare this with what you wrote down for question 7. Is it the same path? If not, what does that tell
   you about what `activate` actually did to your `PATH`?
Ans. No, it is different from Q7. Q7 showed /usr/bin/python3, but after activation it points to .venv/bin/python3, showing
   that activating the virtual environment changed my PATH to use the Python inside the virtual environment.

Q13. What is in the second list that was not in the first?
Ans. The second pip list shows requests and its dependencies: certfi, charset-normalizer, idna, and urllib3. These were not
   present in the first pip list.

Q14. Where does `python3` point now?
Ans. The pip being used is the one inside my virtual environment, located under /home/shubham/coding-cafe/week02/.venv. This is
   different from the system Python location /usr/bin/python3 from Q7.

Q15. Find what `ls -h` does. Write it in your own words.
Ans. The -h option of ls makes file sizes human-readable. For example, instead of showing sizes only in bytes, it can show them
   as 1K, 234 M, or 56G.

Q16. What is the difference between what Ctrl + C and Ctrl + D did?
ANs. Ctrl + C interrupts the current process or input, while Ctrl + D sends an EOF signal. In this case, Ctrl + D exits the 
   Python interpreter and returns to the terminal.
