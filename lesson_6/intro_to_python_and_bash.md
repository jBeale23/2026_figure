# Lesson 6: An Introduction to Python and Bash
---
## Objectives
 - Learn the Basics of General Programming
 - Learn the Basics of Interactive Bash
 - Learn the Basics of Scripting with Python
---
### Updating the Repository
As with last week, we'll get started today by updating our local repository using the instructions from [lesson 1](../lesson_1/intro_to_stats.md).

---
### The Basics of Programming
While the last several weeks have largely been guided exercises in how to apply and use pre-made tools and interpret their outputs, this week instead focuses on the background knowledge of programming that is used to compose these tools together and build them in the first place.

#### So What Even is Programming?
In short, programming is the art/science of turning human comprehensible instructions into something interpretable by a computer. The end goal is effectively to take something we want to achieve and tell a computer how to do it, because computers are a whole lot better at math than most people (or at least better at it than I am).


Most programming revolves around two core components:
1. Data
 - This is just information. It's stored in the form of a **file** while "at rest" on your computer or on a server somewhere, and is typically stored in a **variable** when we're actively using it.
 - Data comes in many forms, but can generally be categorized as things that are numbers and things that are text. Typically, we treat those two types differently and have unique tools for each type.
2. Functions
 - These are effectively sets of instructions on what to do with a piece of data. Usually they operate on a limited subset of types of data, perform some transformation on it, and then return that transformed data.
 - Think of functions as a box of reusable tools which each aim to do one thing. By then using multiple tools in succession, we can compose complex networks of transformations to achieve things none of the individual parts could do alone.

#### So How Do you Program?
Generally, you pick a language, pick a goal you want to achieve, and then set out to do so, using the tools provided by that language. Unfortunately, that sentence reads a bit like telling you to ["draw the rest of the owl"](https://knowyourmeme.com/photos/572078), so let's break things down a bit more.


Starting with language, languages largely fall into two camps, each of which have their use cases.
1. Interpreted Languages
 - This is stuff like Bash, Lua, Perl, and Python.
 - Generally, these languages are slower to run, but are easier to write and prototype with. They're usually a good choice for beginners since they're more forgiving to work with, and unless you're working on something with very strict performance demands, they're probably good enough on that front too.
 - We'll be focusing on these, since they're more common in the high-level world of data analysis.
2. Compiled Languages
 - This is stuff like C, C++, and Rust.
 - Generally, these languages run many, many times faster than their interpreted contemporaries, but they're typically harder to work with. They're best used for performance sensitive tasks, and once you're familiar enough with the language, they're perfectly usable for general use too. The challenge is just that reaching the necessary point of comfort with them typically takes longer than interpreted languages.
 - Beyond this point -- and the occasional mention of when something "under the hood" is written in one of these -- we won't be discussing these further.


 Once you've chosen your language, the next step is to familiarize yourself with how it handles acquiring data, storing it in a variable, applying some kind of transformation to that data, and then returning it to you. The following exercises will focus on how Bash and Python handle this, using Bash as an "interactive" language, and Python as a "scripting" language.
 - The distinction here between interactive and scripting is effectively just down to what you're using a language for. Interactive language use generally means you're using it to navigate through files, perform some high level management or visualization of them, etc. Scripting covers most everything else. You absolutely can use both Bash and Python for either purpose, but these are their more typical roles.

---
### Using Bash Interactively
The first step of using Bash interactively is to open your terminal. As soon as you have, congratulations, you're doing it! All that it means to use Bash interactively is that you're using its REPL functionality.
- REPL (Read, Eval, Print, Loop) is a general term for any time where you provide some input to a language (Read), it interprets that input as a command and arguments and runs it (Eval), it provides any output from that command (Print), and it returns to a state where it's ready to accept more input (Loop).
- In this discussion, the following terminology is used:
  1. Directory: To refer to a place on your filesystem containing files, as displayed in a terminal.
  2. Folder: The same thing as a directory, but used when talking about a graphical interface
  3. Current Working Directory: The place you're currently interacting with in your terminal.
  4. Relative Path: A string indicating a location on your filesystem, giving directions on how to reach it from your Current Working Directory.
  5. Absolute Path: A string indicating a location on your filesystem, giving directions on how to reach it from the root (top level) of your filesystem.
  6. Command: The name of a program which we want to invoke.
  7. Argument: A parameter of some kind which we are passing to a command for it to act on.
  8. Flag: A parameter passed to a command which alters its behavior.


While that's all well and good, we also want to be able to do meaningful work. To get started, we'll review a couple things we mentioned back in lessons 0 and 1, and then go over some more tools for navigating and interacting with files.
1. First, you can inspect what files are present where you're at with `ls`. This lists out all of the files and directories present in your current working directory.
 - Adding the `-lah` flags to `ls` can give you more information about files, such as what type of file they are, what permissions are set on them (more on this later), and how large they are.
 - You can find additional information on `ls` by typing `man ls`. This opens up a manual page that documents every possible option for it, as well as what they do. This is also available for most other commands; and the ones that it isn't available for usually have a `--help` flag you can use to get similar information.
2. But how do we determine where our current working directory actually is? To do that you can use `pwd`. This will list out the "absolute path" where you're currently at in your terminal. Depending on what's configured in your `.bashrc` file, your terminal prompt might also display this information.
 - If you want to read more about customizing your prompt, [this article on the ArchWiki](https://wiki.archlinux.org/title/Bash/Prompt_customization) and its linked additional articles are a good place to start.
3. Now that we know where we are, what about if we want to move around? As you may remember from lesson 0, you can change your working directory using `cd`.
 - By default, `cd` and most other commands assume that you're providing a "relative path", meaning that it expects to be able to find where you're trying to go, relative to your current working directory. You can instead provide an absolute path by typing something that starts with a `/` if you want it to start at the very top of the filesystem, the tree of all folders on your computer, or a `~` if you want it to start from your "home" directory. Starting from `~` is often quite useful when jumping around between files that you're actively working on.
 - In most terminals, if you type in a partial command or path, you can start hitting "Tab" to attempt to autocomplete it. Typically you need to hit it twice to fill something, and it will attempt to match the shortest possible case-sensitive match for what you've typed. If you instead hit "Tab" after putting in a command but before typing a path, it will try to fill in appropriate arguments from your current working directory (E.G. `cd` will attempt to put a directory within your current working directory as an argument.)
4. Now that we know how to navigate, what if we want to create new directories or files? In a graphical interface, we can just right click to create a folder or file, but that's not an option in a terminal\*. Instead, we have commands like `mkdir` and `touch`. `mkdir` creates a directory at the path you specify as its argument. If you use its `-p` flag, it'll even create any necessary parent directories to reach the final portion of the path. Path components are separated with `/`, E.G. `/path/to/my/awesome/research/`. `touch` on the other hand, creates a file at the specified path, or if that file exists, updates the "access time" of the file. It's mostly useful when you want to mark when a file was last checked in on or as a dry run for an analysis that will actually create files.
 - Try running the following: `mkdir -p ~/foo/bar/` and `touch ~/foo/bar/baz`. If you then run `cd ~/foo/bar/` and `ls`, you'll see a file called `baz` present.
 - \*Unless you're using something like [ranger](https://github.com/ranger/ranger), but if you're doing that, you probably aren't reading this.
5. Great, now we can make directories and files, but what if we want to actually see what's in one? Enter the `head`, `cat`, and `tail` commands. They show you the first portion, all of, or the last portion of a file's contents, respectively. Try running `cat` on the `baz` file that we just created. You'll get back an empty line, because `touch` doesn't actually give a file any contents.
 - There's also commands like `cut` that can let us pull out a particular column of data from a file and commands like `grep` that can let us search for a particular word or series of words in a file.
 - Similarly, we can also use commands like `sort` and `comm` to sort and compare the contents of files, respectively.
6. Now let's actually put something into that file. For now, we'll start by using the `echo` command. It takes anything given to it as an argument and prints it back to the terminal. But we could instead redirect its output into a file to print that information into a file. To do so, try running the following command: `echo "Hello world!" > baz`.
 - The `>` character in Bash is a special operator, that tells the Bash interpreter to take the output of whatever appears to its left, and send it into whatever file appears to its right. This is a great way to capture the output of commands and write it to a file. By default this will create the file if it doesn't exist, and overwrite its contents if it does exist.
 - If you instead want to append to a file's contents, you can use something like: `echo "Hi again!" >> baz`. The `>>` operator will still create a file if it doesn't exist, but it will append to the end of the file if it does exist.
 - If instead you wanted to pass the output of one command into another, you would do something like this `cat baz | sort | uniq > baz_sorted_unique`. The `|` operator takes the output of anything on its left and gives it as input to the thing on its right. Not all programs work nicely when trying to do this, but almost all of the simple tools available with Bash do. You can find documentation for many of these tools [here](https://www.gnu.org/software/bash/manual/). By composing these simple tools together, we can do some quite impressive things.


While that covers the absolute basics of getting around a terminal and working with files, Bash is a fully featured programming language, and can be used to program entirely on its own. If you'd like to learn more, I highly recommend [Dave Eddy's Complete Bash Scripting Course](https://course.ysap.sh/) as a resource, since it's a freely available series of Youtube lectures covering Bash and all of the wonderful things you can do with it.

---
### The Basics of Python Scripting
Before even beginning with Python, I want to discuss when it's worth actually using it. Sometimes for a simple enough question like, how many unique values are there in a particular column of a tsv or csv, you can probably get a quick enough answer by stringing together a few commands in Bash (`cut -f "some number" -d "\t" | sort -u | wc -l`). That works perfectly well for one-off questions and is great for getting quick insights into a dataset. However when you want to have a reproducible workflow that you're likely to use more than once, it's a good idea to instead write out a script. A script doesn't need to be anything fancy, but it serves as documentation of what you did and how you get a result, both of which are critical in science, and it means that if you want to do something again, you've already got the code necessary to do it at hand.

Below, I've embedded a short script which opens a file, processes the information in it, and then outputs that information to a new file. We'll break down line by line how it works, and then run it on our data from last week.

```python
#!/usr/bin/env python
"""Finds the frequency of each protein in a DIA-NN ion output file."""

from collections import Counter
from pathlib import Path

with Path("../lesson_5/LIP/dia-quant-output/report.pr_matrix.tsv").open("r") as file:
    protein_column = file.readline().split("\t").index("Protein.Group")
    proteins_detected = []
    for line_number, line in enumerate(file):
        fields = line.rstrip().split("\t")
        assert len(fields) > protein_column, "ERROR: Attempted to retrieve invalid field: {protein_column} at line: {line_number}"
        proteins_detected.append(fields[protein_column])

with Path("protein_counts.tsv").open("w") as file:
    counts = Counter(proteins_detected)
    file.writelines(f"{protein}\t{count}\n" for protein, count in counts.items())
```


The very first line is what's called a [shebang](https://en.wikipedia.org/wiki/Shebang_%28Unix%29). It's effectively a command that tells the computer how to run a particular file when we try to execute it. In this case as it's a python script, we're telling the computer to find our available python interpreter and then use it to run the commands we're providing.



Next, we have a "docstring" present in a set of triple quotes. This is just a short summary of what the script does. The computer doesn't need this, but it makes your life a lot easier when you come back to this script six months down the road and want to quickly figure out if it does the thing you're looking for a way to do right now.


The next two lines are importing some functions from the Python standard library. `Counter` is a useful tool that lets us count how often something appears in a list or other group, and `Path` gives us a way of handling file system paths, opening files, etc.


Next, we're opening the `report.pr_matrix.tsv` file from lesson 5. The "with" block that we're using here ensures that whenever we're finished working with the file, it closes properly so that other programs can access it later.


Once we've got our file open, we first parse its header to find the column with the data we're interested in. In this case, we know that the column's name is "Protein.Group". Since we're only working with a single file with a well defined format here, we could choose to "hardcode" this value as just an integer index. Doing things this way however make it less likely that changing the file we're working with to one produced by a different version of DIA-NN would break our script.


Subsequently, we create an empty list to hold all of the different proteins present in the file. We'll then append items into this list as we iterate through the file.


The for loop works as follows:
    For each line in the file (meaning we iterate through the data file one row at a time), do the following:
        1. Create a list variable called `fields` that contains the contents of the row as strings of characters after removing the new line character and splitting the line at any Tabs.
        2. Assert that the column we're trying to retrieve is actually within the bounds of the data we have. If this fails, print out an informative error message to the user so they know where something went wrong with the file.
        3. Append the protein from that row into our list of detected proteins.
        4. Proceed to the next line unless there aren't any more to process, in which case we exit the "with" block and close the file.


Next, we open `protein_counts.txt` to write out our output. Notice how the `.open()` call here is made with `"w"` as its argument. This tells Python that we want to write this file, and that if it already exists we should overwrite it. **BONUS CHALLENGE:** Edit the code block so that it never overwrites the output file. _HINT: Try using an `if` statement to check if the file already exists._


We then use the `Counter` import from earlier to quickly count up how many times each protein appears in our dataset.


Finally, we write out the protein accession codes and counts as Tab separated values to our output file. **BONUS CHALLENGE:** Edit the code block above so that it includes a header describing each column, separates the values with commas instead, and so that the output file's extension is `.csv`.


Now let's actually run the script.
1. Copy the text in the code block above into a file called `protein_counter.py`. The `.py` extension is conventional for Python scripts, but not strictly necessary. `.sh` is the equivalent for scripts written in Bash.
 - Giving your scripts a descriptive name is really important, as it makes it easier on you to figure out what it does at a later point in time.
 - You could also get fancy and use `awk` to extract the code from this Markdown file directly into a script like this:
    ```bash
        awk '/```python/{flag=1; next} /```/{flag=0} flag' intro_to_python_and_bash.md > protein_counter.py && chmod +x protein_counter.py
    ```
2. In your terminal, run `chmod +x protein_counter.py`.
 - This makes the file executable, so that we can invoke it directly as though it were a command. As an alternative, you can just invoke it through the Python interpreter like this: `python ./protein_counter.py`, but this is more convenient, particularly when you're chaining together many small scripts into a larger one.
 - For further reading on file permissions, see [here](https://www.geeksforgeeks.org/linux-unix/set-file-permissions-linux/).
3. Finally, run the script with `./protein_counter.py`. Open up the output file in Excel or any equivalent, what protein showed up the most often? **BONUS CHALLENGE:** Write a Bash command that can tell you the same information. _HINT: Try taking a look at the manual page for sort by using `man sort`._

---
## Challenges
These are extra activities which shouldn't take you all that long, but will help reinforce some of the things we've practiced today. We'll discuss them during our next lesson, so don't worry if you aren't able to figure something out.
1. Using either Python or Bash, write a script to find the highest ion intensity in the `lesson_5/LIP/report.pr_matrix.tsv` file and print that value to your terminal.
2. Commit the script you've made to GitHub.
