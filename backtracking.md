# Backtracking

When matching, if there are multiple ways to match a string and the engine fails to find a match, it will start backtracking and try all the permutations until it either matches or fails.

For example, a naive (and lazy) search to see if there is a z in the 5th field of a csv, you could write:

`"a,b,c,d,e,f" =~ /^(.*,){4}z/` 

For 11 characters, a pass would take 91 steps, but failing takes 176 steps.

Click `regex debugger` on [Regex101](https://regex101.com/r/Plcbep/2)

[delete]: # (https://regex101.com/delete/fzYZP8zTgrnk2Yz8IaPvYvaO)

All that to see if the 11th character is a z!

## What can we do?

* Rewrite so the `.*` and `,` can't match the same characters
 * `/^([^,]*,){4}z/` => 16 steps
* Don't parse CSV with a regular expression

## What happens when that isn't an option?

You are looking for text inside quotes and the final quote is missing

* Tell the engine not to backtrack by using a possessive quantifier
 * `(?>expr)` is the same as `expr+`
 * `/"[^"]*+"/` or `/"(?>[^"]*)"/`

Be careful though, what does this give you? `"2897842796" =~ /\d++6/`