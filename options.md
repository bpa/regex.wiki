# Options

Change the behavior of an expression globally or for parts of the expression.  Note, Java and Python (and others I'm sure) use flags passed in the compilation to set global options and may not match these letters exactly, and may or may not be supported.

|Option|Meaning|
|---|---|
|m|Treat the string as multiple lines. That is, change "^" and "$" from matching the start of the string's first line and the end of its last line to matching the start and end of each line within the string.|
|s|Treat the string as single line. That is, change "." to match any character whatsoever, even a newline, which normally it would not match.<br>Used together, as /ms, they let the "." match any character whatsoever, while still allowing "^" and "$" to match, respectively, just after and just before newlines within the string.|
|i|Do case-insensitive pattern matching. For example, "A" will match "a" under /i.<br>If locale matching rules are in effect, the case map is taken from the current locale.|
|x|Extend your pattern's legibility by permitting whitespace and comments.  This means if you were expecting a space character to match a literal space, that isn't the case now.|
|n|Prevent the grouping metacharacters () from capturing.|

## Inside an expression

### Is that a group?

Options can be applied to grouping.  As a side effect, this negates capturing.  Often you will see the syntax used soley for the non-capturing side effect.  In fact it is so useful that many people refer to it as non-capturing groups, use it all the time, and don't realize that options can be changed.

Group options follow the syntax: (? add - substract : )

|Syntax|Meaning|
|---|---|
|(?:...)|No changes, just a logical group with no capturing|
|(?-g:...)|Turn off the g flag|
|(?x:...)|Turn on the x flag|
|(?i-s:...)|Turn on the i flag and turn off the s|

`/(?i:match things ignoring case)/`<br>
`/also ignores case/i`

`/hello (?-i:Alex)/i` Alex is very picky about name capitalization, but not the rest.

```
/a space is a space(?x: # I can comment now
pow er ful # will only match 'powerful', the spaces are ignored
)? is a space/
```

### But what if I want to capture?

Don't use the :expr part of (?:expr)

```
/
(           # Start a capture
  (?s)      # Modify the group to allow . to match newlines and still capture
  "         # Find a quote
  (?:[^"])* # Find non quotes but don't capture
            # CSVs allow newlines in quotes and we can too!
  "         # Our end quote
)           # End the capture group
/x
```

# Exercises

[Regex101](https://regex101.com/r/InPkCp/1) | [Debuggex](https://www.debuggex.com/r/zYxRr3K70AtUUWN1)

[delete]: # (https://regex101.com/delete/oQwpMfzyRamPyeY909fhNZFU)

* Capture the first part of the word that ends with any number of `ed`.  Watched would capture watch, impeded would capture imp.
* Find strings that start with a case insensitive or and end with a case sensitive not
* Experiment with modifying expression groups

# Exercise text
> A regex pattern matches a target string. The pattern is composed of a sequence of atoms. An atom is a single point within the regex pattern which it tries to match to the target string. The simplest atom is a literal, but grouping parts of the pattern to match an atom will require using ( ) as metacharacters. Metacharacters help form: atoms; quantifiers telling how many atoms (and whether it is a greedy quantifier or not); a logical OR character, which offers a set of alternatives, and a logical NOT character, which negates an atom's existence; and backreferences to refer to previous atoms of a completing pattern of atoms. A match is made, not when all the atoms of the string are matched, but rather when all the pattern atoms in the regex have matched. The idea is to make a small pattern of characters stand for a large number of possible strings, rather than compiling a large list of all the literal possibilities.

> Depending on the regex processor there are about fourteen metacharacters, characters that may or may not have their literal character meaning, depending on context, or whether they are "escaped", i.e. preceded by an escape sequence, in this case, the backslash \. Modern and POSIX extended regexes use metacharacters more often than their literal meaning, so to avoid "backslash-osis" it makes sense to have a metacharacter escape to a literal mode; but starting out, it makes more sense to have the four bracketing metacharacters ( ) and { } be primarily literal, and "escape" this usual meaning to become metacharacters. Common standards implement both. The usual metacharacters are {}[]()^$.|*+? and \. The usual characters that become metacharacters when escaped are dsw.DSW and N.