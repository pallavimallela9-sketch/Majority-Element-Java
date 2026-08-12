# Majority Element - Java

## Problem Statement

Given an array of integers, find the element that appears more
than `n / 2` times.

The majority element is guaranteed to exist.

## Example

Input:

[2, 2, 1, 1, 1, 2, 2]

Output:

2

## Explanation

The element `2` appears 4 times.

Array length = 7

n / 2 = 3

Since 2 appears more than 3 times, it is the majority element.

## Approach

This solution uses the Boyer-Moore Voting Algorithm.

Two variables are used:

- `candidate` stores the possible majority element.
- `count` stores its current vote count.

If the current number is equal to the candidate, increase
the count.

Otherwise, decrease the count.

When the count becomes zero, choose the next number as the
new candidate.

## Complexity

- Time Complexity: O(n)
- Space Complexity: O(1)

## Language

Java

## Algorithm

Boyer-Moore Voting Algorithm

## Author

M. Pallavi
