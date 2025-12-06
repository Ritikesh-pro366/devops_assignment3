# devops_assignment3 :  Hands-on with Linux: Install and Run Ubuntu VM
Step-by-Step Actions to Perform

Install Oracle VirtualBox:

Go to the official VirtualBox website (virtualbox.org) and download the version for your host OS (e.g., Windows, macOS).
Run the installer and follow the prompts. Accept default settings unless you have specific needs.
Screenshot: Capture the installation completion screen or the VirtualBox main window after opening it.
Download Ubuntu ISO:

Visit ubuntu.com/download/desktop and download the latest LTS (Long-Term Support) version (e.g., Ubuntu 22.04 or newer).
Choose the ISO file (about 4-5 GB). Save it to a folder on our computer

Screenshot: Show the download page or the saved ISO file in your file explorer. .<img width="1920" height="1200" alt="Screenshot 2025-12-06 134633" src="https://github.com/user-attachments/assets/ffd98908-6d6d-4e70-8847-7c055515ceb3" />

Create a Linux VM:

Open VirtualBox and click "New" to create a VM.
Name it (e.g., "Ubuntu VM"), select "Linux" as Type and "Ubuntu (64-bit)" as Version.
Allocate RAM (at least 2-4 GB) and create a virtual hard disk (VDI, dynamically allocated, 20-30 GB).

Screenshot: Capture the VM creation wizard steps, especially the summary screen.<img width="1920" height="1200" alt="Screenshot 2025-12-06 135437" src="https://github.com/user-attachments/assets/08b28e38-844d-4f25-9c91-a988ba9dff97" />

Install Ubuntu:

Select our new VM in VirtualBox and click "Start."
When prompted, select the Ubuntu ISO file you downloaded.
Follow the Ubuntu installer: Choose language, install options (e.g., minimal or normal), set username/password, and proceed.
After installation, reboot and log in.

Screenshot: Key steps like the installer welcome screen, partitioning, and the first login.

<img width="1920" height="1200" alt="Screenshot 2025-12-06 154103" src="https://github.com/user-attachments/assets/e4231ab6-8ca3-4cd4-aaa5-25cc2f737e01" />

Perform Basic Commands:

Open the Terminal in Ubuntu (search for "Terminal" in the app menu).
Run basic commands like:
pwd (print working directory)
ls (list files)
mkdir testfolder (make a directory)
cd testfolder (change directory)
touch testfile.txt (create a file)
echo "Hello, Linux!" > testfile.txt (write to file)
cat testfile.txt (view file contents)
sudo apt update (update package list – enter password when prompted)

Screenshot: Terminal windows showing each command and its output. Take multiple screenshots for clarity.

![IMG20251206215352](https://github.com/user-attachments/assets/bf69acf9-b368-4fd9-b087-ac06cd554706)

Use our OS's built-in screenshot tool (e.g., Snip & Sketch on Windows, Cmd+Shift+4 on macOS).
Label them clearly (e.g., "VirtualBox Installation.png") and attach them to your blog post.

Sample Blog Post Draft

Hands-On with Linux: Installing and Running an Ubuntu VM
As a developer, getting comfortable with Linux is essential, especially in DevOps where it powers most servers and tools. This post walks through installing Ubuntu on a virtual machine using VirtualBox, a key skill for testing environments without affecting our main computer. I'll cover the steps, share screenshots, and demonstrate basic terminal commands.

First, I installed Oracle VirtualBox from virtualbox.org. It's free and easy—download the installer for our  OS, run it, and you're set. 

Next, I downloaded the Ubuntu ISO from ubuntu.com. I chose the 22.04 LTS version for stability.

With VirtualBox ready, I created a new VM. I named it "MyUbuntuVM," selected Linux as the type, and allocated 4GB RAM and 25GB storage. 

Starting the VM, I pointed it to the ISO. The Ubuntu installer booted up. I selected English, chose "Install Ubuntu," and set up my user account. The process took about 20 minutes.
Once installed, I opened the Terminal. Linux's command line is powerful for automation. I started with pwd to see my current directory (/home/username). Then, ls listed files. I created a folder with mkdir testfolder, navigated with cd testfolder, and made a file with touch testfile.txt. Using echo "Hello, Linux!" > testfile.txt, I added content, and cat testfile.txt displayed it. Finally, sudo apt update updated the system packages.
This hands-on experience showed me Linux's flexibility. The terminal feels efficient compared to GUI-heavy systems, and commands like these are basics for scripting in DevOps. VirtualBox makes it safe to experiment without risking my host machine.
