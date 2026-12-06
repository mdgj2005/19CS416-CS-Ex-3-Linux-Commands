# 19CS416-CS-Ex-3-Linux-Commands

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="795" height="55" alt="image" src="https://github.com/user-attachments/assets/5f318cf6-352a-46dd-a295-b43d90bced31" />

### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**
<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/6714f7cd-a03c-45d8-b785-7d85bb31c219" />

### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**
<img width="811" height="153" alt="image" src="https://github.com/user-attachments/assets/652b41a7-4747-4084-bb06-db26d3ebad6d" />

### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**
<img width="795" height="210" alt="image" src="https://github.com/user-attachments/assets/7c9d165c-ae4d-4550-a515-bd4564649d96" />

### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**
<img width="666" height="206" alt="image" src="https://github.com/user-attachments/assets/d1086f49-2c8f-485c-9055-6e7633463ffb" />

### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**
<img width="421" height="228" alt="image" src="https://github.com/user-attachments/assets/2c934448-f37a-4a74-9903-ff0a45a2e0e7" />

### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**
<img width="352" height="243" alt="image" src="https://github.com/user-attachments/assets/f01ecaec-96ad-464c-8a2d-8101da799a0e" />

### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**
<img width="511" height="87" alt="image" src="https://github.com/user-attachments/assets/ec14fedc-887c-49ff-8975-3483ab9732d4" />

### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash.
su <username>
```

**Output:**
<img width="532" height="206" alt="image" src="https://github.com/user-attachments/assets/b2c17661-28cf-4a82-999a-6a435ec46371" />

### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**
<img width="628" height="318" alt="image" src="https://github.com/user-attachments/assets/16dabb0d-3420-42e7-9c4c-34a6b96b1c62" />

### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**
<img width="771" height="211" alt="image" src="https://github.com/user-attachments/assets/1f9f9202-6106-4252-a9d9-61ab442f835e" />

### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**
<img width="417" height="347" alt="image" src="https://github.com/user-attachments/assets/6840e568-89a5-4d42-9fde-712272ad39a4" />

### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**
<img width="468" height="357" alt="image" src="https://github.com/user-attachments/assets/d1c80f27-7545-4a6e-a10a-8b9ce094afb4" />

### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**
<img width="798" height="91" alt="image" src="https://github.com/user-attachments/assets/4d13b959-aa0d-4f58-b6c3-e603c8b38e36" />

### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**
<img width="558" height="135" alt="image" src="https://github.com/user-attachments/assets/11dd48e9-597f-449c-8542-156e84cb7f70" />

### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**
<img width="690" height="562" alt="image" src="https://github.com/user-attachments/assets/6c917d7a-74c1-4242-887c-907e3d700e6c" />

### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**
<img width="367" height="112" alt="image" src="https://github.com/user-attachments/assets/e7107fd9-a144-4c8c-8b52-46b41b0d1376" />

### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="470" height="77" alt="image" src="https://github.com/user-attachments/assets/ffce7a7c-3eb9-470a-bfef-8dd051af3c9f" />

### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="338" height="97" alt="image" src="https://github.com/user-attachments/assets/9795f533-ef4b-4934-ad9e-960a7a7153bc" />

### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="567" height="241" alt="image" src="https://github.com/user-attachments/assets/b0aa1340-abcb-4072-bf02-d10beb071a3b" />

### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**
<img width="847" height="391" alt="image" src="https://github.com/user-attachments/assets/e203809b-ad13-4c78-8821-d208862274b3" />

### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**
<img width="575" height="176" alt="image" src="https://github.com/user-attachments/assets/85d9d30e-284b-422e-927b-eda05f78835d" />

### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**
<img width="802" height="85" alt="image" src="https://github.com/user-attachments/assets/ee2902d7-3e8d-4dc6-a73d-4e8439249874" />

### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**
<img width="662" height="310" alt="image" src="https://github.com/user-attachments/assets/adf04cd6-e3d1-4c94-a95d-582ab5a0de5b" />

### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="552" height="376" alt="image" src="https://github.com/user-attachments/assets/7c7e5b04-fbe2-4bee-b051-bfac6b7771f5" />

### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="620" height="340" alt="image" src="https://github.com/user-attachments/assets/1653b91b-5931-4333-9252-df050b080839" />

### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**
<img width="250" height="37" alt="image" src="https://github.com/user-attachments/assets/47bf812e-e7e8-4480-b9ea-62ad958f7fa9" />

### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="253" height="31" alt="image" src="https://github.com/user-attachments/assets/1673ecf5-90f4-4e91-9992-473f35a4c025" />

### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="777" height="220" alt="image" src="https://github.com/user-attachments/assets/8cbe41b4-a65a-46d5-b80b-86d4badb39b0" />


### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash
find <directory> -name <file_name>
```

**Output:**
<img width="438" height="222" alt="image" src="https://github.com/user-attachments/assets/f3aeafa3-4f90-4bd1-b5fa-a2c01dec7e5f" />


## Result
