# Balanced Brackets

## Prompt
Given a string possibly containing three types of braces (`{}`, `[]`, `()`), write a function that returns a Boolean indicating whether the given string contains a valid nesting of braces.

## Approach
What is our Input?
`String` = one String

What is our Output?
`Boolean` means either `true` or `false`. `true` if the string has balanced brackets; `false` if it does not.

## Frequently Asked Questions
What do you mean by balanced brackets?
A string is considered balanced if it has as many opening brackets of a given type as it has closing brackets of that same type. No bracket can be left unmatched. A closing bracket also cannot match a corresponding opening bracket that comes after it. Brackets also cannot overlap each other.

Will the string only have brackets in it?
No. All chars can be used.