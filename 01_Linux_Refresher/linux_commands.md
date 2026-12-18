# Essential Linux Commands for NGS Bioinformatics

This reference contains essential Linux commands used throughout the practical sessions of this course.

## 1. Navigating Directories

### Print working directory

```bash
pwd
```
Displays the current working directory.

### List files and directories

```bash
ls
```
Lists the contents of the current directory.

### Change directory

```bash
cd directory_name
```
Moves into the specified directory.

```bash
cd ..
```
Moves one directory level up.

```bash
cd ~
```
Returns to the home directory.

## 2. Creating Directories

### Create a directory

```bash
mkdir directory_name
```
Creates a new directory.

### Create nested directories

```bash
mkdir -p parent_directory/child_directory
```
Creates parent and child directories.

## 3. Working with Files

### Copy a file

```bash
cp source.txt destination.txt
```
Copies a file.

### Move or rename a file

```bash
mv old_name.txt new_name.txt
```
Moves or renames a file.

### Remove a file

```bash
rm filename.txt
```
Removes a file.

## 4. Viewing File Contents

### Display file contents

```bash
cat filename.txt
```
Displays the entire contents of a file.

### View a file page by page

```bash
less filename.txt
```
Allows you to inspect a file page by page. Press `q` to exit.

### Display the first lines

```bash
head filename.txt
```
Displays the first 10 lines by default.

```bash
head -n 4 sample.fastq
```
Displays the first four lines of a FASTQ file, corresponding to one sequencing read record.

## 5. Wildcards

The asterisk `*` matches any sequence of characters.

### List FASTQ files

```bash
ls *.fastq.gz
```
Lists files ending in `.fastq.gz`.

### List files beginning with a specific name

```bash
ls sample*
```
Lists files whose names begin with `sample`.

## 6. Working with Compressed Files

### Extract a .tar.gz archive

```bash
tar -xvzf filename.tar.gz
```
Extracts the contents of a compressed archive.

## 7. Downloading Files

### Download a file using wget

```bash
wget URL
```
Downloads a file from a specified URL.

---

**Note:** These commands provide a quick reference for working with Linux during NGS bioinformatics practical sessions. Practice them in your Linux terminal as you progress through the course.
