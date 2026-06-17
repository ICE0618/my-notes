# Programming Notes (English) 🌍

## Clean Code Principles

1. **Meaningful Names** — Use intention-revealing names for variables and functions.
2. **Small Functions** — Functions should do one thing and do it well.
3. **Don't Repeat Yourself (DRY)** — Extract repeated code into reusable functions.
4. **Comments are a last resort** — Code should be self-documenting.

## Useful Algorithms

```python
# Binary Search
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

## Time Complexity Cheatsheet

| Big O | Name | Example |
|-------|------|---------|
| O(1) | Constant | Array access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Simple loop |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Nested loops |

> "Any fool can write code that a computer can understand. Good programmers write code that humans can understand." — Martin Fowler
