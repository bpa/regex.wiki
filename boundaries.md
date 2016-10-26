# Boundaries

|Boundary|Meaning|
|---|---|
|^|Match the beginning of the line|
|$|Match the end of the string (or before newline at the end)|
|\b{}|Match at Unicode boundary of specified type|
|\B{}|Match where corresponding \b{} doesn't match|
|\b|Match a word boundary|
|\B|Match except at a word boundary|
|\A|Match only at beginning of string|
|\Z|Match only at end of string, or before newline at the end|
|\z|Match only at end of string|

# Exercises

[Regex101](https://regex101.com/r/winujn/1) | [Debuggex](
https://www.debuggex.com/r/51pX8KsLAyE1IFVR)
[delete]: # (https://regex101.com/delete/mya59t1pxQRYvdtUThc2U5kM)
* Without using `\w+`:
 * Find the word `use`.  `Used` and `uses` should *not* match.
 * Find the string `for` where it starts a word.  The plain word `for` should *not* match.
 * Find the string `led` where it ends a word.  Again `led` by itself should *not* match.
 * Find the string `or` inside words.  Words that start or end with `or` should *not* match. 

# Exercise text

> Regular expressions originated in 1956, when mathematician Stephen Cole Kleene described regular languages using his mathematical notation called regular sets. These arose in theoretical computer science, in the subfields of automata theory (models of computation) and the description and classification of formal languages. Other early implementations of pattern matching include the SNOBOL language, which did not use regular expressions, but instead its own pattern matching constructs.

> Regular expressions entered popular use from 1968 in two uses: pattern matching in a text editor and lexical analysis in a compiler. Among the first appearances of regular expressions in program form was when Ken Thompson built Kleene's notation into the editor QED as a means to match patterns in text files. For speed, Thompson implemented regular expression matching by just-in-time compilation (JIT) to IBM 7094 code on the Compatible Time-Sharing System, an important early example of JIT compilation. He later added this capability to the Unix editor ed, which eventually led to the popular search tool grep's use of regular expressions ("grep" is a word derived from the command for regular expression searching in the ed editor: g/re/p meaning "Global search for Regular Expression and Print matching lines"). Around the same time when Thompson developed QED, a group of researchers including Douglas T. Ross implemented a tool based on regular expressions that is used for lexical analysis in compiler design.