# Non-Capturing Groups

The syntax is `(?:expression)`.  The `?` signals that options are to follow and this is not meant for capturing.  The `:` means that the options are done and the regular expression is coming.

One of our first exercises was to match regex and regexes.  Another way to accomplish this is:

`/regex(?:es)?/`

If we were interested in the whole word, but not the suffix, we could write:

`/(regex(?:es)?)/`

The `es` would optionally match, but not be part of any grouping.

# Exercises

* Capture 

# Exercise text

> "Regular expressions" […] are only marginally related to real regular expressions. Nevertheless, the term has grown with the capabilities of our pattern matching engines, so I'm not going to try to fight linguistic necessity here. I will, however, generally call them "regexes" (or "regexen", when I'm in an Anglo-Saxon mood).

>  -Mark V. Lawson