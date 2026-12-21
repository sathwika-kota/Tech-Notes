In Linux, a core concept is that everything is treated as a file.

```
pete@icebox:/home/pete $ 
```
`$` symbol at the end indicates that the shell is ready to accept commands from a regular user.

#### echo
```
echo Hello World!
```
It simply displays, the text you provide as arguments back to the terminal.

#### print working directory
```
pwd 
```
"print working directory" -> displays the full path of the directory u r currently in

#### change directory
```
cd .   ## current directory
cd ..  ## parent directory 
cd ~   ## home directory 
cd -   ## previous directory
```

#### List directories
```
ls -> list directories
```
##### Viewing Hidden Files
```
ls -a
```

##### Getting Detailed information
```
ls -l
```
This will show you detailed information, starting from the left: 
file permissions, number of links, owner name, owner group, file size, timestamp of last modification, and the file or directory name.
```
drwxr-x--- 7 pete penguingroup   4096 Nov 20 16:37 Desktop
drwxr-x--- 2 pete penguingroup   4096 Oct 19 10:46  Documents
```

##### Sorting in reverse order
```
ls -r
```

##### Combining Command Flags
```
ls -la
ls -lar
```
order doesn't matter

#### Touch

```
touch mysuperduperfile
touch file1.txt file2.txt file3.log
```
- used to create new, empty files.
- is to update the access and modification timestamps of a file or directory.
```
# Check the original timestamp 
ls -l mysuperduperfile 
# l -> long format
# Update the timestamp 
touch mysuperduperfile 

# Check the new timestamp 
ls -l mysuperduperfile

```

```
# Set file2.txt's timestamp to match file1.txt's timestamp 
touch -r file1.txt file2.txt
r -> reference
```

```
# Set the timestamp to a specific date and time 
touch -d "2023-01-01 12:30:00" mysuperduperfile
```

#### File
To find out what kind of file a file is, you can use the `file` command.
```
file banana.jpg
```

#### Cat
- viewing files
- concatinating files
```
cat myfile.txt
cat dogfile birdfile
```
##### Creating Files with Redirection
```
cat > newfile.txt
```
After running this command, you can type your text. Press `Ctrl+D` on a new line to save and exit. This will create `newfile.txt` with the text you entered. Be careful, as using `>` on an existing file will overwrite it completely.

- `-n`: This option numbers all output lines, starting from 1.
- `-b`: This option numbers only the non-empty output lines.

#### History
Your shell keeps a record of the commands you've previously entered.
```
history
```

```
##Clearing History
history -c linux

##Writing to File
history -w linux

##history -d <offset>
history -d 101
```

#### CP
```
cp [SOURCE] [DESTINATION]
```

#### move
```
mv oldfile newfile
```

#### Mkdir
```
mkdir documents
mkdir books paintings
mkdir -p books/hemmingway/favorites  ## creating nested directories like its parent and the current directory simultaneously
```

#### Rm
```
rm file1
rm -f file1  ## forceful deletion
rm -i file   ## iterative deletion
rmdir directory    ##you can remove an empty directory
```

#### Find
```
find [path] [expression]
find /home -name puppies.jpg
find /home -type d -name MyFolder  ## directory -> d
```

#### help 
```
help
ls --help
```

#### Man

They provide a detailed description of what a command does, its available options (or flags), and how to use it. They are your first and best source for command-line help.

```
man ls
```

#### what is 
This will return a short description
```
whatis cat
```

#### Exit
```
exit ## most common way to end the shell
```

#### alias
to create alias
```
alias ll='ls -la' 
alias update='sudo apt update && sudo apt upgrade'
```

```
unalias ll
```



#### Linux permissions meaning
```
drwxr-x---
[ type ][ owner ][ group ][ others ]
   1        3         3        3
```

| Part   | Characters | Meaning              |
| ------ | ---------- | -------------------- |
| type   | `d`        | directory            |
| owner  | `rwx`      | user (pete)          |
| group  | `r-x`      | group (penguingroup) |
| others | `---`      | everyone else        |
```bash
-rwxr-x--- => file
drwxr-x--- => directory
```

| Symbol | Meaning          |
| ------ | ---------------- |
| `d`    | directory        |
| `-`    | regular file     |
| `l`    | symbolic link    |
| `c`    | character device |
| `b`    | block device     |

| symabol | Meaning       |
| ------- | ------------- |
| r       | read          |
| w       | write         |
| x       | execute       |
| d       | directory     |
| -       | No permission |
