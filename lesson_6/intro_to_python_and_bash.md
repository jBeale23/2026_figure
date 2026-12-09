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
 - Beyond this point -- and the occassional mention of when something "under the hood" is written in one of these -- we won't be discussing these further.


 Once you've chosen your language, the next step is to familiarize yourself with how it handles acquiring data, storing it in a variable, applying some kind of transformation to that data, and then returning it to you. The following exercises will focus on how Bash and Python handle this, using Bash as an "interactive" language, and Python as a "scripting" language.
 - The distinction here between interactive and scripting is effectively just down to what you're using a language for. Interactive language use generally means you're using it to navigate through files, perform some high level management or visualization of them, etc. Scripting covers most everything else. You absolutely can use both Bash and Python for either purpose, but these are their more typical roles.
 ---
