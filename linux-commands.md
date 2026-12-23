# Terminal commands

This document lists self-sufficient commands.
Some of them may require additional instalation. This information is noted in their description.
Some of the commands listed here are basic, but on the other hand other ones can be very advanced.  
For some of them literal books were written. I won't try to cover all of those topics here.  
The table of contents makes a note about which commands are considered as such advanced tools.  

() - means the command with args from a tree. Used to minimize repetitions.  
E.g.: cmd -> arg -> subarg -> () --flag - Here () means 'cmd arg subarg'  
and the whole command is: 'cmd arg subarg --flag'

## Tables of Contents

* Table of content:
	* [Commands grouped alphabetically](#Commands-grouped-alphabetically)
	* [Commands grouped by functions](#Commands-grouped-by-functions)
	* [Commands](#Commands)
		* commands documentation

## Commands grouped alphabetically

| Char | Cmds                                                                                                                                |
|------|-------------------------------------------------------------------------------------------------------------------------------------|
| a    | [alsamixer](#alsamixer), [aplay](#aplay), [apropos](#apropos), [apt](#apt), [apt-get](#apt-get), [arecord](#arecord), [arp](#arp), [awk](#awk)           |
| b    | [bridge](#bridge), [busybox](#busybox)                                                                                              |
| c    | [cd](#cd), [chattr](#chattr), [chmod](#chmod), [chown](#chown), [convert](#convert), [cp](#cp), [crontab](#crontab), [cryptsetup](#cryptsetup), [curl](#curl), [cut](#cut) |
| d    | [darktable-cli](#darktable-cli), [date](#date), [dd](#dd), [df](#df), [diff](#diff), [dmesg](#dmesg), [docker](#docker), [dpkg](#dpkg), [du](#du) |
| e    | [echo](#echo), [env](#env), [eval](#eval), [exit](#exit)                                                                            |
| f    | [false](#false), [ffmpeg](#ffmpeg), [find](#find), [fusermount](#fusermount)                                                        |
| g    | [git](#git), [glow](#glow), [grep](#grep)                                                                                           |
| h    | [head](#head)                                                                                                                       |
| i    | [ifconfig](#ifconfig), [ip](#ip)                                                                                                    |
| j    | [john](#john), [journalctl](#journalctl), [jq](#jq)                                                                                 |
| k    | [keepassxc](#keepassxc)                                                                                                             |
| l    | [less](#less), [ln](#ln), [ls](#ls), [lsattr](#lsattr), [lsmod](#lsmod)                                                                                |
| m    | [man](#man), [mkdir](#mkdir), [mktemp](#mktemp), [more](#more), [mount](#mount), [mpv](#mpv), [mv](#mv)                             |
| n    | [nano](#nano), [nc](#nc), [ncdu](#ncdu), [nslookup](#nslookup)                                                                                                |
| o    | [ovs-vsctl](#ovs-vsctl)                                                                                                             |
| p    | [pgrep](#pgrep), [ping](#ping), [pkill](#pkill), [printenv](#printenv), [printf](#printf), [pwd](#pwd), [python3](#python3)         |
| q    | [qpdf](#qpdf)                                                                                                                       |
| r    | [read](#read), [readlink](#readlink), [rg](#rg), [rm](#rm), [rmdir](#rmdir), [route](#route), [rsync](#rsync)                       |
| s    | [screen](#screen), [sed](#sed), [seq](#seq), [set](#set), [sha256sum](#sha256sum), [shopt](#shopt), [sort](#sort), [ss](#ss), [su](#su), [sudo](#sudo), [systemctl](#systemctl) |
| t    | [tail](#tail), [tar](#tar), [tcpdump](#tcpdump), [tee](#tee), [telnet](#telnet), [timeout](#timeout), [touch](#touch), [tmux](#tmux), [tr](#tr), [tree](#tree), [true](#true), [type](#type) |
| u    | [uid](#uid), [umount](#umount), [unzip](#unzip), [useradd](#useradd), [usermod](#usermod)                                                        |
| v    | [veracrypt](#veracrypt), [vi](#vi), [vim](#vim), [virsh](#virsh)                                                                    |
| w    | [watch](#watch), [wc](#wc), [wget](#wget), [which](#which)                                                                          |
| x    | [xargs](#xargs), [xxd](#xxd)                                                                                                        |
| y    | [yes](#yes)                                                                                                                         |
| z    | [zip](#zip)                                                                                                                         |

## Commands grouped by functions

| Category                      | Description                                 | Example commands                                                    |
|-------------------------------|---------------------------------------------|---------------------------------------------------------------------|
| Navigation and inspection     | Where am I, what's here, where is X         | `cd`, `du`, `ls`, `tree`, `pwd`, `find`, `which`                    |
| Viewing file contents         | Reading text-based contenet without editing | `cat`, `less`, `more`, `head`, `tail`                               |
| Creating, modifying, removing | Changing what exists on disk                | `touch`, `mkdir`, `cp`, `mv`, `rm`, `ln`, `mktemp`                  |
| Searching and text processing | Finding or transforming text content        | `grep`, `sed`, `awk`, `sort`, `cut`                                 |
| Permissions and ownership     | Who can access/change what                  | `chmod`, `chown`                                                    |
| Compression and archiving     | Turning one file type into another          | `tar`, `zip`, `gzip`, `7z`                                          |
| Format conversion             | Turning one file type into another          | `ffmpeg`, `img2pdf`                                                 |
| Process and system monitoring | Watching/controlling running processes      | `ps`, `pregp`, `top`, `kill`, `htop`                                |
| Networking                    | ...                                         | `bridge`, `ip`, `nslookup`, `ovs-vsctl`, `ping`, `route`, `tcpdump` |
| Behavior modifiers            | ...                                         | `set`, `shopt`, `export`, `alias`, `unalias`                        |
| Virtual Machines              | KVM, QEMU, Libvirt                          | `virsh`                                                             |
| Disk encryption               | ...                                         | `cryptsetup`, `veracrypt`                                           |
| Users and permissions         | ...                                         | `chmod`, `chown`, `su`, `useradd`                                   |

## Full programs

These are programs that are intended to use outside of terminal with GUI.  
Despite that part of them offers an additional possibility to run in commandline.  
This information is noted.

| Tool         | Description                    | CLI             |
|--------------|--------------------------------|-----------------|
| Audacity     | Semi-advanced audio processing | n/a             |
| Darktable    | Image processing               | `darktable-cli` |
| GIMP         | Image processing               | `gimp -i`       |
| KeePassXC    | Local password vault           | `keepassxc`     |
| Packettracer | Networking simulator           | n/a             |

## Commands

### alsamixer

...

### aplay

...

### apropos

...

### apt

Higher-level package management tool. It can download packages from configured repositories.  
Unlike 'dpkg' it resolves and installs dependencies and can install local '.deb' files.

```
# Install from an external source
sudo apt install screen

# Install a local .deb package
sudo apt install ./package.deb

sudo apt update

sudo apt upgrade

sudo apt autoremove
```

### apt-get

...

### arecord

...

### arp

...

### awk

```
# Print n-th value in a row, where 'n' is a number. Useful to extract data from repetitive rows.
'a b c' | awk '{print $3}'
ll | awk '{print $n}'

# Print only the last value in a line
awk '{print $NF}' filename.txt
echo "awk will only print: THIS" | awk '{print $NF}'
```

AWK special characters

```text
$0 - the whole row
$n - n-th column in a row. N is a placeholder for a number.
NF - number of columns in a row
$NF - the last column in a row
```

### bridge

```bash
bridge link
```

### busybox

```bash
busybox commandname
```

### cd

```bash
# Go to a directory
cd /some/directory/path

# Go one directory above
cd ..

# Go to home directory
cd
cd ~

# Go to root directory

cd /

# Go back to the previous directory, e.g. after you did `cd ~`.
cd -
```

### chattr

...

### chmod

...

### chown

...

### convert

Tool installed with `sudo apt install imagemagick-7.q16`.
Write command `convert` in the terminal and it will give you a hint about a particular actual version.
This command comes from ImageMagick and is used for image manimpulation.
ImageMagick itself comes with a lot more tools.
The same functions can be called from the tool by `magick`.

```bash
# Resize images by a factor example
mkdir factor_70 && ls -1 *[jpg,JPG,png] | xargs -I {} convert {} -quality 70 ./factor_70/{}
```

### cp

Note: cp has no exclusion flag.

```bash
# Simple copy of a file
cp /path/copy/this/file /target/path

# Copy a directory recursively and all its contents to a new destination ('/' doesn't matter)
cp -r /path/to/source_dir /path/to/destination_dir
cp -r /path/to/source_dir/ /path/to/destination_dir
cp -r /path/to/source_dir /path/to/destination_dir/
cp -r /path/to/source_dir/ /path/to/destination_dir/

# Copy only the contents of a directory into an existing destination (with dot)
cp -r /path/to/source_dir/. /path/to/destination_dir/

# Copy while preserving file attributes (permissions, timestamps, ownership)
cp -a /path/to/source_dir /path/to/destination_dir
```

### crontab

Crontab is used to run actions periodically. It uses a special file to store them and  
has a specific syntax for the settings.
Use site like `crontab.guru` to generate random values and see how they translate to specific timing.
Note that the data from this file undergoes an interpretation, so e.g. date '%' sign fails the line
in this form and requires an escape character '\%'.

```text
# Crontab row
* * * * * your_job.sh
minue hour day month weekday
```

```bash
# Edit crontab file
crontab -e

# Print jobs to terminal
crontab -l
```

Log crontab cmd output

```text
* * * * * your_command.sh >> "$HOME/cron.log" 2>&1
```

### cryptsetup

...

### curl

...

### cut

...

### date

```bash
# Date in a format useful for appending to a log name
NOW_DATE=$(date '+%Y%m%d-%H%M%S')
```

### dd

So-called 'disk destroyer'.  
Use with caution!

```text
- Can immediatelly erase data due to writing the command with a typo.
- Zero safety rails.
- No error checking.
```

### df

...

### diff

Check difference between two files. Useful for checking changes in a file as  
with `git diff`.

```text
-y - Side by side comparison
-u - Unified. Changes one by one signed with '-' and '+' in one stream.

--color=always - Color the command output to visually separate old and new content.
--suppress-common-lines - Hide the unchanged lines.
--width=NUMBER - Set the width of the output.
```

```bash
diff file-old file-new
```

### dmesg

...

### docker

Docker is a large tool. Here are some quick commands used for simple actions.  
Advanced docker tasks won't be discussed here.

Docker image - static, read-only blueprint stored on disk  
Docker container - a live, running instance of that image executing in memory

Flags

```text
exec
	-i		- Interactive. Keeps input connected.
	-t		- Gives a terminal (TTY).
	-w /path/dir/   - Specifies a path to start from when logging in a container.
```

Manage containers

```bash
# Create a container from an image
docker run

# List all locally stored docker images
docker images

# List running containers
docker ps

# List running and exited containers
docker ps -a

# Start a stopped container
docker start container-name

# Stop a running container gracefully
docker stop container-name

# Stop/kill a running container immediatelly
docker kill

# Delete a stopped container
docker rm
```

Do actions on a container

```bash
# Open a live, interactive terminal inside a running container
docker exec -it container_name bash

# Open interactive terminal with path specified
docker exec -it -w /data/project/files/ container_name bash

# Copy a file from container (does not support wildcards like *.txt)
docker cp container_name:/file/path/within/container /host/path/target

# Copy a file to container
docker cp /host/path/target container_name:/file/path/within/container

# Execute a command in a container
docker exec container_name sh -c "command"
```

### dpkg

Install from a '.deb' package.  
It installs the package, but does not resolve/download dependencies.  
For easy '.deb' installation with dependency handling, use 'apt' instead.

```
# List all packages and search examples
dpkg -l
dpkg -l > packages.log
dpkg -l | grep some_package_name

# Install
sudo dpkg -i PACKAGE_NAME.deb

# Remove
sudo dpkg -r installed-package-name

# Reconfigure
sudo dpkg-reconfigure PACKAGE_NAME.deb
```

### du

Allows users to analyze and report disk usage.  
Use this for simple checks. For more advanced analysis use 'ncdu' instead  
(requires installation).

```
# Analyze starting from the current directory
du

# Print file and directories size in human-readable format
du -h

# Limit the depth of search
du --max-depth=3

# Print only summarized size
du -s

# Specifying directory to search through
du /dir/to/search/

# Excluding
du --exclude="*.mp4" --exclude="tmp"

# Mixing flags
du -h --max-depth=1 ~/some/directory/ --exclude="system_dir" 2>/dev/null
```

### echo

```text
echo <text>			- simly print the text
	() -n <text>		- don't add newline at the end
```

### env

```bash
# Print names and values of variables in the environment
# For this task, both 'env' and 'printenv' behave identically.
env
```

### eval

...

### exit

Exits shell  
Many tools also use this keyword to exit, e.g. 'ssh'.

```
exit
```

### false

...

### ffmpeg

```bash
# Basic compression of mp4 file to make it smaller (crf 18 Very-HQ, 23 default, 28 smaller file)
ffmpeg -i input.mp4 -vcodec libx264 -crf 28 output.mp4

# Smaller file. More aggressive compression (-preset slow - better compression, slower encoding)
ffmpeg -i input.mp4 -vcodec libx264 -crf 32 -preset slow output.mp4

# Change resolution - scales to 1280px width and keeps the aspect ratio
ffmpeg -i input.mp4 -vf scale=1280:-1 -crf 28 output.mp4

# Limit bitrate
ffmpeg -i input.mp4 -b:v 1000k -b:a 128k output.mp4

# Cut first N (10) seconds (-c copy. No re-encoding, no quality loss. May not be precise):
ffmpeg -ss 10 -i input.mp4 -c copy output.mp4

# Precise cut (reencoding)
ffmpeg -i input.mp4 -ss 10 -c:v libx264 -crf 23 -c:a aac output.mp4

# Cut + compression
ffmpeg -ss 10 -i input.mp4 -vcoded libx264 -crf 28 output.mp4

# Cut a segment
ffmpeg -ss 10 -t 30 -i in.mp4 -c copy out.mp4

# Draw a spectrogram image file for an audio input file
ffmpeg -i input_file.wav -lavfi showspectrumpic=s=1920x1080:legend=1 spectrogram_output.png
```

### find 

Walk through a directory tree, evaluate expression and act on files that match your criteria.

Specify directory

```bash
# Search for this exact name in this directory (dot means this dir) and subdirectories
find . -name passed_name

# Search in the entire system (root directory)
find / -name passed_name

# Search in other specified directory
find ~/.ssh -name passed_name
```

Search by name

```bash
# Filename
# case-sensitive
find . -name "pattern"

# case-insensitive
find . -iname "pattern"
```

Search by object type

```bash
# Search by type - regular file
find . -type f

# Search by type - directory
find . -type d

# Search by type - symbolic link
find . -type l
```

Search by size  
Uses: `c` bytes, `k` kilobytes, `M` megabytes, `G` gigabytes, `-` less than, `+` greater than

```bash
find . -size +100M
find ~/saved_data -size +1G
```

Search by modification time  
Uses: `-mtime` days, `mmin` minutes, `-` for newer than, `+` for older than

```bash
# Less than 7 days ago
find . -mtime -7

# More than 30 minutes ago
find . -mmin +30
```

Search by owner or group

```text
-user username
-group groupname
```

Search by specific permissions

```text
-perm <mode>
-perm 777
-perm /u+x
```

Search depth

```text
-maxdepth <number>
```

Actions

```text
-print
-delete
-exec <command> {} +
-exec <command> {} \;
```

Combining flags

```bash
# AND
find . -type f -name "*config*" -size +10k

# OR
find . -type f \( -name "*.jpg" -o -name "*.png" \)

# NOT
find . -type d ! -name "node_modules"
find . -type f ! -size 0

# Multiple
find /var/log -type f -name "*.log" -size +50M -mtime +30 -exec gzip {} +
```

```
# Search for a name with globbing characters (for more info look at bash scripting doc - globbing)
find . -name *.txt
find . -name [abc]*.txt
find . -name [^x]file.txt
```

### fusermount

...

### git

...

### glow

Pretty-print/interpret and color an MD file inside the terminal window.

```bash
# Output the whole file interpreted in the terminal
glow an_md_file.md

# Open a 'less' command like window with the file interpreted
glow -p an_md_file.md
```

### grep

grep is a tool for searching for a matching string.  
grep - Name comes from an old syntax g/re/p - global/regex/print.  
It supports basic regex by default and extended regex with -E flag.  
The regex characters are additionally explained in details in the regex file  
dedicated to explain it in various tools as the characters can differ.

```text
# Basic regex characters overview - more escaping
a|b a* a\+ a\? a\{n\} a\{n,\} a\{n,k\} \(abc\) [abc] ^line line$ [:classname:]

# Extended regex characters overview - cleaner syntax. Use for more complicated patterns.
a|b a* a+ a? a{n} a{n,} a{n,k} (abc) [abc] ^line line$ [:classname:]

# Disable case sensitivity for regex
-i/--ignore-case
```

```bash
# Simple usage - search for a string
grep string filename

# Search with basic regex OR
grep 'case1|case2|case3'

# Search for a line start with 0: or 6: with extended regex:
grep -E '^(0|6):' file

# Match case insensitive regex
cat log_file_lab1_* | grep -E --ignore-case '^error: '

# Advanced search using classes - basic IP check
grep -E '[[:digit:]]{1,3}\.[[:digit:]]{1,3}\.[[:digit:]]{1,3}\.[[:digit:]]{1,3}' config_file

# Bracked expression with added class - [0-9abc]
grep -E '[[:digit:]abc]'

# Recursive grep
grep -r "phrase" path/to/catalogue

# Except/exclude - search for lines without the following phrase
grep -v phrase

# Count
grep -c phrase file
```

### head

...

### ifconfig

```
# Show interfaces configuration
ifconfig

# OVS bridge command
ifconfig my_bridge up

# Enable port
ifconfig port_name up
```

### ip

Flags

```text
# Pre-flags - ip <pre> option <subopt>
-br				- brief info
-d/--details			- show detailed info
-o/--oneline			- show data one line per object

# The suboption is assumed to be 'show' if not defined. If want to use 'show' it can be ommited.

a/addr/address			- Can anything between the shortest and the longest form.
l/link
	add link <interface> name <interface>.<tag> type vlan id <tag> - Create VLAN subinterface.
	show
		dev <devname>	- Show data for an interface specified by name.
n/neighbor
r/route
	get <ip>		- Show a route from routing table to the specified IP.
rule
tuntap
	add mode tap vport1
```

### john

Password-cracking tool. Requires installation: `sudo apt install john`.

```bash
john --format=crypt --wordlist/usr/share/wordlist/rockyou.txt hash.txt
```

### journalctl

...

### jq

Lightweight library for working with JSON files.

```bash
# Pretty-print the whole JSON file
jq . file.json

# Sorted-read first level keys from a JSON file. Output list [,,]
jq 'keys' file.json

# Unsorted-read first level keys from a JSON file. Output list [,,]
jq 'keys_unsorted' file.json

# Read first level keys from a JSON file. Raw output one per line.
# -r makes it remove "" around keys names. Second difference is keys vs keys[]
jq -r 'keys[]' file.json

# Read data for a first level key. Names with special characters need to be quoted
jq '."vms-kvm-t0"' test_suites.json

# Output data for multiple levels deep
jq '."vms-kvm-t0".vlan.cases' test_suites.json
```

### keepassxc

...

### less

```text
less -R	- Print text with ASCII control characters interpreted (e.g. color).
```

### ln

Symbolic link (-s)
It just points to the original directory without copying.
Modifying here, modifies in the original directory.
Deleting the link does not delete the original directory.
If the original directory is moved, then link stops working.

```bash
ln -s /path/to/original /path/to/shortcut
```

### ls

Flags

```
-1
-a
-h
-l
-A
-F		- Adds additional character to each name that indicates the type, e.g. directory/ script.sh*
-L
```

Usage - flags can be connected

```
ls -alhF

# In the current directory show only files (not directories)
ls -ap | grep -v /
```

It is common to add aliases for various ls modes in the configuration file - here ~/.bashrc
Example aliases

```
alias ll='ls -alh'
alias lla='ls -lA'
```

### lsattr

...

### lsmod

Show the status of modules in the Linux Kernel.

### man

```bash
# Show a manual of another command
man command_name
```

### mkdir

```
# Create a directory - will fail if creating in nested directories that don't exist
mkdir /home/user/dir1

# Create nested directories if they don't exist - creates sub3 but also sub2 and sub1 if they aren't there
mkdir -p /home/user/dir1/sub1/sub2/sub3
```

### mktemp

```bash
# Create a temporary file in /tmp/
mktemp

# Create a temporary directory in /tmp/
mktemp -d
```

### more
Older version of 'less'. No option for going back. Use 'less' instead.

### mount

...

### mpv

...

### mv

...

### ncdu

An intuitive tool used for analyzing used space. Requries installation.  
For simple checks 'du' command can be used.

```
# Simple execution - opens a terminal TUI (text-based user interface)
ncdu
```

### netstat

...

### nmcli

...

### nslookup

Sends requests to a DNS server. Find IP for name or name for IP.

```bash
# IP for name
nslookup www.site-name.com

# Name for IP
nslookup 57.146.111.1
```

### ovs-vsctl

Virtual switching.

```bash
# Add a new OVS bridge
ovs-vsctl add-br mybridge

# Show configured virtual switches
ovs-vsctl show

# Delete a bridge
ovs-vsctl del-br mybridge

# Add eth0 to bridge
ovs-vsctl add-port mybridge eth0
```

### pgrep

Return the PID of a process requested by name.

```
# Simple request that will search for a partial match: process_name1 and process_name2 are a match
pgrep process_name

# Searching for an exact match
pgrep -x process_name

# Kill process by name. It will return an error if proc not found. Use pkill instead.
kill -9 $(pgrep -x process_name)
```

### ping

Ping command is available on different OS's, but its flags will vary in behavior.

```bash
# Simple ping
ping 192.168.15.15

# Ping from specified interface <interface> <target>
ping -I Ethernet112 10.0.0.57

# Ping from specified IP <source> <target>
ping -I 10.0.0.55 10.0.0.57
```

### pkill

```
# Kill a process by name
pkill -9 -x process_name
```

### printenv

Print all Linux variables used in the OS.
For this task, both 'env' and 'printenv' behave identically.

```text
Example output:

USER=user
COLORFGBG=10;0
SHLVL=2
XDG_SESSION_ID=3
...
```

### printf

...

### pwd

Show the current location path. Can be used to confirm a location or put the output  
into a script.

```bash
# Output e.g.: /home/user/program/subdir/
pwd
```

### python3

...

### qpdf

PDF file manipulation. Requires installation.

```bash
# Page count
qpdf --show-npages file.pdf

# Full metadata + structure check
qpdf --check file.pdf

# Show file info
qpdf --show-encryption file.pdf

# Extract pages
qpdf input.pdf --pages input.pdf 3-5  # range
qpdf input.pdf --pages input.pdf 3 5 10  # specific
qpdf input.pdf --pages input.pdf 5 1 9 3  # reorder

# Merge/split
qpdf --empty --pages a.pdf b.pdf c.pdf -- output.pdf
qpdf --linearize input.pdf output.pdf  # requires additional anlaysis

# Encryption/decryption
qpdf --password=PASS --decrypt input.pdf output.df
qpdf --encrypt userpass ownerpass 256 --input.pdf output.pdf  # user, owner, key-length
qpdf --stream-data=compress input.pdf output.pdf
qpdf --object-streams=generate --compress-streams=y input.pdf output.pdf

# Page manipulation
qpdf input.pdf --rotate=+90:2-5 -- output.pdf
```

### read

This command is a Bash builtin and is also explained in my other document for Bash scripting.

```bash
# Stops to read user input and assign it to the specified variable
read VARIABLE
echo $VARIABLE

# Show prompt for user input
read -p "Write your name: " $USERNAME
echo $USERNAME
```

### readlink

Resolve path

```bash
readlink -f ~
readlink -f symbolic_link
```

### rg

...

### rm

```bash
# Remove a file
rm a_file

# Remove a directory recursively (no automatic yes for conflicts)
rm -r dir_and_subdirs

# Remove a directory recursively with automatic yes to all conflicts (carefully)
yes | rm -r dir_and_subdirs
```

### route

```
route -n
```

### rsync

Synchronize a directory to a specified target one. Good for backup.  
Faster than scp because it can ommit files that are already there.  
Always start with the `--dry-run` flag. If the content is confirmed to be valid,  
then remove this flag.

```text
# Flags
() --delete	- this flag ensures that it is the exact copy. Removes things also from backup.
() --dry-run	- won't copy files. The files to be copied will be listed.
() --exclude	- exclude the provided path from the rsync operation
() -a		- Archive mode. It enables multiple flags (if don't care about ownership, just use -r): -rlptgoD
() -v		- verbose
() -P		- progress + resume support
() -r		- recursive, enter directories and copy their content
() -l		- preserve symbolic links
() -p		- preserve permissions
() -t		- preserve modification times
() -g		- preserve group
() -o		- preserve owner
() -D		- preserve device and special files
```

```bash
# Simple source target rsyncing. Without '/' at the end of source path it will copy with the directory itself.
# If the '/' is already in the variable, it does not need to be added.
rsync -av "$SOURCE_PATH" "$TARGET_PATH"
rsync -av "$SOURCE_PATH/" "$TARGET_PATH"

# Excluding multiple directories/files
rsync -av --exclude=".ssh" --exclude=".git" "$SOUCE_PATH/" "$TARGET_PATH"

# Example execution - from local to external
rsync -av --exclude=".ssh" --exclude=".git"

# Example execution - from external to local:
rsync -avP --dry-run --exclude=".ssh" user@192.168.10.10:~/ /home/local-user/backup/
```

### screen

```bash
sudo screen /dev/ttyUSB0 115200
```

### sed

(Stream EDitor)  
Stream editor for filtering and transforming text. Very powerful CLI tool  
for text processing.

### set

```
set -euo pipefail
```

### seq

Flags

```text
-s "<sep>" / --separator=<sep>			- Define a separator. Default is '\n'.
-w/--equal-width				- Fill the numbers with leading zeros. Takes no arg.
-f "<format>" /--format=<format>		- Define the format in which numbers will be presented.
						  Includes: "%a", "%e", "%f", "%g", "%A", "%E", "%F", "%G"
```

Example usage

```bash
# inclusive sequence: <1:num>
seq 100

# inclusive sequence: <num1:num2>
seq 5 10

# inclusive sequence with step: <num1:step:num2>
seq 1.5 -0.5 -15.3
```

### sha256sum

...

### shopt

Syntax

```bash
# Check current options settings
shopt

# Check one option settings
shopt option_name

# Set an option
shopt -s option_name

# Unset an option
shopt -u option_name
```

Options

```text
autocd - ...
cdspell - ...
extglob - Enables 5 extended pattern operators giving glob patterns more power. Default - off.
	?(pattern) - zero or one
	*(pattern) - zero or more
	+(pattern) - one or more
	@(pattern) - exactly one occurence
	!(pattern) - Anything except the pattern
nocaseglob - Enable case-insensitive matching with globbing
nullglob - ...
globstar - Allow double start recursive search **
```

### sort

Sort input data passed with pipe `|` or after from a file.
```bash
# Just sort
sort

# Sort and output unique
sort -u

# Randomize
sort --random-sort
```

### ss

...


### su

...

### systemctl

```bash
systemctl is-system-running
systemctl list-units
systemctl list-units --failed
systemctl --failed
```

### tail

```bash
tail -n <NUM> A_FILE
tail -<NUM> A_FILE
```

### tar

Flags

```text
-c				- Create a new archive.
-x				- Unpack files from archive.
-z				- Pack/Unpack zip/unzip gzip compression.
-f				- Specfiy filename.
```

Usage example
```
# Pack tar pointing to a directory
tar -czvf new_archive_name.tar.gz /directory/to/tar/

# Unpack tar
tar -xzf file.tar.gz
```

### tcpdump

Analyze the TCP traffic on specified interfaces.

Flags

```text
-e			- Show Ethernet frame header
-i			- Specify interface
-n			- Don't resolve IP addresses to host names
-nn			- Additional to 'n'. Don't resolve port numbers to service names
```

Usage

```bash
# Cmd: sudo tcpdump -i <interface> ... -i <interfaceN> 'prot1 or prot2 ...'

# Listen for data on eth0 Ethernet network interface
sudo tcpdump -i eth0

# Listen for data on eth0 Ethernet network interface. Filter only defined protocol, e.g. arp
sudo tcpdump -i eth0 protocol

# Listen for data on a few interfaces.
sudo tcpdump -i eth0 -i eth1 -i eth2

# Listen for data on all interfaces
sudo tcpdump -i any

# Listen for data on eth0 Ethernet network interface. Filter for specified protocols, e.g. 'arp and icmp'
sudo tcpdump -i eth0 'prot1 or prot2'

# Don't resolve IP addresses to host names (-n)
sudo tcpdump -i eth0 -n prot1

# Additionally don't resolve port numbers to service names (-nn)
sudo tcpdump -i eth0 -nn prot1
```

### tee

Redirect the stdout output to both stdout and a log file.

```bash
# Basic command
./setup-configuration.sh | tee configuration.log

# Append instead of overwriting
./script.sh | tee -a logfile.log

# Move both stdout and stderr. Different streams buffering may make messages out of order.
./script.sh 2>&1 | tee logfile.log
```

### telnet

Legacy unencrypted TCP/IP client-server protocol. Default port - 23. SSH replaces Telnet in newer setups.

```bash
# Basic conneciton syntax
telnet $SERVER_IP $TELNET_PORT

# To exit: 'Ctrl+]' and then type 'quit' and click 'Enter'.
```

### timeout

...

### touch

...

### tmux

A terminal that allows detaching, logging out and logging in later without the job being interrupted.  
It is a server-client program that manages pseudo-terminals.  
The server is independent from the client. If e.g. your SSH connection drops even while connected to tmux,  
only the client goes away. When you reattach, a new client connects to the same server.

```bash
# Set up a new tmux session
tmux new -s myprocess

# Deattach
# Through shortcuts: Ctrl+B, then D.
# If session created by just 'tmux' a default name will be created.

# Log back in
tmux attach -t myprocess

# List active tmux
tmux ls
tmux list-windows -a
```

### tr

```bash
# Change type of quotes from '' to ""
tr "'" '"' < input.file > output.file

# Change type of quotes with piping
cat input.file | tr "'" '"'
```

### traceroute

...

### tree

```text
()			- Show the directory tree starting from the current one.
() -L <n>		- Specify how deep should the tree go.
() ./start/dir		- Show the directory tree starting from the specified one.
```

### true

...

### type

Get info about the command type. An easy check if a command is a shell built in, alias or an external command.  
With this command we can check which ones actually come directly from Bash.

```bash
# outputs: cd is a shell builtin
type cd

# outputs: ls is aliased to 'ls -L --color=auto'
type ls

# outputs: traceroute is /usr/bin/traceroute
type traceroute

# outputs: my_function is a function (followed by function body)
type my_function
```

### umount

...

### unzip

Use zip/unzip to create/extract a zip file.

```bash
# Unpack a zip file
unzip filename.zip
```

### useradd

...

### usermod

Manage user groups

```bash
# Add user to a group
sudo usermod -aG groupname username

# Add user to multiple groups at once
sudo usermod -aG group1,group2 username

# Check if user was added to a group. May require relog/reconnect to apply.
cat /etc/group | grep groupname
```

### veracrypt

Official documentation: [Veracrypt command line usage for Linux and macOS](https://veracrypt.io/en/Command%20Line%20Usage%20for%20Unix.html)

Requires installation from a .deb package.

```
```

### vi

Original text editor. A predecesor of vim.

```text
:w - write
:wq - write and quit
:!q - discard and quit
:%s/searched-string/substitute-string/g  - %s for all lines, g - all occurrences in a line
```

```text
# Search :%s//
\v - "very magic" modifier
```

### vim

Improved version of vi with much more options.

### virsh

Virtual machines management. It is a CLI built to interact with libvirt.

```bash
# List VMs
virsh list --all

# Inspect general VM info
virsh dominfo vm_name

# CPU info
virsh nodeinfo


virsh net-list --all
virsh domblklist vm_name
virsh domiflist vm_name
virsh dumpxml vm_name
virsh net-dhcp-leases network_name
```

### watch

Run a command in specified intervals

```bash
# Check if a log file increases in size
watch -n 1 'cat log_file.log | wc -l'

# Analyze the fresh data from a log
watch -n 5 'tail -n 10 log_file.log'

# Analyze the number of files in a directory (** with globstar on)
watch -n 10 'ls -1 **/* | wc -l'
watch -n 10 'find . -type f | wc -l'
```

### wc

Word-count

Flags

```text
-c <file>		- Characters
-w <file>		- Words
-l <file>		- Lines
```

Usage

```bash
# Check number of lines in a file a_file.txt
cat a_file.txt | wc -l
```

### wget

...

### which

...

### xargs

Run a command on multiple inputs passed separately.  
Pass methods:

```text
| - pipe
< - redirection
-a/--arg-file - flag
```

Usage examples:

```bash
# Specify a placeholder for an argument with -I
cat list-of-vars.txt | xargs -I {} echo "prefix" {} "suffix"

# Pass multiple commands to one xargs
ls -1 directory | xargs -I {} bash -c "cd {}; ./do_something.sh; cd .."
```

### xxd

...

### yes

...

### zip

Use zip/unzip to create/extract a zip file.

