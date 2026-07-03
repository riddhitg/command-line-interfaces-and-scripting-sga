1. `whoami`

   - **Explanation:** I ran this command to display my current effective user ID. It confirmed that I am logged in as the user **riddhit**.

2. `groups`

   - **Explanation:** This command prints the groups a user belongs to. The output verified that my account belongs to the **users** group.

3. `echo $SHELL`

   - **Explanation:** By echoing the SHELL environment variable, I verified the command-line interpreter currently in use. The output showed **/bin/bash** as my current shell.

4. `pwd`

   - **Explanation:** This command prints the absolute path of the current working directory. It confirmed that I was working in my home directory, **/home/riddhit**.

5. `ls -ls`

   - **Explanation:** This command lists the contents of the current directory along with their sizes and permissions. The output showed that the home directory is currently empty, indicating no files or folders have been created yet.

6. `ping -c 4 google.com`

   - **Explanation:** This command sent four ICMP echo requests to Google to test internet connectivity. It received all four replies successfully with **0% packet loss**, confirming that the system is connected to the internet.