# Groups

Brackets `()` create a capture group that can be referred to during or after the match.  Captured matches can be treated as a whole and combined with quantifiers.  Ex: `/regex(es)?/` would match both regex and regexes.  `/I( ?really,?)* like regexes/` will match no matter how excited you get.

Each language or library exposes these captured groups in different ways.

|Language|Method|
|---|---|
|Perl|Matches are available in $1, $2, $3, etc.<br>Can also assign the result to an array instead|
|Python|Match objects have a group(n) method returning the match at index n|
|Java|Matcher objects have a group(n) method returning the match at index n|

# Backreferences

Inside a regex, you use `\1`, `\2`, `\3`, etc. to refer to the matches.  Nested captures are numbered after their parents

This refers to the captured string, not the expression.

Given the string 'I want to capture all the things':

|Regex|\1|\2|
|---|---|---|
|(\w\w)|wa||
|\b(\w{2})\b|to||
|(\b\w{2}\b)|to||
|(\w)\1|l||
|((\w)\2)|ll|l|

# Exercises

[Regex101](https://regex101.com/r/WgXu2u/2) | [Debuggex](https://www.debuggex.com/r/8X2DFbfSmlU2FmTg)

[delete]: # (https://regex101.com/delete/iONOOrPkKlq6JcqaqVPLRbM5)

* Capture possessive words (words ending in `'s`)
* Capture the word after `regex`
* Find pairs of words that end and start with the same letter. Ex: `sit there please` has si**t** **t**here.
 * Bonus 1: Capture the words in addition to the end letter
 * Bonus 2: Find multiple groups with the same letter.  Ex: `sit there please, the next train is scheduled in 10 minutes` Should find `sit there` and `next train`, but not `is scheduled`.
* Find doubled words.  Ex: `the the`
* Find near words (the same word separated by at least one, but no more than 3 other words).  Ex: `Put the box in the box` should find `box in the box`