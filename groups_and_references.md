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

# Exercise text

> Doubled words: to to start start with with an an easy easy case case

> In the 1980s the more complicated regexes arose in Perl, which originally derived from a regex library written by Henry Spencer (1986), who later wrote an implementation of Advanced Regular Expressions for Tcl. The Tcl library is a hybrid NFA/DFA implementation with improved performance characteristics, earning praise from Jeffrey Friedl who said, "…it really seems quite wonderful." Software projects that have adopted Spencer's Tcl regular expression implementation include PostgreSQL. Perl later expanded on Spencer's original library to add many new features, but has not yet caught up with Spencer's Advanced Regular Expressions implementation in terms of performance or Unicode handling. Part of the effort in the design of Perl 6 is to improve Perl's regex integration, and to increase their scope and capabilities to allow the definition of parsing expression grammars. The result is a mini-language called Perl 6 rules, which are used to define Perl 6 grammar as well as provide a tool to programmers in the language. These rules maintain existing features of Perl 5.x regexes, but also allow BNF-style definition of a recursive descent parser via sub-rules.

> The use of regexes in structured information standards for document and database modeling started in the 1960s and expanded in the 1980s when industry standards like ISO SGML (precursored by ANSI "GCA 101-1983") consolidated. The kernel of the structure specification language standards consists of regexes. Its use is evident in the DTD element group syntax.

> Starting in 1997, Philip Hazel developed PCRE (Perl Compatible Regular Expressions), which attempts to closely mimic Perl's regex functionality and is used by many modern tools including PHP and Apache HTTP Server.

> Today regexes are widely supported in programming languages, text processing programs (particular lexers), advanced text editors, and some other programs. Regex support is part of the standard library of many programming languages, including Java and Python, and is built into the syntax of others, including Perl and ECMAScript. Implementations of regex functionality is often called a regex engine, and a number of libraries are available for reuse.