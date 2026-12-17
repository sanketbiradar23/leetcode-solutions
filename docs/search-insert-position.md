# Search Insert Position

## Problem Description
Given a sorted array and a target value,
return the index if the target is found.
Otherwise, return the index where it
should be inserted.

## Approach
I used Binary Search.

I maintain left and right pointers and
calculate the middle index.

If the target is found, I return its index.
If the target is smaller, I search the
left half. Otherwise, I search the right half.

When the search ends, the left pointer
indicates the correct insertion position.

## Time Complexity
O(log n)

## Space Complexity
O(1)

## Notes
Binary Search efficiently finds the
target or its correct insertion position.
