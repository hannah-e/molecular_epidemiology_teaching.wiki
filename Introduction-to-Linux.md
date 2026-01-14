## Practical 1: Introduction to Linux

- Written by Josine Min; adapted by Hannah Elliott

* * *

### Objectives

-	Get familiar working in a Linux environment
-	Learn some simple Linux commands

* * *

### Material

We will be working on a University of Bristol High Performance Computing (HPC) system, BluePebble (BP). Connecting to a HPC system will require a secure protocol. 

You will need to have:
- A Secure Shell (SSH) ([PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) for windows (UoB users: You can install this from `Company Portal`) and `Terminal` for mac (automatically installed))
- VPN service to connect to the University of Bristol with `UoB username` and `password` (if connecting off-campus). See https://uob.sharepoint.com/sites/itservices/SitePages/vpn-connect.aspx for instructions of how to download.

> Hostname: bp1-login.acrc.bris.ac.uk

- Secure FTP (SFTP) clients for connecting and transferring files (Windows: [WinSCP](https://winscp.net/eng/index.php) - UoB users: You can install this from `Company Portal`) Mac: [FileZilla](https://filezilla-project.org/)).

* * *

### Background

Linux is an open source (free), Unix-like Operating System (OS) family. We use Linux as the Operating System in High Performance Computing (HPC).

Genetic/epigenetic epidemiologists tend to work in a Linux Environment for several reasons:

- File sizes are generally large and so more easily stored on a cluster rather than a personal machine. It also means in a department, only one copy of the data is needed for many researchers to work on. 

- Lot of genetic software has been written for the Linux environment.

- Using a cluster (HPC system) means you can run jobs in parallel (e.g. analyses for each chromosome can be run at the same time, on different nodes).

We mainly use the command line on the HPC systems , e.g. terminal, console.

<br />

### Overview of the HPC
![compute_cluster](https://github.com/user-attachments/assets/f56188c3-571f-432f-a093-78d80ff84dbf)

<br />

The following is a simple flow of usage of the HPC:

- When logging onto the HPC, users arrive at the "login node". 

- submission scripts are submitted to the login node, detailing the analysis script to run, the amount of memory needed, the amount of compute time needed etc

- submitted submission scripts join a queue system as a "job"

- jobs are sent to an available "compute node" where the analysis script is run

* * *

### Logging on from a windows machine

To connect to the VPN, locate and click on the `F5` or `Big-IP Edge Client` icon in the toolbar. Click `Connect`.

Log into the University of Bristol sign-in page if you are prompted.

If you are successful you'll see 'Connected' when you click on the F5 icon in the toolbar.


From `All Programs` launch the program `PuTTy`.

The Host Name is `bp1-login.acrc.bris.ac.uk`. Click `Open`.

Type your `username` `{enter}` `password` `{enter}`.

You should now see a command line that looks like: 	`[username@bp1-login01 ~]$`

<br /> 

#### Change font of screen for PuTTY users
If you want to share screen with others then you need to change font of screen. 

Right click on top left icon (little computers)

Go to `Change Settings` > `Appearance` > `Change font to 16`. You may need to start a new Terminal to see the changes.

<br /> 

### Logging on from a mac machine
To connect to the VPN, click the `F5 Access` in the menu bar. 

Select `Connect to UoB VPN` to connect.
 
If you are successful you'll see a green filled circle next to the F5 Access icon in the toolbar.

Log into the University of Bristol sign-in page if you are prompted with your UoB login.

In the `Applications` folder go to `Utilities` and launch the program `Terminal` (a built-in `ssh` client).

Type the following (remember to replace username with your UoB username below):

`ssh username@bp1login.acrc.bris.ac.uk`

Type your `password` `{enter}`.

You should now see a command line that looks like: 	`[username@bp1-login01 ~]$`

<br /> 

#### Change font of screen for Terminal users
If you want to share screen with others then you need to change font of Terminal app on your Mac. 

`Choose Terminal` > `Preferences`, click `Profiles`, then click `Text.` 

You can change font to 16 if needed. 
<br /> 
<br />
* * *

### The empty screen!
The biggest challenge with working on linux is the lack of any point-and-click GUI interface. You need to interact with the computer by typing commands to the command line. In this session we will look at how you navigate around your Linux environment, organise and look at your files.


![bc4](https://github.com/user-attachments/assets/b3415d85-af14-4869-9bcd-15911db8f1c7)


 and not this:


![windows](https://user-images.githubusercontent.com/8133321/74757536-06ab6f00-526e-11ea-8a7a-c0929dbf0bbc.png)

<br />

### Navigating the directories
Linux has a hierarchical file structure (just like a windows or mac machine). So you need to get used to moving up and down the file structure to get to where you want to be.

![hierarchy](https://user-images.githubusercontent.com/8133321/74757569-1460f480-526e-11ea-95fc-c51ed5b12c2f.png)

When you log onto bluecrystal you land in your home directory (shortcut `~`). You can find the full pathname of your current directory by using the following command:
<br />
>`pwd`	This returns (prints) the current working directory (wd)
<br />

If you use bluecrystal for the first time, this directory should currently be empty. Check this with the following command:
<br />
> `ls`	This lists the contents of the current directory.

<br />
This is very similar to opening windows explorer (on a windows machine) or Finder (on a mac). Where you have an empty home directory.


As the directory is empty we will make some new files and folders.
<br />
> `mkdir test_dir`     mkdir will make a new directory in your current directory
<br />

We can then use the following command to 'change' into this directory
<br />
> `cd test_dir` This changes directory to `test_dir` (within the current directory)
> Now use `pwd` again to see where you are now, and `ls` to see what is there.
<br />

You can move 'up' the directory structure by using:
<br />
 > `cd ..` 

`..`denotes 'one directory up'<br />
`.`denotes 'current directory'<br />
`~` denotes 'home directory' <br />
and `/` denotes 'root directory'
<br />

> Have a play using `cd` to change up and down directories, using `pwd` and `ls` to check where you are, and using `cd ~` if you ever get "lost"
<br />

### Generating and viewing files
Now we know how to move around, lets look at making and viewing files.
<br />
> change into the test_dir (check with `pwd`)
<br />
Use the following command to make a new file:
<br />

> echo "I love molecular epidemiology" > file.txt

> Now use `ls` to see what is in the test_dir folder
<br />

You should see your new file listed.
Now how do we view this file? Depending on how much of the file you want to view there are a few options. This will become useful in the next session. But the most common options are:
<br />
> `cat file.txt`

> `head file.txt`

> `tail file.txt`

> `less -S file.txt` - NB you'll need to press 'q' to 'quit' the less view

<br />

`head {file}`	This shows the top 10 rows of a file

`tail {file}`	This shows the bottom 10 rows of a file

`cat {file}`    This command is really for concatenating >1 file, but as the default is to print the output to the screen, it's a quick way to view the entire contents of one file.

`less	{file}` 	Shows the first page of a file. The option `-S` before `{file}` can be really useful if rows are really long as it only initially shows the top left corner of the file. Typing `q` quits less.
<br />
<br />

Another useful command to get a feel for the contents of a file is:
<br />
> `wc file.txt`	  This tells you the number of rows, words and characters in a file.

> `wc -l file.txt`	The -l option returns only the number of rows.

<br />

<br />

### Editing a file using nano
 
Nano is a text editor that we can use for editing files in Linux.

- open `file.txt` using nano

> `nano file.txt`

- edit the file contents
> type `I can edit a file!`

- save the file with edits by selecting exit
> `^X` (this is control X)

- follow nano prompts to save file as `file.txt`

<br />

### Checking and changing file permissions with chmod
The chmod command is used to manage access permissions of files and directories in Linux.

There are three types of users:
- Owner: The user who owns the file.
- Group: Users who are members of the file's group.
- Others: All other users.

There are three types of permissions:
- Read (r): Allows viewing the file's contents.
- Write (w): Allows modifying the file.
- Execute (x): Allows running the file as a program.

<br />

Permissions can be viewed using the `ls -l` command:
> `ls -l file.txt`

Using chmod (symbolic method)
> `chmod [OPTIONS] [ugoa][-+=]perms... FILE`

- `u` Owner
- `g` Group
- `o` Others
- `a` All users
- `+` Adds permission
- `-` Removes Permission
- `=` Sets exact permission

Examples:
- Give execute permission for Owner
> `chmod u=rwx file.txt`

- Remove read permission for group members
> `chmod g-r`

<br />



### Transferring files

In order to download files we will have to copy them across from the server to our local computers using an SFTP client.

<br />
- Transferring files to a windows machine

Open up `WinSCP` (from the Start menu), and connect using the same credentials as you have used in `PuTTY`. Once connected you should be able to navigate to the folder `test_dir`. Local files are shown on the left hand panel. BC4 files are shown in the right hand panel. You should be able to find your file `file.txt`. Try to download `file.txt` by dragging it to the local folder location you want to move it to.
<br />

- Transferring files to a mac machine

Go to `Applications` and open `Filezilla`. Connect to bluecrystal using the same credentials as to login and set port to 22. On the left site select your local site where you want to copy the file to. On the right site, navigate to the folder `test_dir`. At the bottom right part you should be able to find your file `file.txt`. Try to download `file.txt`.
<br />

<br />

### Removing a file
 
We might want to delete a file or directory. Go back to the terminal (black screen) and type:
<br />

> `ls`

> `rm file.txt`

> `ls`

> `cd ..`

> `ls`

> `rmdir test_dir`

> `ls`
<br />

### Software

There are a many software packages installed on bluecrystal. To see all the modules that are available use:
<br />

> `module avail`

<br />

We are going to use PLINK2 in the GWAS practical. Type

> `plink`

You need to load it like this:

> `module add apps/plink2`

> `plink`

### Summary

These are the basics for navigating around a Linux file system. In the next practical we will use some of these basic commands to look at some genetic files.







