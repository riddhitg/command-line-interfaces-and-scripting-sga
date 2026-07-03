# Command Explanations

1. `lsblk`

   - **Explanation:** This command listed all available block storage devices and their partitions. It displayed my primary NVMe drive (`nvme0n1`) along with its Linux, Windows, EFI, and recovery partitions, as well as several Snap loop devices.

2. `df -h`

   - **Explanation:** This command displayed disk usage in a human-readable format. I observed that the Linux root partition (`/dev/nvme0n1p5`) has a total size of **233G**, with **61G used**, **160G available**, and **28% disk usage**.

3. `df -i`

   - **Explanation:** This command displayed inode usage for mounted filesystems. The Linux root partition contains **15,556,608** total inodes with **887,308** used, resulting in only **6% inode utilization**, which indicates a healthy filesystem.

4. `vi Storage_Assessment_Report.txt`

   - **Explanation:** I used the **vi** text editor to create and save the storage assessment report after collecting the required storage information from the previous commands.