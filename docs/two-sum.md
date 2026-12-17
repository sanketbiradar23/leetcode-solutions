# Two Sum

## Problem Description
Given an array of integers and a target,
find two numbers whose sum equals the target.

## Approach
I used a Hash Map to store previously
visited numbers and their indices.

For each number, I calculate its complement.
If the complement exists in the Hash Map,
I return both indices.

## Time Complexity
O(n)

## Space Complexity
O(n)

## Notes
Hash Map provides efficient searching.
Each element is visited only once.
