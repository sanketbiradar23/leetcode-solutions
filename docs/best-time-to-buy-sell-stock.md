# Best Time to Buy and Sell Stock

## Problem Description
Given an array of stock prices, find the
maximum profit possible by buying and
selling the stock once.

## Approach
I used a single-pass approach.

I maintain the minimum stock price seen
so far and calculate the profit for each
price. I update the maximum profit whenever
a better profit is found.

## Time Complexity
O(n)

## Space Complexity
O(1)

## Notes
The algorithm visits each price only once.
It uses constant extra space.
