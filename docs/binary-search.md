# Binary Search

## Problem Description
Given a sorted array of integers and a target,
find the index of the target. Return -1 if it
does not exist.

## Approach
I used the Binary Search algorithm.

I maintain two pointers: left and right.
I calculate the middle index and compare
the middle element with the target.

If the target is smaller, I search the left
half. Otherwise, I search the right half.

## Time Complexity
O(log n)

## Space Complexity
O(1)

## Notes
Binary Search works on sorted arrays and
reduces the search space by half each time.
