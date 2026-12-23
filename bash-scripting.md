# Bash scripting

Contains notes on bash: syntax, constructs, behaviors. Not standalone commands  
you'd run interactively.

**Belongs here**: variables & parameter expansion (`$1`, `$@`, `$#`, `$?`),  
conditionals (`[[ ]]`, `[ ]`), arithmetic, loops, functions, arrays, anything  
about how bash *executes* code.

**Does NOT belong here:** standalone commands you'd type to do something  
(`grep`, `find`, `ffmpeg`, `ls`) - those go into `TERMINAL_COMMANDS.md`.  
Builtin commands can be mentioned.

## Table of Contents
* [Bash expansion order](#Bash-expansion-order)
* [Comments](#Comments)
* [Expansion and word processing](#Expansion-and-word-processing)
	* [Globbing](#Globbing)
	* [Expanding](#Expanding)
	* [Brace expansion](#Brace-expansion)
	* [Quoting and word splitting](#Quoting-and-word-splitting)
	* [ANSI-C quoting](#ANSI-C-quoting)
	* [Process substitution](#Process-substitution)
	* [Command substitution](#Command-substitution)
* [Variables and data structures](#Variables-and-data-structures)
	* [Variables](#Variables)
	* [Special Variables](#Special-variables)
	* [Arrays](#Arrays)
	* [Associative arrays](#Associative-arrays)
* [Arithmetic and expressions](#Arithmetic-and-expression)
	* [Arithmetic expression operators](#Arithmetic-expression-operators)
	* [Arithmetic evaluation vs. arithmetic expansion](#Arithmetic-evaluation-vs-arithmetic-expansion)
	* [Comparison operators](#Comparison-operators)
	* [Test command](#Test-command)
	* [Extended test command](#Extended-test-command)
* [Control flow](#Control-flow)
	* [Conditionals](#Conditionals)
		* [if-elif-else-fi](#if-elif-else-fi)
		* [if-elif-else-fi oneliners](#if-elif-else-fi-oneliners)
		* [case-esac](#case-esac)
	* [Loops](#Loops)
		* [for](#for)
		* [while](#while)
	* [Exit status](#Exit-status)
	* [Get an argument](#Get-an-argument)
	* [Check number of arguments](#Check-number-of-arguments)
* [Command execution and composition](#Command-execution-and-composition)
	* [Brace command group](#Brace-command-group)
	* [Subshell](#Subshell)
	* [Sourcing](#Sourcing)
	* [Connectors](#Connectors)
	* [Piping](#Piping)
	* [Redirection](#Redirection)
	* [Heredoc](#Heredoc)
* [Functions](#Functions)
* [Bash builtins](#Bash-builtins)
	* [Input output](#Input-output)
		* [echo](#echo)
		* [mapfile](#mapfile)
		* [printf](#printf)
		* [read](#read)
	* [Functions and parameters](#Functions-and-parameters)
		* [caller](#caller)
		* [getopts](#getopts)
		* [local](#local)
		* [return](#return)
		* [shift](#shift)
	* [Variables and environment](#Variables-and-environment)
		* [declare](#declare)
		* [export](#export)
		* [let](#let)
		* [readonly](#readonly)
		* [typeset](#typeset)
		* [unset](#unset)
	* [Script control](#Script-control)
		* [break](#break)
		* [continue](#continue)
		* [exit](#exit)
		* [false](#false)
		* [test](#test)
		* [true](#true)
	* [Shell control](#Shell-control)
		* [:](#:)
		* [.](#.)
		* [builtin](#builtin)
		* [command](#command)
		* [enable](#enable)
		* [eval](#eval)
		* [exec](#exec)
		* [hash](#hash)
		* [set](#set)
		* [shopt](#shopt)
		* [source](#source)
		* [type](#type)
	* [Directory navigation](#Directory-navigation)
		* [cd](#cd)
		* [dirs](#dirs)
		* [popd](#popd)
		* [pushd](#pushd)
		* [pwd](#pwd)
	* [Job control](#Job-control)
		* [bg](#bg)
		* [disown](#disown)
		* [fg](#fg)
		* [jobs](#jobs)
		* [kill](#kill)
		* [suspend](#suspend)
		* [trap](#trap)
		* [wait](#wait)
	* [Command history and aliases](#Command-history-and-aliases)
		* [alias](#alias)
		* [fc](#fc)
		* [history](#history)
		* [unalias](#unalias)
	* [Command completion](#Command-completion)
		* [bind](#bind)
		* [compgen](#compgen)
		* [complete](#complete)
		* [compopt](#compopt)
	* [Other builtins](#Other-builtins)
		* [help](#help)
		* [logout](#logout)
		* [times](#times)
		* [ulimit](#ulimit)
		* [umask](#umask)
* [Scripting](#Scripting)
	* [shebang](#shebang)
	* [execution permission](#execution-permission)
* [Best practices](#Best-practices)
* [Patterns and code examples](#Patterns-and-code-examples)

## Bash and environment

Bash is a process - a running program with its own internal state:
- shell variables
- functions
- aliases
- history
- options
- etc.
All that lives in Bash internal memory and is invisible for other processes.

The environment is the OS-level data structure attached to every process.
It is a flat table of KEY=VALUE pairs that the kernel passes to a new program.
It has nothing to do with Bash specifically - C programs, daemons, kernel itself have one.
They can be inspected with `printenv` and internal Bash variables won't show in this
command's output.

Exported value will be removed when the process that created it stops or when it is `unset`.

## Bash expansion order

This is advanced for the first paragraph, but it's crucial for the following ones.  
Bash has an order of doing things. Some syntax may not work the intended way because  
of that.

For example:

```bash
# Wrong order
X=5
Y=50
echo {"$X".."$Y"}

# Correct order
echo $(seq $X $Y)
```

This won't work because brace expansion `{}` has precedence over parameter expansion `$X`, `$Y`.  
Because of that the output will be first `{$X..$Y}` which is not a valid range.  
Then the variables will be expanded to `{5..50}`. The output will be `{5..50}`.  
For it to work, the variables would need to be first changed to numbers and then the  
brace expansion.

The order:

```text
| Priority | Name | Action |
|---|---|---|
| 1 | Brace expansion | {1..5} |
| 2 | Tilde expansion | ~ |
| 3 | Parameter expansion | $X, ${X} |
| 4 | Command substitution | $(cmd), `cmd` |
| 5 | Arithmetic expansion | $((...)) |
| 6 | Word splitting | splitting $X into words |
| 7 | Filename expansion | *, ?, [...] |
| 8 | Quote removal | " ' \ |
```

Note: This is the general expansion order, but some contexts block or alter some expansions.  
For example, quoting prevents word splitting and filename expansion, while contexts  
such as `[[...]]`, `((...))`, assignments have their own special parsing rules.

[↑ Back to TOC](#Table-of-Contents)

## Comments

Everything after `#` is ignored. It can be added at the end of a running command.  
It starts a comment when it appears where a new word could begin.  
It won't start a comment in the middle of a word like in `echo abc#def` or `echo -# not a comment`.

```
# Prints 1 2 3:
echo 1 2 3 # 4 5 6

# A comment line:
# this wont do anything
```

[↑ Back to TOC](#Table-of-Contents)

## Expansion and word processing

### Globbing

Examples based on ls command.  
This happens at the shell parsing stage, not inside the command.  
When `echo *.md` is written, bash finds what matches it and rewrites the command.


Matches any number of characters `*`

```bash
ls *
ls *.md
```

Matches one character '?'

```bash
ls file?.txt
cat ./fan-temp-no-??/temp.log
```

Matches any character from set `[]`

```bash
ls file[123].txt
```

Matches any character not from set `[^]`

```bash
ls file[!123].txt
ls file[^123].txt
```

Matches characters from a range

```text
[0-9]
[a-z]
[A-Z]
[3-6]
[D-H]
# Combine
[1-5f-ja-c8-9]
```

Quotes disable globbing
```bash
ls *.txt
ls "*.txt"  # disabled
```

Match recursively '**'

```bash
# Searches in all nested directories there (may require globstar setting - see shopt)
ls /some/dir/**/*.txt
```

Use globbing characters as normal ones `\` - escape character

```bash
# Search for: file?.txt, not using the '?' special character
ls file\?.txt
```

[↑ Back to TOC](#Table-of-Contents)

### Expanding
...


[↑ Back to TOC](#Table-of-Contents)

### Brace expansion

Provides various ways to expand a range into values.
Don't use spaces inside the brackets, or it will not work correctly!

```bash
# echo {n..k} includes both <n:k> with step 1
echo {1..10}

# echo {n..k} where n > k
echo {10..1}

# echo {n..k..s} includes both <n:k> with step s
echo {1..10..2}

# echo {n..k..s} where n > k
echo {10..1..2}

# echo {n..k} where the range is in characters
echo {a..f}

# echo range of characters with a step
echo {a..h..2}

# expand predefined values
# NOTE: No spaces between characters!
# Spaces will determine delimiters between files names.
touch file_{100,200,300}

# nesting expansion
echo a{s{1,2,3},g{1,2,3}}  # out: as1 as2 as3 ag1 ag2 ag3

# cartesian combination
echo s{1,2}{3,4}  # out: s13 s14 s23 s24

# usage examples
mkdir dir{1..10}
echo dir{1..10}
```

[↑ Back to TOC](#Table-of-Contents)

### Quoting and word splitting

Unquoted - full expansion + word-splitting + globbing

```bash
echo a b c  # 3 separate characters.
```

Single quotes - no expansion at all. Preserving literal value of each character.  
`$VAR` stays as text. Can't put `'` inside also with esc character `\`.

```bash
echo '$VAR'
echo 'echo $(cat a_file.txt) >> b_file.txt' >> some_script.sh  # Puts cmd in script
echo 'a b c'  # One string. No word splitting
```

Double quotes - variables and commands expand. Globbing, word splitting suppressed.

```bash
echo "$VAR"  # Prints value
echo "\""  # Escape characters work - output (")
echo "$(cmd)"  # Expands command
echo "a b c"  # One string. No word splitting
```

Word-splitting

```bash
./print_first_arg.sh a b c  # 'a'
./print_first_arg.sh 'a b' c  # 'a b'
./print_first_arg.sh "a b" c  # 'a b'
```

Using quotes may give different results:

```bash
./script.sh "a b c"  # one argument
./script.sh 1 'a b'  # two arguments
./script.sh $(cat a_file)  # 14 args
./script.sh "$(cat a_file)"  # 5 args
./script.sh '$(cat a file)'  # 1 arg (not expanded)
```

[↑ Back to TOC](#Table-of-Contents)

### ANSI-C quoting

Syntax

```bash
$'...'
```

Covers special characters

```bash
# Newline
\n

# Tab
\t

# Backslash
\\

# Single quote
\'

# Hexadecimal character
\xHH

# Unicode character
\uHHHH
```

[↑ Back to TOC](#Table-of-Contents)

### Process substitution

```bash
diff <(sort a.txt) <(sort b.txt)
cat <(echo hello)

echo hello > >(cat)
tee >(gzip > a.gz) >(gzip > b.gz) < input.txt >/dev/null
```

[↑ Back to TOC](#Table-of-Contents)

### Command substitution

Run a command and substitute its output into the surrounding command line as text.  
It is important that this will pass the text, not the exit code e.g. to if statement.

```bash
# Print output from a command/pipe/etc.
echo $(ls *.txt | grep Sample_*)
SOME_VAR=$(python3 -c "print('ABCD1234')")
```

[↑ Back to TOC](#Table-of-Contents)

## Variables and data structures

### Variables

Variables are used to store value. They are assigned simply with equal sign, but no spaces inbetween.  
The name may contain characters from the range `[a-zA-Z0-9_]`, but the name can't start from a number.  
It makes it `[a-zA-Z_][a-zA-Z0-9_]*` in regex.

```bash
# Simple assignment
VARIABLE=VALUE
```

Termination characters  
All these characters will end the assignment

```text
unquoted-space tab newline
; | &
&& ||
< >
( )
```

# Example: Value terminated with unquoted space. B will return an error separately from the assignment.
VARIABLE=A B C D
VARIABLE=A;ls

# Value not terminated by quoted space
VARIABLE="A B C"
```

Variable calling

```bash
# OK
echo $VAR
echo $VAR;
echo $VAR $VAR2

# Not ok - name followed by a valid variable name character [a-zA-Z0-9_] will be interpreted as one var
echo $VAR-
echo $VAR0comment

# Using curly brackets to specify the range of a variable name - can be followed by all characters
echo ${VAR}abc
echo ${VAR}0123
```

Lower/upper-case

```bash
VAR="AaBcCc123"

echo ${VAR}  # AaBcCc123

# Lowercase
echo ${VAR,,}  # aabbcc123

# Uppercase
echo ${VAR^^}  # AABBCC123

# Lowercase first character
echo ${VAR,}  # aaBcCc123

# Uppercase first character
echo ${VAR^}  # AaBbCc123

# All caps
echo ${VAR^^}  # AABBCC123

# Pattern matching
echo ${VAR,,[AEIOU]}
echo ${VAR^^[a-z]}

VAR="abc bcd abc acd"
echo ${VAR^^[ab]}  # ABc Bcd ABc Acd
```

Prefix/suffix

```bash
# Remove prefix
${VAR#pattern}
${VAR##pattern}

# Remove suffix
${VAR%pattern}
${VAR%%pattern}
```

Get part of a string

```bash
echo ${VAR:start}
echo ${VAR:start:length}
```

Get var length

```bash
echo ${#VAR}
```

Search and replace

```bash
# Replace first match
${VAR/pattern/replacement}

# Replace all matches
${VAR//pattern/replacement}

# Anchored: only at start
${VAR/#pattern/replacement}

# Anchored: only at end
${VAR/%pattern/replacement}

# If you omit the replacement, it deletes the match
${VAR//o/}
```

Default values

```bash
# Use default if VAR unset or empty
echo ${VAR:-default}

# Use default only if VAR unset. Doesn't match on empty
echo ${VAR-default}

# If VAR unset or empty, assign default to VAR and return it
echo ${VAR:=default}

# If VAR is unset, assign default to VAR and return it. Doesn't match on empty
echo ${VAR=default}

# If VAR is unset or empty, print error to stderr and cause a non-interactive Bash shell to exit with !=0 status
echo ${VAR:?error}

# If VAR is set and non-empty, return the value
echo ${VAR:+something}
```

Indirect parameter expansion

"${!...}" syntax

```bash
# Indirect expansion
a="value"
reference="a"

echo $reference  # "a"
echo ${!reference}  # "value"

# Array keys
declare -A d=( [first]=1 [second]=2 )

echo ${d[@]}  # "1 2"
echo ${!d[@]}  # "first second"
echo ${!d[*]}  # "first second"

# Prefix matching
echo ${!prefix*}
echo ${!prefix@}
```

Number-base syntax  
For more info on this, look into arithmetics `((...))`

```bash
# Syntax: BASE#NUMBER
```

Local vs. global variables

`local` hides the exit status of the inner command.
In the following case, it will show the `local` command exit status (0 - success),  
not `some_failing_command` exit status (1 - fail). The inner command may fail  
but the local on x was successful and it will overwrite the last command output `$?`.  
It may seem as the assignment itself overwrites the inner state, but it is the  
`local` command, see the example below.

```bash
my_func_1() {
	x=$(some_failing_command)
	echo $?  # prints: 1

my_func() {
	local x=$(some_command)
	echo $?  # prints: 0
}
```

[↑ Back to TOC](#Table-of-Contents)

### Special variables

Bash variables

```bash
$? - print the last command exit code. Can be used in a oneliner `command1; echo "exit code: $?"`
$N
$*
$@
$#
$_ - contains the last argument of the previous command
$$ - current shell PID
$! - PID of the most recently started background job
$- - prints the current set of options in the current shell. May print sth. like 'himBH'. Each character meaning an option.
!! - executes previous command
```

Named variables in the system based on LUbuntu. They are more system related, but  
as we assign and call variables with the Bash syntax, they are put here also to  
increase the awareness for accidental system variable overwrite.  
Before assigning a variable system-wide, `env` command can be used to see if  
one with the same name is already assigned.  
A famous example is PATH which when overwritten can cause some problems with a fix.

```text
IFS - Internal Field Separator. Bash shell variable related to Bash word splitting.
SHELL - print the used shell, e.g.: /bin/bash
```

[↑ Back to TOC](#Table-of-Contents)

### Arrays

```bash
# 5 elements array with elements indexed 0:len-1
AN_ARRAY=(one two three four five)

# Simple variable expansion will return the first argument
echo $AN_ARRAY
# one

# Read the whole array with '@'. It will not work without {}
echo ${AN_ARRAY[@]}

# Read an element by index
# Positive indexes can be accessed with range: 0:len-1
# Positive index out of range will return an empty string
# Negative indexes can be accessed with range: -len:-1
# Negative index out of range will return an empty string and an error message on stderr (msg comes before executing echo)
echo ${AN_ARRAY[3]}
echo ${AN_ARRAY[50]}
echo ${AN_ARRAY[-3]}
echo ${AN_ARRAY[-50]}
```

[↑ Back to TOC](#Table-of-Contents)

### Associative arrays

Simmilar to Python dict.

```bash
# declare
declare -A my_dict

# assign
my_dict["key1"]=value1
my_dict["key2"]=value2

# call
# call without {} won't work. It will return empty output for $my_dict and it will echo ["key1"] as a literal string.
echo ${my_dict["key1"]}

# echo all keys
echo ${!my_dict[@]}

# echo all values
echo ${my_dict[@]}
```

[↑ Back to TOC](#Table-of-Contents)

## Arithmetic and expressions

### Arithmetic expression operators

Arithmetic evaluation `(( ))` exists specifically for arithmetic.  
`[[]]` and `[]` handle other general conditions like:  
file existence, string comparison, pattern matching, regex matching, etc.  
Some arithmetic expressions can be done in these, but they lack the advanced  
arithmetic features like `%=`, `**`, etc.  

Simple rule:

```text
If you're doing arithmetic, use (( ... )).
If condition is about things other than arithmetic, use [[ ... ]].
```

```bash
# Simple arithmetic operation
[[ $x -eq 3 ]]

# In this case it's better to use the arithmetic expression
(( x == 3 ))
```

Cheat sheet

```text
Syntax:
	(( ))
	Spaces are not required inside in contrast to [[]]
Arithmetic:
	+ - * / % **
Assignment:
	= += -= *= /= %=
	&= |= ^= <<= >>=
Increment:
	++ --
Comparison:
	== != < <= > >=
	[[ ]] equivalents: -eq -ne -lt -le -gt -ge
Logical:
	! && ||
Bitwise:
	& | ^ ~ << >>
Ternary:
	? :
Grouping:
	()
Comma:
	,
Number bases:
	0num, 0xnum, BASE#NUMBER (base <2-64>)
```

Arithmetic operators

```bash
# Addition
(( x + y ))

# Subtraction
(( x - y ))

# Multiplication
(( x * y ))

# Division (integer division only - no floats in Bash arithmetic 7/3=2)
(( x / y ))

# Modulo
(( x % y ))

# Exponent
(( x ** y ))
```

Assignment operators

```bash
(( x = 20 ))
(( x += 5 ))
(( x -= 5 ))
(( x *= 5 ))
(( x /= 5 ))
(( x %= 5 ))
```

Bitwise assignments

```bash
(( x &= y ))
(( x |= y ))
(( x ^= y ))
(( x <<= 2 ))
(( x >>= 2 ))
```

Increment/decrement

```bash
# Post increment
(( x++ ))

# Post decrement
(( x-- ))

# Pre-increment
(( ++x ))

# Pre-decrement
(( --x ))

# Mixed
(( y = ++x ))
(( y = x++ ))
```

Comparison operators

```bash
(( x == y ))
(( x != y ))
(( x < y ))
(( x <= y ))
(( x > y ))
(( x >= y ))
```

Logical operators

```bash
(( x && y ))
(( x || y ))
(( !x ))
```

Bitwise operators

```bash
(( x & y ))
(( x | y ))
(( x ^ y ))
(( ~x ))
(( x << 2 ))
(( x >> 2 ))
```

Ternary operator

```bash
condition ? value_if_true : value_if_false
```

Precedence with parentheses

```bash
(( ( x + y ) * 2 ))
```

Number bases

```bash
# Decimal
(( x = 10 ))

# Octal
(( x = 010 ))

# Hexadecimal
(( x = 0x10 ))

# BASE#NUMBER syntax - it means that number is in this base already, not that it's converted.
# Supported bases - 2-64
(( x = 2#1010 ))
(( x = 8#17 ))
(( x = 10#17))
(( x = 16#FF ))
```

Evaluate value from a string equation

```bash
# String has to be passed with "".
# '' would not be expanded properly.
echo $(( "(15 + 3) * 12 - 7/7" ))
```

Further topics:

```text
- Variables don't need $
- Variables can be used recursively
- Empty/unset variables
- Command substitution can occur inside arithmetic
- Conditional use in: if, while, until.
- Multiple expressions with comma
- C-style for loops
```

[↑ Back to TOC](#Table-of-Contents)

### Arithmetic evaluation vs. arithmetic expansion

Bash provides two constructs for evaluating arithmetic expressions: `(( ... ))` and `$(( ... ))`.  
Both use the same arithmetic syntax and operators.

With `(( ... ))`, the expression is evaluaded as a command. The expression determines the command's  
exit status:

```bash
(( 5 < 3 )); echo $?  # 1 - fail
(( 5 < 3 )); echo $?  # 0 - success
```

With `$(( ... ))`, the result of the expression is substituted:

```bash
y=$(( 7 % 2 ))  # Command result substituted
```

[↑ Back to TOC](#Table-of-Contents)

### Comparison operators

Use these in a test command - see test command paragraph.  
Usually we thing about such tests as 'a compared to b', but  
some of these flags just check things on one argument.  
This way it may look like 'check b', e.g.: `-x /path/scr`.

Comparing numbers

```text
-eq - Equal
-ne - Not equal
-lt - Less than
-le - Less than or equal
-gt - Greater than
-ge - Greater than or equal
```

Comparing strings

```text
=   - Equal
==  - Equal
!=  - Not equal
<   - If comes before alphabetically
>   - If comes after alphabetically
```

Files and directories

```text
-e  - exists
-f  - exists and is a regular file
-d  - exists and is a directory
-r  - readable
-w  - writable
-x  - executable
-s  - exists and is not empty
-z  - exists and is empty
-L  - symbolic link
```

File descriptors  
This one may be a bit harder to understand.  
It is about catching where do the stdin, stdout, stderr go.  
It may be useful to e.g. color output text only if it goes to terminal and  
keep it colorless when put to a file/pipe/etc.

```text
# Definition
-t 0 - stdin is a terminal
-t 1 - stdout is a terminal
-t 2 - stderr is a terminal

# [[ -t 1 ]] true
./script.sh

# [[ -t 1 ]] false
./script.sh 1>/dev/null
./script.sh > output.txt
./script.sh | grep something
```

[↑ Back to TOC](#Table-of-Contents)

### Test command

Use these e.g. in an 'if' statement. Check status of a previously executed  
test with `echo $?`.

Syntax rule

```text
Put spaces around arguments and operators. It is done so Bash does not treat
two parts as one variable
[$name treated as one
$name=="sth" as one.
```

```bash
# Bracket form
[ "$#" -ne 2 ]

# No comparison, just check
[ -x /usr/bin/sth ]

# Negation in brackets
[ ! "$VAR" -eq 2 ]

# Text form
test "$#" -ne 2

# Negation in text form
test ! "$VAR" -eq 2
```

Connecting tests with logical operators (different than in `[[ ]]`)

```text
# Logical operators inside
-a	- and
-o	- or
[ sth -a sth2 -o sth3 ]

# Logical operators outside
&& || !
[ test1 ] && [ test2 ] || [ test3 ]
```

[↑ Back to TOC](#Table-of-Contents)

### Extended test command

It is a test command that has additional abilities in comparison with the basic one.  
This one should be usually used instead of the basic one, but the basic one can be  
used across different shells. This one may not work in other ones.  
The syntax rules are the same as in the basic test. Everything should be separated with spaces.

```bash
# No word splitting by default example with comparison to single-bracket tests
SOME_NAME="First Second"
[ "$SOME_NAME" == "First Second" ]; echo $?   # Quoted variable not splitted - ok
[ $SOME_NAME == "First Second" ]; echo $?     # Unquoted variable splitted - fail
[[ "$SOME_NAME" == "First Second" ]]; echo $?  # Quoted variable not splitted - ok
[[ $SOME_NAME == "First Second" ]]; echo $?    # Unquoted variable NOT splitted - ok
```

```bash
# Pattern matching
[[ $file == *.txt ]]
```

```bash
# Match regex =~
[[ "$RC0" =~ ^[0-9]+$ ]]
```

```bash
# Boolean operators inside the brackets && ||
```

[↑ Back to TOC](#Table-of-Contents)

## Control flow

### Conditionals

#### if-elif-else-fi

if

```bash
if [ "$#" -ne 2 ]; then
	echo "No. of args not equal to 2"
fi
```

if-else

```bash
if [ "$#" -eq 2 ]; then
	echo "No. of args equal to 2"
else
	echo "Not 2 arguments"
fi
```

if-elif-else

```bash
if [ "$#" -eq 1 ]; then
	echo "One arg"
elif [ "$#" -eq 2 ]; then
	echo "Two args"
else
	echo "Other num. of args"
fi
```

nested if
```bash
if [ "$#" -eq 1 ]; then
	if [ "$2" -ne "off" ]; then
		set_up_something.sh
	fi
fi
```

if with command output - passes the command printed output to if

```bash
if [ "$(./get_mount_name.sh 2>/dev/null)" == "/some/mount/name" ]; then
	echo "Mounted (based on the passed string check)"
fi
```

if with exit code - passes the command exit code to if

```bash
if grep -q "text" a_file.txt; then
	echo "It's there"
fi

if ./check_mount.sh; then
	echo "Mounted (based on exit code check)"
fi
```

[↑ Back to TOC](#Table-of-Contents)

#### if-elif-else-fi oneliners

Due to hard readability it is not advised to make conditionals larger than  
a simple 'if' as oneliners.

if

```bash
if [ "$#" -eq 2 ]; then echo "2 args passed"; fi
```

if-else

```bash
if [ "$#" -eq 2 ]; then echo "2 args"; else echo "Other num. of args"; fi
```

if-elif-else

```bash
if [ "$#" -eq 1 ]; then echo "1 arg"; elif [ "$#" -eq 2 ]; then echo "2 args"; else echo "Other num. of args"; fi
```

[↑ Back to TOC](#Table-of-Contents)

#### case-esac

Basic syntax  
The case statement supports standard Bash globbing patterns in patterns (`*`, `?`, `[]`, `[^]`)  
Globbing is not supported in the case variable.  
In case you don't need to quote variable `"$VAR"` to avoid word splitting.  
It natively supports it and wont split.  
Better than if/elif/else when checking for multiple values. It's easier to read this way.

```bash
case $VAR in
	pattern1)
		# code to run if variable matches pattern1
		;;
	pattern2)
		# code to run if variable matches pattern2
	*)
		# default code to run if no patterns match (optional)
		;;
esac
```

OR logic using single pipe `|`

```bash
case $CHOICE in
	[yY] | [yY][eE][sS])
		echo "You said yes"
		;;
	[nN] | [nN][oO])
		echo "You said no"
		;;
	*)
		echo "Invalid response"
esac
```

Lowercasing variable for simpler logic

```bash
case ${CHOICE,,} in
	y | yes)
		echo "You said yes"
		;;
	n | no)
		echo "You said no"
		;;
	*)
		echo "Invalid response"
esac
```

AND logic using concatenation ':'

```bash
case $ROLE:$STATUS in
	"admin:active")
		echo "Access granted"
		;;
	"user:active")
		echo "Limited access"
		;;
	*:inactive)
		echo "Account inactive"
	*)
		echo "Unknown combination"
esac
```

Checking multiple matches using `;;&` - may not work in older versions of Bash

```bash
case $NUMBER in
	*[05])
		echo "The number is divisible by 5"
		;;&  # Continue checking further matches despite a match
	*[13579])
		echo "The number is odd"
		;;
esac
```

Blind fall-through - execute the next block without pattern matching  
Admin will print 3 rows, user 2 and guest 1.

```bash
case $ROLE in
	"admin")
		echo "Delete and modify files"
		;&
	"user")
		echo "Create and edit files"
		;&
	"guest")
		echo "View files"
		;;
esac
```

[↑ Back to TOC](#Table-of-Contents)

### Loops

#### for

```bash
# For loop - oneliner. Uses {1..10} which avoids using external seq cmd.
for i in {1..10}; do some_steps.sh; done

# Using a limited number of arguments
for i in arg1 arg2 arg3
do
	some_steps.sh
done

# Using a variable to store arguments - it is not quoted to expand to separate args
INP_ARGS="arg1 arg2 arg3"
for i in $INP_ARGS;
do
	some_work.sh $i
done

# Using an array - it is not quoted to expand to separate args
INP_ARGS=("FIRST", "SECOND", "THIRD")
for i in ${INP_ARGS[@]};
do
	some_work.sh $i
done

# Using seq (and command expand in general)
for i in $(seq 1 10)
do
	some_steps.sh
done
```

[↑ Back to TOC](#Table-of-Contents)

#### while

```bash
# until loop difference
# break and continue
# nested loops
```

[↑ Back to TOC](#Table-of-Contents)

### Exit status

Every command and script in Bash returns an exit status when it finishes.
Exit status is checked in the conditionals to determine the true/false values.

```text
0 - success
non-zero - failure or another non-success condition
```

The exit status of a previously executed command can be checked with

```bash
echo $?
```

The status in a script can be set with the following command

```bash
# Exit without failure
exit 0

# Indicate a failure exit e.g. in an if-else conditional
# Various values can mean different issues to provide useful info about the fail status.
exit 1   # May indicate general, not catched fail
exit 13  # May indicate some parsing error
```

[↑ Back to TOC](#Table-of-Contents)

### Get an argument

These are special variables used to retrieve arguments passed to the  
script in which they are called.

```bash
echo "Number of arguments: $#"
echo "All arguments listed: $@"
echo "Script name: $0"
echo "First arg: $1"
echo "Second arg: $2"
echo "Third arg: $3"
```

[↑ Back to TOC](#Table-of-Contents)

### Check number of arguments

Example for 3 args.

```bash
# Variable
# Because it's a single number, there is no theoretical reason for quotes,
# but it follows Bash convention:
# Quote variables unless you specifically need shell expansion behavior.
echo $#
echo "$#"

# Practical usage example
if [ "$#" -ne 3 ]; then
	# Do the operations

	# Script can be stopped with:
	exit 1
fi
```

[↑ Back to TOC](#Table-of-Contents)

## Command execution and composition

### Brace command group

Command group runs them in the current shell. It is important for variables usage and modification state.  
The main reason is to treat multiple commands as a single unit, and to apply the same operation to all of them.

```bash
# Basic syntax - multiline
{
	command1
	command2
}

# Basic syntax - oneline
{ command1; command2; }

# Usage example - pass all outputs at once
{
	command1
	command2
} | tee output_file.log

# Group error handling
{
	command1
	command2
} || {
	echo "Commands failure"
}

# Single redirection
{
	echo "Start diag"
	command1
	command2
	echo "Stop diag"
} > diag.log 2>&1
```

[↑ Back to TOC](#Table-of-Contents)

### Subshell

Run a command in an isolated child process. No output capture.
Use e.g. to run a 'cd' that you dont' want to leak into the current shell.

```
# Usage
(action_inside)			- Syntax
(cd /)				- Will go to the root dir in the subshell but won't move in the current one.

# Here due to the syntax it will be interpreted as array, not subshell
VAR=(date)
echo $VAR  # '(date)'

# To properly assign a previous command success status use this instead
(date); VAR=$?

# Multiline subshell
(
	cd ~/
	mkdir temp1
	./do_something.sh
	rmdir temp1
)
```

[↑ Back to TOC](#Table-of-Contents)

### Sourcing

```bash
source script.sh
. script.sh
```

[↑ Back to TOC](#Table-of-Contents)

### Connectors

```text
|
&&
||
;
```

[↑ Back to TOC](#Table-of-Contents)

### Piping

`|` - pipe used for redirection of first function's output as a second function's input

[↑ Back to TOC](#Table-of-Contents)

### Redirection

Redirection consists of two parts: stdout (1) and stderr (2)  
and two styles of write: overwrite `>` and append `>>`.

```bash
# > - Write stdout to a file. Overwrites the existing content.
echo "Hello $USERNAME" > hello.txt
cat log_data.log > file_to_send.log
ls *.md > all_md_files_in_dir.txt

# >> - Append stdout to a file. It won't overwrite the content.
echo "Another line in the file" >> hello.txt
cat single_log.log >> master_log.log
ls *.md /one/project/ >> list_of_projects_files.txt

# pass stdout and stderr to separate logs with different type of write
execute_script.sh > stdout_log.log 2>>stderr_log.log

# instruct to pass stderr to stdout with `&`. Append syntax does not apply here.
execute_script.sh 1>stdout_log.log 2>&1

# Only redirect stderr to stdout without redirecting stdout anywhere explicitly
2>&1

# Discard by passing to /dev/null. Discard stdout and stderr if executed only for results
execute_script.sh 1>stdout_log.log 2>/dev/null
```

```text
>>>
<
```

[↑ Back to TOC](#Table-of-Contents)

### Heredoc

Unquoted delimiter.  
Delimiter can be set to a custom value: NAME/EOF/etc.

```bash
cat<<NAME
[...]
NAME

cat<<EOF
Hello $USERNAME
$(whoami)
EOF
```

The shell performs expansion inside the document:
```bash
# Variable value
$VARIABLE

# Command output
$(command)
`command`

# Escaping characters
\
```

Quoted delimiter.  
Can use '' or "".

```bash
cat<<'NAME'
[...]
NAME
```

Shell performs no expansion. Content is treated literally.

[↑ Back to TOC](#Table-of-Contents)

## Functions

Basic syntax

```bash
# Body without function keyword
my_function() {
	local VARIABLE=3
	echo "func_body"
}

# Body with function keyword - () optional
function my_function {
	local VARIABLE=3
	echo "func_body"
}

# Also valid with both
function my_function() {
	local VARIABLE=3
	echo "func_body"
}

# Call
my_function
```

Oneliner declaration  
It requires a space `' '` after `{` and before `}`.
Symbol `;` is required before `}`.  
Space `' '` after `()` is not required.

```bash
my_function() { echo action-1; echo action-2; }

function my_func_2 { echo action-3; echo action-4; }
```

Passing arguments is like passing them to a script

```bash
# Body
my_function() {
	echo "Number of arguments passed: $#"
	echo "Passed arguments: $@"
}

# Calls
my_function
my_function one_arg
my_function 1 2
my_function 1 '2 a'
my_function 1 '2 a' $VAR
my_function file_{1..20}.temp
```

[↑ Back to TOC](#Table-of-Contents)

## Bash builtins

You can check if a command is a builtin with

```bash
type -t command_name
```

### Input output

#### read

```text
-r - literal interpretation of '\'
-p - shows prompt when waiting for data
```

```bash
read -r p - p will be the variable where the input is stored. Var name can be changed.
```

[↑ Back to TOC](#Table-of-Contents)

#### printf

[↑ Back to TOC](#Table-of-Contents)

### Functions and parameters

#### local

[↑ Back to TOC](#Table-of-Contents)

#### return

[↑ Back to TOC](#Table-of-Contents)

#### shift

In Bash functions, `shift` removes positional arguments from the left.  
Useful when you don't know a fixed number of arguments and process one by one.


This function will return:
a b  
c d  
despite calling both times args 1 and 2. First shift removed 'a',  
second removed 'b'.

```bash
function() {
	echo $1 $2
	shift
	shift
	echo $1 $2
}
function a b c d
```

[↑ Back to TOC](#Table-of-Contents)

#### getopts

[↑ Back to TOC](#Table-of-Contents)

### Variables and environment

#### unser

[↑ Back to TOC](#Table-of-Contents)

#### export

[↑ Back to TOC](#Table-of-Contents)

#### declare

Indexed array

```bash
declare -a empty_array
empty_array[0]="element-1"
empty_array[1]="element-2"

declare -a arr=("element-1" "element-2" "element-3")
```

Declarative array with key-value pairs

```bash
declare -A arr=([name]="John" [age]=30)
```

[↑ Back to TOC](#Table-of-Contents)

#### typeset

[↑ Back to TOC](#Table-of-Contents)


### Script control

#### exit

[↑ Back to TOC](#Table-of-Contents)

#### break

[↑ Back to TOC](#Table-of-Contents)

#### continue

[↑ Back to TOC](#Table-of-Contents)

#### trap

Register handlers for signals DEBUG/ERR/EXIT.

[↑ Back to TOC](#Table-of-Contents)

### Shell control

#### set

```text
-e - errexit
-u - noundef
-v - verbose
-x - xtrace
 - noprofile
```

[↑ Back to TOC](#Table-of-Contents)

#### source

[↑ Back to TOC](#Table-of-Contents)

#### exec

[↑ Back to TOC](#Table-of-Contents)

#### eval

[↑ Back to TOC](#Table-of-Contents)

## Scripting

### shebang

```bash
#!
```

[↑ Back to TOC](#Table-of-Contents)

### execution permission

```text
-rwxrwxrwx
chmod +x
```

[↑ Back to TOC](#Table-of-Contents)

## Best practices

...

[↑ Back to TOC](#Table-of-Contents)

## Patterns and code examples

```bash
# Do an operation on objects from current directory. Useful in simple cases, e.g. add
# prefix to all files in a directory with only files.
# Notice how '*' is used directly as it is not required to use it with a command.
# There are just many cases in which it wouldn't work correctly like just typing it in
# a terminal window without any command will try to run the first name as a command
for file in *; do mv ${file} PREFIX_${file}; done

# Executing a command via glob expansion - a specific case.
# Assume this executed in an empty dir.
# If the expansion was done in a command position as it is here, Bash will try to execute the command.
# Because here 'ls', 'du' are real commands they will give their output because they will be executed.
touch ls; *
# or
touch du; *

# From this line execution forward, tee the current shell output to both stdout and the specified log file
exec > >(tee -a "/path/to/logfile.log") 2>&1

# Supress stdout, but keep stderr and break the loop when command exits with an error status
for i in {1..10}; do your_command >/dev/null || break; done

# Stdout supression and exit script outside of a loop
your_command >/dev/null || exit 1
```

Input sanitization function - user input vs. allowed actions

```bash
```

Show menu

```bash
```

Pass Bash variables to a python3 script

Recommended over os.environ as no variables are exported, it is just a simple pass.

sys.argv

```bash
VAR=value
python3 -c "import sys; print(sys.argv[1])" "$VAR"
```

os.environ with export

```bash
# shell variable - not in the environment
VAR=value
# exported to the environment
export VAR
python3 -c "import os; print(os.environ['VAR'])"
```

os.environ single line without export

```bash
VAR=value python3 -c 'import os; print(os.environ["VAR"])'
```

[↑ Back to TOC](#Table-of-Contents)
