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