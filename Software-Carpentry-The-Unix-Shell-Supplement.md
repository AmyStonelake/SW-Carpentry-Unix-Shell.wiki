This is a supplement for teaching the Software Carpentry course, The Unix Shell.

## 1. Introducing the Shell

1. What is "The Unix Shell"?

A Unix shell is a program used for typing commands. The "Bash" (Bourne Again shell) shell is the most common Unix shell, and the one we will use in this course. Other Unix shells are C shell and Bourne shell. We won't go into details here on Unix shells, you can read more at "[Unix - What is Shells?](https://www.tutorialspoint.com/unix/unix-shell.htm)". 

**The command prompt "$" is issued by the shell - when you see it you can type a command.**

2. What is the difference between Unix and Linux ?

The terms "Unix" and "Linux" are sometimes used interchangeably. They are similar, but not exactly the same thing. Both are operating systems, but Unix was developed first (in the late 1960's at AT&T Bell Labs). The Linux operating system came about in the 1990's as a "clone" of the Unix system. To understand more about the similarities and differences of Unix and Linux please see "[What's the Difference Between Unix and Linux?](https://www.guru99.com/difference-unix-vs-linux.html)".

3. Why should we spend time learning the Unix Shell?

Many tools for biological data analysis are freely available and supported on Unix systems. You may have heard of these tools relevant to Next-Generation Sequencing (NGS) - bowtie, bwa, cellranger, cufflinks, cut adapt, fastq_screen, GATK, IGV. For a complete list of Unix tools available to you within the NIH High Performance Cluster Biowulf, see "[https://hpc.nih.gov/apps/#hts](https://hpc.nih.gov/apps/#hts)".

4. A few more facts about the Unix shell...

Unix is an operating system, just like MacOS or Windows. Unlike these operating systems however, Unix does not use a Graphical User Interface (GUI) or "point-and-click" environment. (It is possible to use graphical interfaces on Unix systems but we won't cover that here). Unix can be used to automate repetitive tasks and is useful for working with big data. We will see how useful Unix is as we move through this course. Unix commands must be typed exactly as shown, including spaces and whether in upper or lower case. (Unix commands are in lower case). File and directory (folder) names can be upper or lower case. 

NOTE: Do not use spaces in file names in Unix. This causes problems. Learn to use slashes or underbars to indicate spaces, like this:

my_file_name.txt OR my-file-name.txt NOT my file name.txt

5. Regarding "Nelle's Pipeline: A Typical Problem", we will learn the following in this course:

* navigate to a file/directory
* create a file/directory
* check the length of a file
* chain commands together
* retrieve a set of files
* iterate over files
* run a shell script containing a pipeline

## 2. The Shell (Commands)

(content from [Software Carpentry, The Unix Shell, Introducing the Shell](https://swcarpentry.github.io/shell-novice/01-intro/index.html))

Logging into the VM (Virtual Machine). You must be on VPN (Virtual Private Network) to connect to the VM.

Use the terminal program for (Mac) or PowerShell/PuTTY for (PC).

```
ssh username@ncias-d2811-v.nci.nih.gov
```

where "username" is your NIH username.

**Type in your NIH password. Remember your cursor will not move as you type your password, this is a security feature but can be confusing the first time you log in.**

After logging in to the VM (virtual machine), you will be presented with a command prompt where you can type commands. The command prompt for the Bash shell is the dollar sign ($).

You will see username@ncias-d2811-v~ $ at the command line, where "username" is your username. This VM system has been set up where the username and command prompt are in yellow, directory names are in blue, and file names are in black.

```
username@ncias-d2811-v:~ $ 
```
**Your first three Unix commands, ls (list), cd (change directory) and pwd (print working directory).**

Now we will type our first Unix command, "ls" which means "list" and will show you the contents of the directory (folder) you are in.

```
$ ls
```

You type the "ls", not the "$". The dollar sign is just there to show you have a working command line where you can type commands. When you hit return/enter on your keyboard to issue this command, you are presented with a list of the contents of the directory. Here you should see "Desktop" in blue which tells you it is a directory. There are other ways to indicate a directory we will look at later. 

If you mis-type a command, you will get a "command not found" error. Unix commands must be typed exactly as shown at the command line. 

**This section is a little different from the Software Carpentry content, since the directories are set up slightly differently.** 


```
Desktop
```

Now we will learn our second Unix command, "cd" or "change directories". We want to change directories to the "Desktop" directory. There is a space between "cd" and "Desktop". 

```
$ cd Desktop
```

Now type in "ls" again.

```
$ ls
```

And see this.

```
shell-lesson-data
```

This is a directory containing the course content. Notice it is blue because it is a directory. Now all Unix systems are set up with these colors, but use of a color scheme is common. 

We will again use the "cd" command to go to the "shell-lesson-data" directory.

```
$ cd shell-lesson-data
```

and now use "ls" again to see what is in this directory.

```
$ ls
```

You should see a list of files and directories like this:

```
creatures   molecules   notes.txt   pizza.cfg   writing
data   north-pacific-gyre   numbers.txt   solar.pdf
```

Our next command, "pwd" or "print working directory" will show us that we are now in the "shell-lesson-data" directory within the "Desktop" directory within your "home" directory.

```
$ pwd
```

you should see something like

```
/home/username/Desktop/shell-lesson-data
```

Where "username" is your username. 


## 3. Navigating Files and Directories

(from Software Carpentry, The Unix Shell, Navigating Files and Directories)

**Questions**
* How can I move around on my computer?
* How can I see what files and directories I have?
* How can I specify the location of a file or directory on my computer?

**Objectives**
* Explain the similarities and differences between a file and a directory.
* Translate an absolute path into a relative path and vice versa.
* Construct absolute and relative paths that identify specific files and directories.
* Use options and arguments to change the behavior of a shell command.
* Demonstrate the use of tab completion and explain its advantages.

Our next command, is "pwd" for "print working directory". 

```
$ pwd
```

You will see something like this.

```
username@ncias-d2811-v:~/Desktop/shell-lesson-data $
```

where "username" is your username.

_Home directory variation_

_Slashes_

Your home directory may look different whether you are on a Linux machine, a Mac, or Windows PC. In this class we will be using a Virtual Machine (Unix). A leading forward slash "/" indicates the root directory, from which all other directories are found. When the forward slash character "/" is found within a path, it is a separator. 

```
/Users/username/data/class_data/file.txt
```

Clearing your terminal with the "clear" command. I will use this during class to keep my screen from getting too cluttered. You do not have to type "clear" when I do, but you can. 

```
$ clear
```

_Getting help_

```
$ ls --help
```

or use the "man" pages.

```
$ man ls
```

You can also find man pages and other help on the internet. Sometimes putting your error message in a search bar and searching can lead you to a solution. 

Unsupported command-line options

If you type commands or flags that are not supported, you will get an error message.
```
$ ls -j
```
is not a valid command




Exercises: 
* Exploring more "ls" flags (ls -l) combined with (ls -h). What does this do?
* Listing in reverse chronological order. Try (ls -t), (ls -r), and then combine them as (ls -tr)

Exploring other directories

```
ls -F Desktop
```

```
ls -F Desktop/shell-lesson-data
```

Other hidden files

Two more shortcuts

Exercises:
* Absolute vs. relative paths
* Relative path resolution
* ls Reading comprehension

General syntax of a shell command

Nelle's pipeline: Organizing files

Sorting output

**Key Points**

* The file system is responsible for managing information on the disk.
* Information is stored in files, which are stored in directories (folders).
* Directories can also store other directories, which then form a directory tree.
* cd [path] changes the current working directory.
* ls [path] prints a listing of a specific file or directory; ls on its own lists the current working directory.
* pwd prints the user’s current working directory.
* / on its own is the root directory of the whole file system.
* Most commands take options (flags) that begin with a -.
* A relative path specifies a location starting from the current location.
* An absolute path specifies a location from the root of the file system.
* Directory names in a path are separated with / on Unix, but \ on Windows.
* .. means ‘the directory above the current one’; . on its own means ‘the current directory’.
