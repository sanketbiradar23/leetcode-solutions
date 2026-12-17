# Reverse Linked List

## Problem Description
Given the head of a singly linked list,
reverse the list and return its new head.

## Approach
I used an iterative approach with three
pointers: previous, current, and next_node.

I change the next pointer of each node
to point to the previous node.

I continue until all nodes are reversed.

## Time Complexity
O(n)

## Space Complexity
O(1)

## Notes
The iterative approach reverses the linked
list without creating additional nodes.
