This is a supplement for teaching the Software Carpentry course, The Unix Shell and contains content directly from [https://swcarpentry.github.io/shell-novice/](https://swcarpentry.github.io/shell-novice/).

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

NOTE: Do not use spaces in file names in Unix. This causes problems. Learn to use hyphens or underbars to indicate spaces, like this:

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
* How can I move around on my computer? (cd) 
* How can I see what files and directories I have? (ls)
* How can I specify the location of a file or directory on my computer? (pwd)

**Objectives**
* Explain the similarities and differences between a file and a directory.
* Translate an absolute path into a relative path and vice versa.
* Construct absolute and relative paths that identify specific files and directories.
* Use options and arguments to change the behavior of a shell command.
* Demonstrate the use of tab completion and explain its advantages.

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
```
ls -a
```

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


## 4. Pipes and Filters

(original content from https://swcarpentry.github.io/shell-novice/04-pipefilter/index.html)

**Questions**
* How can I combine existing commands to do new things?

**Objectives**
* Redirect a command’s output to a file.
* Process a file instead of keyboard input using redirection.
* Construct command pipelines with two or more stages.
* Explain what usually happens if a program or pipeline isn’t given any input to process.
* Explain Unix’s ‘small pieces, loosely joined’ philosophy.


**Let's learn how to combine programs to complete tasks.** 

Please join me in typing these commands as we move through the content.

Starting from /home/username/Desktop/shell-lesson-data. Since we are in our home directory when we log in, we can get there by:

```
$ cd Desktop/shell-lesson-data
```

Let's see what's here.

```
$ ls
```

You should see this.

```
creatures   molecules   notes.txt   pizza.cfg   writing
data   north-pacific-gyre   numbers.txt   solar.pdf
```

Now let's look at the contents of one of the directories within "shell-lesson-data".

```
$ ls molecules
```

This command lists the contents of the directory "molecules". Here's the output. These files are in Protein Data Bank format with extension ".pdb". 

```
cubane.pdb  ethane.pdb  methane.pdb
octane.pdb  pentane.pdb propane.pdb
```

**Next up, the word count "wc" command.**

Let's go to the molecules directory and run the "wc" or "word count" command. This command counts the number of lines, words and characters in a file. This can be very helpful for checking the expected and actual outputs of a command. 

Let's go to the "molecules" directory and try using the word count command "wc".
```
$ cd molecules
$ wc cubane.pdb
```

Output is:

```
20  156  1158  cubane.pdb
```

So there are 20 lines, 156 words, and 1158 characters in the "cubane.pdb" file. 

What if we run the "wc" command using a wildcard "*" (which matches zero or more characters)? 

```
$ wc *.pdb
```
This gives us the lines, words and characters of every file ending in ".pdb" in the directory.

Output

```
  20  156  1158  cubane.pdb
  12  84   622   ethane.pdb
   9  57   422   methane.pdb
  30  246  1828  octane.pdb
  21  165  1226  pentane.pdb
  15  111  825   propane.pdb
 107  819  6081  total
```

In addition to counting all lines, words and characters in each file, "wc" command also shows the total lines, words and characters in all of the ".pdb" files.

If you just want to see the line count for each file, you can run the "wc" command with the "-l" option.

```
$ wc -l *.pdb
```

Here is the output.

```
  20  cubane.pdb
  12  ethane.pdb
   9  methane.pdb
  30  octane.pdb
  21  pentane.pdb
  15  propane.pdb
 107  total
```

also showing 107 lines total in all of the ".pdb" files. 

What happens if you run the "wc" command without specifying a file name?

```
$ wc -l
```

The system is waiting for data and "hangs" without giving you the command line back. How to fix this? 
**Hit "CONTROL + C". This is a useful bit of information on what to do if your unix command "hangs" and does not give you the command line back.**

### Capturing output from commands

Instead of printing to the screen, we'd like to capture the output of the "wc" command in a file. How can we do that? By using the ">" symbol.

```
$ wc -l *.pdb > lengths.txt
```
__Programmers think they're funny.___

To see the contents of the "lengths.txt" file we just created, there are several commands you can use.

**Meet cat, head and tail.** The "cat" (concatenate) command, can be used to look at the contents of a file or concatenate the output of several files.

```
$ cat lengths.txt
```
What do you see?

```
$ cat cubane.pdb ethane.pdb > molecule_lengths.txt
$ wc molecule_lengths.txt
```
What do you get?

With the "head" command, you can look at the first 10 lines of a file (by default) or however many lines you'd like to with the "-n" option.

```
$ cd data
$ ls
```
First we'll look at "head". 

```
$ head animals.txt
```

or 

``` 
$ head  -n 5 animals.txt
```

and let's try tail.

```
$ tail animals.txt
```

and

```
$ tail -n 5 animals.txt
```

**More or less? Using the "less" command.**

A more versatile command, especially for looking at very large files, is "less", which opens a file for reading and allows us to scroll through it a pageful at a time. Pressing the spacebar moves you forward one page, and pressing "b" moves you back a page. The "less" command replaces an older command, "more" which functions similarly to "less" but does not have all its' functionality.

**Remember! To get out of the "less" command and get back to your command line you need to press "q"!**

### Filtering output

Let's try a few more commands...

The "sort" command can sort numerically or alphanumerically. What's the difference?

Let's look at our "lengths.txt" file.

```
$ less lengths.txt
```

File looks like this.

```
10
2
19
22
6
```

Now if we sort the results...

```
$ sort lengths.txt
```

Why doesn't this appear to be sorted properly?

```
10
19
2
22
6
```

The "sort" command sorts lines alphabetically, if it is used without any flags. To sort numerically, add the "-n" option. 

What is the difference between a __lexical__ and __numerical__ sort?

**Alphanumeric characters:** consists of letters and numerals. 

**Numeric characters:** numerals only.

**Lexical sort** numbers are sorted based on first digit and before letters. Uppercase letters sort before lowercase. 

**Numerical sort** is only used for numbers. The numerical value of the entire number is computed and then sorted in ascending order, smallest to largest.

**Exercise: What does "sort -n" do?**

```
$ sort -n lengths.txt
```

Output is:

```
2
6
10
19
22
```

This output looks more like what we were expecting.

__What effect does "-n" have on the "sort" command?__ 

**At some point everyone makes this mistake.**

```
$ sort -n lengths.txt > lengths.txt
```

What is this command doing? It is overwriting the original content of "lengths.txt" with the output from the "sort -n" command. Why don't you want to do this?

Instead let's learn how to "append" results to a file.

**Exercise** What does ">>" mean?

"echo" is a unix command tool that displays lines of text passed as arguments on the command line. It works like this.

```
$ echo The echo command prints text
```

Output

``` 
The echo command prints text
```

Ok, so what happens when we use the "append" command? Let's type each command twice.

```
$ echo hello > testfile01.txt
$ echo hello > testfile01.txt
```

and 

```
$ echo hello >> testfile02.txt
$ echo hello >> testfile02.txt
```

What happens? When using the ">" command, the new results will over-write the old results. To capture all results, use the append ">>" command instead.

**Exercise** Appending data. Take a look at the /shell-lesson-data/data/animals.txt file.

```
$ head -n 3 animals.txt > animals-subset.txt
$ tail -n 2 animals.txt >> animals-subset.txt
```

What will the output file "animals-subset.txt" contain?

1. The first three lines of animals.txt
2. The last two lines of animals.txt
3. The first three lines and the last two lines of animals.txt
4. The second and third lines of animals.txt

### Passing output to another command

The hardest thing about using the "pipe" symbol "|" is finding it on your keyboard. It is on the right-hand side with the backslash (\\) symbol. Find it now. The "pipe" takes the output of the first command and uses it as input to the second command.

```
$ sort -n lengths.txt | head -n 1
```

What will be the output of this command? Remember the contents of "lengths.txt".

```
  20  cubane.pdb
  12  ethane.pdb
   9  methane.pdb
  30  octane.pdb
  21  pentane.pdb
  15  propane.pdb
 107  total
```



### Combining multiple commands

Pipe "|" commands can be chained together to form pipelines, which produces output of all the commands together.

For example,

```
$ wc -l *.pdb | sort -n
```

Output
```
   9 methane.pdb
  12 ethane.pdb
  15 propane.pdb
  20 cubane.pdb
  21 pentane.pdb
  30 octane.pdb
 107 total
```

Now add another pipe.

```
$ wc -l *.pdb | sort -n | head -n 1
```

Output is:
```
9  methane.pdb
```

This is the same output we got by sorting "lengths.txt" file and choosing "head -n 1". 

**Lesson: In Unix there is always more than one way to do things.**

**Exercise: Piping Commands Together**

Which of these commands will help us find the 3 files with the least number of lines?

```
1. wc -l * > sort -n > head -n 3
1. wc -l * | sort -n | head -n 1-3
1. wc -l * | head -n 3 | sort -n
1. wc -l * | sort -n | head -n 3
```

Let's try it in the "shell-lesson-data/molecules" directory.

### Tools designed to work together

Unix ability to create pipelines of commands working together is the foundation of its' success. 

**Exercise: Pipe Reading Comprehension**

What is the output of this command line? Remember you need to be in the "Desktop/shell-lesson-data/data" directory to look at "animals.txt" file. How can you determine what the function of the "-r" flag is on the sort command? What is this command doing? (Remember to hit "q" to get out of "man")
```
$ cat animals.txt | head -n 5 | tail -n 3 | sort -r > final.txt
```

Let's give it a try in the "shell-lesson-data" directory to see if we are correct.

```
$ less final.txt
```

shows this output. Does this look correct? Remember that the sort was performed in reverse order with the flag "-r".

```
2012-11-06,rabbit
2012-11-06,deer
2012-11-05,raccoon
```

If you didn't want to create an output file and see the results on the command line, you could skip the last part "> final.txt".

**Exercise: Pipe Construction**

What output does this command create? What does the "cut" command with these options do? How could you find out?

```
$ cut -d , -f 2 animals.txt
```

Produces this output:

```
deer
rabbit
raccoon
rabbit
deer
fox
rabbit
bear
```

```
$ man cut
```
Output:
```
cut - cut our selected protions of each line of a file
-d Use delim as the field delimiter character instead of the tab character
-f The list specifies fields, separated in the input by the field
             delimiter character (see the -d option.)  Output fields are sepa-
             rated by a single occurrence of the field delimiter character.
```
**Exercise: Which Pipe?**

The "uniq" command is used to edit our repeat lines in a file. With the "-c" option, it also gives a count of the number of times a line occurs. 

Usage:
```
$ uniq -c animals.txt
```

and see

```
   1 2012-11-05,deer
   1 2012-11-05,rabbit
   1 2012-11-05,raccoon
   1 2012-11-06,rabbit
   1 2012-11-06,deer
   1 2012-11-06,fox
   1 2012-11-07,rabbit
   1 2012-11-07,bear
```

Why does it show "rabbit" multiple times? Did the "uniq" command work? What if we remove the dates and commas from each line and then run "uniq", what would you see? Which of these lines does that? Choose which line would create a table that shows count data for each type of animal in "animals.txt". 


1. sort animals.txt | uniq -c
1. sort -t, -k2,2 animals.txt | uniq -c
1. cut -d, -f 2 animals.txt | uniq -c
1. cut -d, -f 2 animals.txt | sort | uniq -c
1. cut -d, -f 2 animals.txt | sort | uniq -c | wc -l

### Nelle's Pipeline: Checking Files

Nelle has run her samples through the assay machines and created 17 files in the north-pacific-gyre/2012-07-03 directory described earlier. As a quick check, starting from her home directory, Nelle types:

```
$ cd north-pacific-gyre/2012-07-03
$ wc -l *.txt
```

The output is 18 lines that look like this
```
300 NENE01729A.txt
300 NENE01729B.txt
300 NENE01736A.txt
300 NENE01751A.txt
300 NENE01751B.txt
300 NENE01812A.txt
```

Now she types this:

```
$ wc -l *.txt | sort -n | head -n 5
```

and sees

```
 240 NENE02018B.txt
 300 NENE01729A.txt
 300 NENE01729B.txt
 300 NENE01736A.txt
 300 NENE01751A.txt
```

Whoops: one of the files is 60 lines shorter than the others. When she goes back and checks it, she sees that she did that assay at 8:00 on a Monday morning — someone was probably in using the machine on the weekend, and she forgot to reset it. Before re-running that sample, she checks to see if any files have too much data:

```
$ wc -l *.txt | sort -n | tail -n 5
```
gets this

```
 300 NENE02040B.txt
 300 NENE02040Z.txt
 300 NENE02043A.txt
 300 NENE02043B.txt
5040 total
```

Those numbers look good — but what’s that ‘Z’ doing there in the third-to-last line? All of her samples should be marked ‘A’ or ‘B’; by convention, her lab uses ‘Z’ to indicate samples with missing information. To find others like it, she does this:

```
$ ls *Z.txt
```

```
NENE01971Z.txt    NENE02040Z.txt
```

Sure enough, when she checks the log on her laptop, there’s no depth recorded for either of those samples. Since it’s too late to get the information any other way, she must exclude those two files from her analysis. She could delete them using rm, but there are actually some analyses she might do later where depth doesn’t matter, so instead, she’ll have to be careful later on to select files using the wildcard expressions NENE*A.txt NENE*B.txt.

**Exercise: Removing Unneeded Files**

Which command removes only ".txt" files and not ".dat"?

1. rm ?.txt
1. rm *.txt
1. rm * .txt
1. rm *.*

### Key Points
* wc counts lines, words, and characters in its inputs.
* cat displays the contents of its inputs.
* sort sorts its inputs.
* head displays the first 10 lines of its input.
* tail displays the last 10 lines of its input.
* command > [file] redirects a command’s output to a file (overwriting any existing content).
* command >> [file] appends a command’s output to a file.
* [first] | [second] is a pipeline: the output of the first command is used as the input to the second.
* The best way to use the shell is to use pipes to combine simple single-purpose programs (filters).