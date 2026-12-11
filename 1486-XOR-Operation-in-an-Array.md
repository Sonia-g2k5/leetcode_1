# 1486. XOR Operation in an Array

**LeetCode Problem:** https://leetcode.com/problems/xor-operation-in-an-array/

## Problem

Given two integers `n` and `start`, create an array `nums` where:

- `nums[i] = start + 2 * i` (0-indexed)
- `n` is the number of elements in the array.

Return the bitwise XOR of all elements in `nums`.

## Example

**Input:**
```text
n = 4, start = 3
```

**Output:**
```text
8
```

**Explanation:**

The array is `[3, 5, 7, 9]`.

```text
3 ^ 5 = 6
6 ^ 7 = 1
1 ^ 9 = 8
```

Therefore, the answer is `8`.

## Java Solution

```java
class Solution {
    public int xorOperation(int n, int start) {
        int result = 0;

        for (int i = 0; i < n; i++) {
            result ^= (start + 2 * i);
        }

        return result;
    }
}
```

## How It Works

The expression `start + 2 * i` generates each number in the sequence.

For `n = 4` and `start = 3`:

| `i` | Calculation | Number |
|---:|---|---:|
| 0 | `3 + 2 * 0` | 3 |
| 1 | `3 + 2 * 1` | 5 |
| 2 | `3 + 2 * 2` | 7 |
| 3 | `3 + 2 * 3` | 9 |

The loop XORs each generated number with `result`.

| Step | Operation | `result` |
|---:|---|---:|
| Initial | — | 0 |
| 1 | `0 ^ 3` | 3 |
| 2 | `3 ^ 5` | 6 |
| 3 | `6 ^ 7` | 1 |
| 4 | `1 ^ 9` | 8 |

## XOR Reminder

- `0 ^ 0 = 0`
- `0 ^ 1 = 1`
- `1 ^ 0 = 1`
- `1 ^ 1 = 0`

The `^` operator performs bitwise XOR.

`result ^= number` is shorthand for `result = result ^ number`.

## Complexity Analysis

- **Time Complexity:** `O(n)` — the loop runs `n` times.
- **Space Complexity:** `O(1)` — only a constant amount of extra space is used.
