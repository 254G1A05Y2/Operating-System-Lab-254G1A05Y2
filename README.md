# Operating-System-Lab-254G1A05Y2
It is an operating system lab
<<<<<<< HEAD
# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](WEEK-1/EXP-1A/images/date.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](WEEK-1/EXP-1A/images/date%d.png)

```bash
# 3. Display time only
date +%T
```

# Output:
![Time](WEEK-1/EXP-1A/images/date%t.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](WEEK-1/EXP-1A/images/date%y.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](WEEK-1/EXP-1A/images/date%h.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](WEEK-1/EXP-1A/images/cal.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Calendar](WEEK-1/EXP-1A/images/calyear.png)

```bash
# 8. Display calendar of a specific month and year
cal jan 2027
```

# Output:
![Month Calendar](WEEK-1/EXP-1A/images/calmonth.png)

```bash
# 9. Display all logged-in users
who
```

# Output:
![Who](WEEK-1/EXP-1A/images/who.png)

```bash
# 10. Display current user details
who am i
```

# Output:
![Who Am I](WEEK-1/EXP-1A/images/whoami.png)

```bash
# 11. Display terminal name
tty
```
# Output:
![TTY](WEEK-1/EXP-1A/images/tty.png)

```bash
# 12. Display operating system
uname
```

# Output:
![Uname](WEEK-1/EXP-1A/images/uname.png)

```bash
# 13. Display kernel version
uname -r
```

# Output:
![Kernel Version](WEEK-1/EXP-1A/images/uname-r.png)

```bash
# 14. Display node name
uname -n
```

# Output:
![Node Name](WEEK-1/EXP-1A/images/uname-n.png)

```bash
# 15. Display given text
echo "Hello World"
```

# Output:
![Echo](WEEK-1/EXP-1A/images/echo.png)

```bash
# 16. Display home directory
echo $HOME
```

# Output:
![Home](WEEK-1/EXP-1A/images/echo$.png)

```bash
# 17. Basic calculator
bc
```

# Output:
![Calculator](WEEK-1/EXP-1A/images/bc.png)

```bash
# 18. Print a file
lp file1
```

# Output:
![LP](WEEK-1/EXP-1A/images/lp.png)

```bash
# 19. Display manual of a command
man ls
```

# Output:
![Manual](WEEK-1/EXP-1A/images/man.png)

```bash
# 20. Display command history
history
```

# Output:
![History](WEEK-1/EXP-1A/images/history.png)

```bash
# 21. Exit
exit
```

# Output:
![Exit](WEEK-1/EXP-1A/images/exit.png)
```

## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd
```

# Output:
![PWD](WEEK-1/EXP-1A/images/pwd.png)

```bash
# 23. Create a directory
mkdir dir
```

# Output:
![Mkdir](WEEK-1/EXP-1A/images/mkdir1.png)

```bash
# 24. Create multiple directories
mkdir dir1 dir2
```

# Output:
![Multiple Directories](WEEK-1/EXP-1A/images/mkdir2.png)

```bash
# 25. Change directory
cd subdir
```

# Output:
![CD](WEEK-1/EXP-1A/images/subdir.png)

```bash
# 26. Switch to home directory
cd
```

# Output:
![Home Directory](WEEK-1/EXP-1A/images/cd.png)

```bash
# 27. Switch to root directory
cd /
```

# Output:
![Root Directory](WEEK-1/EXP-1A/images/cd-slash.png)

```bash
# 28. Move to parent directory
cd ..
```

# Output:
![Parent Directory](WEEK-1/EXP-1A/images/cd(..).png)

```bash
# 29. Remove empty directory
rmdir subdir
```

# Output:
![Rmdir](WEEK-1/EXP-1A/images/rmdir.png)
```
## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1
```

# Output:
![Create File](WEEK-1/EXP-1A/images/cat-1.png)

```bash
# 31. Display file contents
cat file1
```

# Output:
![Display File](WEEK-1/EXP-1A/images/cat-2.png)

```bash
# 32. Append contents to a file
cat >> file1
```

# Output:
![Append File](WEEK-1/EXP-1A/images/cat-3.png)

```bash
# 33. Copy a file
cp file1 file2
```
# output:
![copy](WEEK-1/EXP-1A/images/src.png)
```bash
# 34. Copy with confirmation
cp -i file1 file2
```
![copy-1](WEEK-1/EXP-1A/images/cp-i.png)

```bash
# 35. Copy directory recursively
cp -r dir1 dir2
```
![copy-2](WEEK-1/EXP-1A/images/cp-r.png)
```bash
# 36. Rename a file
mv file1 file2
```
![old](WEEK-1/EXP-1A/images/oldnew.png)
```bash
# 37. Move multiple files to a directory
mv f1 f2 f3 dir
```
![move](WEEK-1/EXP-1A/images/mv.png)

```bash
# 38. Remove a file
rm file1
```
![Remove](WEEK-1/EXP-1A/images/rm-1.png)
```bash
# 39. Remove all non-hidden files
rm *
```
![Remove](WEEK-1/EXP-1A/images/rm-2.png)
```bash
# 40. Remove files and directories recursively
rm -r *
```
![Remove](WEEK-1/EXP-1A/images/rm-3.png)

```bash
# 41. List files and directories
ls
```
![list](WEEK-1/EXP-1A/images/ls-1.png)

```bash
# 42. Check a file or directory
ls file1
```
![list](WEEK-1/EXP-1A/images/ls-2.png)

```bash
# 43. List files matching a pattern
ls name*
```
![list](WEEK-1/EXP-1A/images/ls-3.png)

```bash
# 44. List hidden files
ls -a
```
![list](WEEK-1/EXP-1A/images/ls-4.png)

```bash
# 45. List directory contents in columns
ls -x dir
```
![list](WEEK-1/EXP-1A/images/ls-5.png)
```bash
# 46. Recursive listing
ls -R
```
![list](WEEK-1/EXP-1A/images/ls-6.png)

```bash
# 47. Long listing
ls -l
```
![list](WEEK-1/EXP-1A/images/ls-7.png)
```bash
# 48. Compare two files
cmp file1 file2
```
![Compare](WEEK-1/EXP-1A/images/cmp.png)
```bash
# 49. Count lines, words and bytes
wc file1
```
```bash
# 50. Change file permissions
chmod 740 file1
```
# Output:
![All File](WEEK-1/EXP-1A/images/chmod-2.png)

## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.
=======
>>>>>>> 866e34c (Experiment-1a completed)
