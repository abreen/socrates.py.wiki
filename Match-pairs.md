A *match pair* is a simple YAML key-value pair that specifies a regular expression to match against, instead of using an exact string match. The pair must have the key `"match"`. The value of the pair contains the regular expression.

Here's an example match pair:

    "match": "\s*test\s*"

This match pair specifies a string with zero or more whitespace characters around the string `test`.