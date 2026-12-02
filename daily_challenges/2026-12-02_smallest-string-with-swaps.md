# [1308. Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/)

**Date:** 2026-12-02  
**Difficulty:** Medium  
**Tags:** `Array, Hash Table, String, Depth-First Search, Breadth-First Search, Union-Find, Sorting`

---

## Problem Description

You are given a string s, and an array of pairs of indices in the string&nbsp;pairs&nbsp;where&nbsp;pairs[i] =&nbsp;[a, b]&nbsp;indicates 2 indices(0-indexed) of the string.

You can&nbsp;swap the characters at any pair of indices in the given&nbsp;pairs&nbsp;any number of times.

Return the&nbsp;lexicographically smallest string that s&nbsp;can be changed to after using the swaps.

&nbsp;
Example 1:


Input: s = &quot;dcab&quot;, pairs = [[0,3],[1,2]]
Output: &quot;bacd&quot;
Explaination: 
Swap s[0] and s[3], s = &quot;bcad&quot;
Swap s[1] and s[2], s = &quot;bacd&quot;


Example 2:


Input: s = &quot;dcab&quot;, pairs = [[0,3],[1,2],[0,2]]
Output: &quot;abcd&quot;
Explaination: 
Swap s[0] and s[3], s = &quot;bcad&quot;
Swap s[0] and s[2], s = &quot;acbd&quot;
Swap s[1] and s[2], s = &quot;abcd&quot;

Example 3:


Input: s = &quot;cba&quot;, pairs = [[0,1],[1,2]]
Output: &quot;abc&quot;
Explaination: 
Swap s[0] and s[1], s = &quot;bca&quot;
Swap s[1] and s[2], s = &quot;bac&quot;
Swap s[0] and s[1], s = &quot;abc&quot;


&nbsp;
Constraints:


	1 &lt;= s.length &lt;= 10^5
	0 &lt;= pairs.length &lt;= 10^5
	0 &lt;= pairs[i][0], pairs[i][1] &lt;&nbsp;s.length
	s&nbsp;only contains lower case English letters.



---

## My Notes & Solution
```cpp
// Write your C++ solution here
```
