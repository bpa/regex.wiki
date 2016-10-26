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

### Extended syntax of non-capturing groups

Changing follows the syntax (? add - substract : )

|Syntax|Meaning|
|---|---|
|(?:...)|Normal non capturing group|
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

* Choose one of the previous exercise texts and experiment.
 * Cut & paste some of these examples and modify them.
 * Write some of your own