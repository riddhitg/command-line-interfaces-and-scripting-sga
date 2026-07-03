# Command Explanations

1. `lsof -U $(whoami) | head -n 15`

   - **Explanation:** This command listed the first 15 open files and processes belonging to my current user (**riddhit**). I observed the active Bash shell, shared libraries, and terminal device files currently in use.

2. `ls -la /proc/$$/fd`

   - **Explanation:** This command displayed the file descriptors for my current shell process. It showed that standard input (0), standard output (1), and standard error (2) were all linked to **/dev/pts/1**.

3. `ls /fake_directory > standard_out.txt 2> error_out.txt`

   - **Explanation:** This command redirected normal output to **standard_out.txt** and error messages to **error_out.txt**. Since the directory does not exist, the error message was written to **error_out.txt**.

4. `cat error_out.txt`

   - **Explanation:** This command displayed the contents of the error log. It confirmed that the error message **"ls: cannot access '/fake_directory': No such file or directory"** was successfully redirected.

5. `ulimit -a`

   - **Explanation:** This command displayed the resource limits for the current shell session. I observed limits such as the maximum number of open files (**1024**) and several other system resource limits.