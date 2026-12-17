# Valid Palindrome

## Problem Description
Determine whether a given string is a
palindrome after converting uppercase
letters to lowercase and removing
non-alphanumeric characters.

## Approach
I first clean the string by keeping only
letters and numbers and converting them
to lowercase.

Then I reverse the cleaned string and
compare it with the original cleaned string.

If both are equal, it is a palindrome.

## Time Complexity
O(n)

## Space Complexity
O(n)

## Notes
String cleaning helps ignore spaces,
punctuation, and uppercase differences.
