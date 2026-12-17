# Merge Two Sorted Lists

## Problem Description
Given two sorted linked lists, merge them
into one sorted linked list.

## Approach
I used an iterative approach with a dummy
node and a current pointer.

I compare the values of both lists and
attach the smaller node to the merged list.

After one list becomes empty, I attach
the remaining nodes of the other list.

## Time Complexity
O(n + m)

## Space Complexity
O(1)

## Notes
The algorithm reuses the existing nodes
and maintains sorted order.
