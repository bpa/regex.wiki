# Character classes

## Custom 

List characters inside of `[]` to match one of any listed

|Syntax|Meaning|
|---|---|
|`/[regex]/`|Match one character that was in the word regex.  In this case, the second e is ignored.|
|`/[a-z]/`|Match any lower case letter|
|`/[a-zA-Z]`|Any letter|
|`/[a-z.]/`|Lower case letters and a literal period.|
|`/[-abc]/`|Exception: `-` is first, so it is the actual character, not a range|
|`/[abc-]/`|Exception: `-` is last, so it is the actual character, not a range|
|`/[^aeiou]/`|Exclude vowels.  A `^` as the first character changes the mode.|
|`/[^a-z]/`|Not a lower case|

## Short version

A special escape sequence can be used to refer to a predefined class of character instead of having to create your own set.  For example, `/[0-9]/` is the same as `/\d/`.

|Class|Meaning|
|---|---|
|\w|Match a "word" character (alphanumeric plus "_", plus other connector punctuation chars plus Unicode marks)|
|\W|Match a non-"word" character|
|\s|Match a whitespace character|
|\S|Match a non-whitespace character|
|\d|Match a decimal digit character|
|\D|Match a non-digit character|
|\pP|Match P, named property.  Use \p{Prop} for longer names|
|\PP|Match non-P|
|\X|Match Unicode "eXtended grapheme cluster"|
|\N|Any character but \n.|
|\v|Vertical whitespace|
|\V|Not vertical whitespace|
|\h|Horizontal whitespace|
|\H|Not horizontal whitespace|
|\R|Linebreak|

## Posix

Posix classes go *inside* a normal alternation.  Some languages may have an alterate syntax.

* `/[[:word:]]/` will match a normal letter with standard syntax
* `\p{Word}` is the alternate syntax

Copied from [Cheat sheet for character classes](http://www.petefreitag.com/cheatsheets/regex/character-classes/)

|Class|Meaning|
|---|---|
|[:alpha:]|Any letter, [A-Za-z]|
|[:upper:]|Any uppercase letter, [A-Z]|
|[:lower:]|Any lowercase letter, [a-z]|
|[:digit:]|Any digit, [0-9]|
|[:alnum:]|Any alphanumeric character, [A-Za-z0-9]|
|[:xdigit:]|Any hexadecimal digit, [0-9A-Fa-f]|
|[:space:]|A tab, new line, vertical tab, form feed, carriage return, or space|
|[:blank:]|A space or a tab.|
|[:print:]|Any printable character|
|[:punct:]|Any punctuation character: ! ' # S % & ' ( ) * + , - . / : ; < = > ? @ [ / ] ^ _ { | } ~|
|[:graph:]|Any character defined as a printable character except those defined as part of the space character class|
|[:word:]|Continuous string of alphanumeric characters and underscores.|
|[:ascii:]|ASCII characters, in the range: 0-127|
|[:cntrl:]|Any character not part of the character classes: [:upper:], [:lower:], [:alpha:], [:digit:],[:punct:], [:graph:], [:print:], [:xdigit:]|

# Exercises

[Regex101](https://regex101.com/r/1q3faH/1) | [Debuggex](https://www.debuggex.com/r/mTra7UJyPFfTmy6H)

[delete]: # (https://regex101.com/delete/yOOND6zlBloKBuxO2EbnUdrZ)

* Find three letter acronyms (Three upper case letters in a row).  Ex: ACE, NPE, HCF, etc.
* Find four letter words
* Find the letters in your name
* Find the letters that are not in your name