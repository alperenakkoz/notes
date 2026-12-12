# Bash

Bash (short for "Bourne Again Shell") is a command-line shell and scripting language commonly used in Unix-based operating systems like Linux and macOS. It allows users to interact with the system by typing commands to perform tasks like file manipulation, running programs, or automating processes.&#x20;

Shell **should** only be used for small utilities or simple wrapper scripts. If it's too complex use Python.

#### She-bang **( #!)** <a href="#id-88e6" id="id-88e6"></a>

At the head of a script tells your system that this file is a set of commands to be fed to the command interpreter indicated.

```bash
#!/bin/bash
#!/usr/bin/env python
```

#### Running <a href="#id-92c3" id="id-92c3"></a>

```bash
bash scriptname.sh
sh scriptname.sh

chmod 777 scriptname.sh
./scriptname.sh

source scriptname.sh
. scriptname.sh
```

#### Bash Options <a href="#f20c" id="f20c"></a>

Options are settings that change shell and/or script behavior.\
[The set Command in Linux | Baeldung on Linux](https://www.baeldung.com/linux/set-command)

```bash
#activate. this two is equivalent.
set -o errexit
set -e

#deactivate. this two is equivalent.
set +o errexit
set +e

# -e When a query returns a non-zero status, the -e flag stops the script
# -C flag ensures that we cannot overwrite an existing file with the same name
# -x parameter when debugging our scripts to determine the output of individual commands
# -u ensure that Bash does not overlook the non-existent variables in our script
```

#### Exit Codes <a href="#afa6" id="afa6"></a>

Only 0 means success. 0–255 range.\
[How to use exit code to read from terminal, from script and with logical operators — GeeksforGeeks](https://www.geeksforgeeks.org/how-to-use-exit-code-to-read-from-terminal-from-script-and-with-logical-operators/)

```bash
echo "It will print 0"
# it gives the exit code of previous command
$?
```

#### Quotes <a href="#dded" id="dded"></a>

Totally 3 types; Single, double and back quotes.

```bash
name="Hello"
echo 'This is $name'
# This is Hello

name="Hello"
echo 'This is $name'
# This is $name

echo `pwd`
# back quotes runs the command. the result will be your current directory
```

### Variables <a href="#db90" id="db90"></a>

Essentially, Bash variables are character strings, but, depending on context, Bash permits arithmetic operations and comparisons on variables.

```bash
# Assignment
var=5
var2="1 2 3"

# Referencing a variable
echo $var $var2
```

#### **Arrays** <a href="#af41" id="af41"></a>

```bash
#declare array
my_array=( 0 one two 3 four )
declare -a new_array

#access array
my_array[5]=5

# all elements
echo "${my_array[@]}" #0 one two 3 four 5
#all elements as single string
echo "${my_array[*]}" #0 one two 3 four 5 

# number of elements
echo ${#my_array[@]} # 6
echo ${#my_array[*]} # 6

# array@ : index : length
echo ${my_array[@]:3:10} # 3 four 5
```

[https://linuxize.com/post/bash-read/](https://linuxize.com/post/bash-read/)



<br>
