---
title: Class 6
description: Problem solving on LeetCode with the two-pointer technique — Merge Sorted Array (88), Remove Element (27) and Remove Duplicates from Sorted Array (26).
sidebar:
  order: 60
---

Topics covered:

1. [The two-pointer technique](#the-two-pointer-technique)
2. [Problem 1: Merge Sorted Array (LeetCode 88)](#problem-1-merge-sorted-array-leetcode-88)
3. [Problem 2: Remove Element (LeetCode 27)](#problem-2-remove-element-leetcode-27)
4. [Problem 3: Remove Duplicates from Sorted Array (LeetCode 26)](#problem-3-remove-duplicates-from-sorted-array-leetcode-26)
5. [Summary](#summary)

## The two-pointer technique

All three problems today are about changing an array **in place**: we are not allowed to make a new array, so the extra space must be `O(1)`.

The trick that solves all of them is **two pointers**: two index variables that walk through the array(s), each with its own job.

```text
          read pointer: looks at every element, one by one
               ↓
 [ 0  1  3  0  4 | 0  4  2 ]
               ↑
          write pointer: where the next "good" element goes
```

- One pointer **reads**: it visits every element.
- The other pointer **writes**: it only moves when we keep an element.

Because the write pointer is never ahead of the read pointer, we never overwrite something we haven't looked at yet. Each pointer moves through the array once, so the whole thing is **`O(n)`**.

:::note[How LeetCode checks in-place answers]
For problems 27 and 26 the function returns a number `k`, and the judge only looks at the **first `k` elements** of `nums`. Whatever is left after index `k - 1` doesn't matter, so we don't need to clean it up.
:::

## Problem 1: Merge Sorted Array (LeetCode 88)

[LeetCode 88 – Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)

**Problem:** you are given two arrays `nums1` and `nums2`, both sorted in non-decreasing order, and two numbers `m` and `n`:

- `nums1` has length `m + n`. The first `m` elements are real; the last `n` are `0`s that just reserve space.
- `nums2` has `n` elements.

Merge `nums2` into `nums1` so that `nums1` becomes one sorted array. Don't return anything; change `nums1` itself.

```text
nums1 = {1, 2, 3, 0, 0, 0}    m = 3
nums2 = {2, 5, 6}             n = 3

Output: nums1 = {1, 2, 2, 3, 5, 6}
```

### Approach 1: copy and sort

The easiest idea: copy `nums2` into the empty slots at the end of `nums1`, then sort.

```java
for (int i = 0; i < n; i++) {
    nums1[m + i] = nums2[i];
}
Arrays.sort(nums1);
```

This works, but sorting costs **`O((m + n) log(m + n))`**. It also ignores the most useful fact we were given: **both arrays are already sorted**.

### Approach 2: why not merge from the front?

With two sorted arrays, we can build the answer by repeatedly taking the smaller of the two front elements. The problem is **where to write**. If we write into the front of `nums1`, we overwrite elements of `nums1` we still need:

```text
nums1 = {1, 2, 3, 0, 0, 0}     nums2 = {2, 5, 6}

smallest is 1 (nums1)  → write at 0    {1, 2, 3, ...}  ok
smallest is 2 (nums1)  → write at 1    {1, 2, 3, ...}  ok
smallest is 2 (nums2)  → write at 2    {1, 2, 2, ...}  ✘ the 3 is gone!
```

We could fix this with a new array of size `m + n`, but that's `O(m + n)` extra space.

### Approach 3: two pointers from the back

Look at where the **free space** is: at the **end** of `nums1`. So fill `nums1` from the back, putting the **largest** element there first.

Use three pointers:

```text
p1 = m - 1          last real element of nums1
p2 = n - 1          last element of nums2
p3 = m + n - 1      next free slot in nums1 (fill from the back)
```

Then repeat while both arrays still have elements:

1. Compare `nums1[p1]` and `nums2[p2]`.
2. Copy the **bigger** one to `nums1[p3]`.
3. Move that pointer one step left, and move `p3` one step left.

### Trace

`_` is a free slot. `( )` marks the element that was copied.

```text
                 nums1                   nums2       compare   write
start      1  2  3  _  _  _             2  5  6
           p1=2, p3=5                   p2=2

step 1     1  2  3  _  _ (6)            2  5  .      3 vs 6    6 from nums2
           p1=2, p3=4                   p2=1

step 2     1  2  3  _ (5) 6             2  .  .      3 vs 5    5 from nums2
           p1=2, p3=3                   p2=0

step 3     1  2  3 (3) 5  6             2  .  .      3 vs 2    3 from nums1
           p1=1, p3=2                   p2=0

step 4     1  2 (2) 3  5  6             .  .  .      2 vs 2    2 from nums2
           p1=1, p3=1                   p2=-1

p2 < 0 → nums2 is used up → done

nums1 = {1, 2, 2, 3, 5, 6}  ✔
```

**Why is it safe?** `p3` always stays **at or to the right of** `p1` (there are exactly `p2 + 1` free slots between them). So we never write over a `nums1` element we haven't used yet.

### What if one array runs out first?

The first `while` loop stops as soon as **either** array is used up. There are two cases:

- **`nums2` runs out first** (like the trace above): the elements left in `nums1` are already sorted **and already in the right place**. Nothing to do.
- **`nums1` runs out first:** the elements left in `nums2` still need to be copied. That's what the second `while` loop does.

```text
nums1 = {4, 5, 6, 0, 0, 0}   m = 3
nums2 = {1, 2, 3}            n = 3

after the first loop:   nums1 = {4, 5, 6, 4, 5, 6}    p1 = -1, p2 = 2
                                 └─ still old values, must be overwritten

second loop copies 3, 2, 1 → nums1 = {1, 2, 3, 4, 5, 6}  ✔
```

The same thing happens when `m = 0` (e.g. `nums1 = {0}`, `nums2 = {1}`): the first loop never runs and the second one copies all of `nums2`.

### Code

```java
import java.util.*;

public class mergeSortedArray {

    public static void merge(int[] nums1, int m, int[] nums2, int n) {
        int p1 = m - 1;
        int p2 = n - 1;
        int p3 = m + n - 1;

        while (p1 >= 0 && p2 >= 0) {
            if (nums1[p1] > nums2[p2]) {
                nums1[p3] = nums1[p1];
                p3--;
                p1--;
            } else {
                nums1[p3] = nums2[p2];
                p3--;
                p2--;
            }
        }

        // nums1 ran out first: copy what is left of nums2
        while (p2 >= 0) {
            nums1[p3--] = nums2[p2--];
        }
    }

    public static void main(String[] args) {
        int[] nums1 = {1, 2, 3, 0, 0, 0};
        int[] nums2 = {2, 5, 6};
        int m = 3;
        int n = 3;

        merge(nums1, m, nums2, n);
        System.out.println(Arrays.toString(nums1));
    }
}
```

Output:

```text
[1, 2, 2, 3, 5, 6]
```

:::tip
`nums1[p3--] = nums2[p2--];` is a short way of writing three lines: `nums1[p3] = nums2[p2]; p3--; p2--;`. With `x--` (post-decrement), the **old** value of `x` is used first, then `x` goes down by 1.
:::

**`TC = O(m + n)`**: every step writes one element, and there are `m + n` slots. **`SC = O(1)`**: just three pointers.

## Problem 2: Remove Element (LeetCode 27)

[LeetCode 27 – Remove Element](https://leetcode.com/problems/remove-element/)

**Problem:** given an array `nums` and a value `val`, remove **every occurrence** of `val` in place. Return `k`, the number of elements that are **not** equal to `val`. The first `k` elements of `nums` must be those elements (in any order).

```text
nums = {0, 1, 2, 2, 3, 0, 4, 2}     val = 2

Output: k = 5,  nums = {0, 1, 3, 0, 4, _, _, _}
```

### Approach

Java arrays have a fixed size, so we can't really "delete" anything. Instead, we **move every element we want to keep to the front**, and count them.

- `i` (read pointer) visits every element.
- `k` (write pointer) is where the next kept element goes. It also counts how many we've kept.

For each `nums[i]`:

- `nums[i] == val` → skip it. Only `i` moves.
- `nums[i] != val` → keep it: copy it to `nums[k]`, then move `k` forward.

### Trace

```text
 i   nums[i]   == val?   action                 k     nums
 0     0         no      nums[0] = 0, k++       1     0  1  2  2  3  0  4  2
 1     1         no      nums[1] = 1, k++       2     0  1  2  2  3  0  4  2
 2     2         yes     skip                   2     0  1  2  2  3  0  4  2
 3     2         yes     skip                   2     0  1  2  2  3  0  4  2
 4     3         no      nums[2] = 3, k++       3     0  1  3  2  3  0  4  2
 5     0         no      nums[3] = 0, k++       4     0  1  3  0  3  0  4  2
 6     4         no      nums[4] = 4, k++       5     0  1  3  0  4  0  4  2
 7     2         yes     skip                   5     0  1  3  0  4  0  4  2

return k = 5     first 5 elements: 0  1  3  0  4  ✔
```

The leftover `0 4 2` at the end are just old values. The judge only checks the first `k = 5`, so they don't matter.

Notice that at the start, while there's nothing to skip, `k == i`, and `nums[k] = nums[i]` just copies an element onto itself. Once we skip a `val`, `k` falls behind `i`, and from then on each kept element is pulled **left** into the gap.

### Code

```java
import java.util.Arrays;

public class removeElements {

    public static int removeElement(int[] nums, int val) {
        int k = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != val) {
                nums[k] = nums[i];
                k++;
            }
        }
        System.out.println(Arrays.toString(nums));
        return k;
    }

    public static void main(String[] args) {
        int[] nums = {0, 1, 2, 2, 3, 0, 4, 2};
        int val = 2;
        System.out.println(removeElement(nums, val));
    }
}
```

Output:

```text
[0, 1, 3, 0, 4, 0, 4, 2]
5
```

(The `println` inside `removeElement` is only there so we can see the array. Remove it before submitting to LeetCode.)

**`TC = O(n)`**: one pass over the array. **`SC = O(1)`**: two integers.

## Problem 3: Remove Duplicates from Sorted Array (LeetCode 26)

[LeetCode 26 – Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

**Problem:** given an array `nums` sorted in non-decreasing order, remove the duplicates **in place** so that each unique element appears only **once**, keeping their order. Return `k`, the number of unique elements. The first `k` elements of `nums` must be the unique elements.

```text
nums = {1, 1, 2}                          → k = 2,  nums = {1, 2, _}
nums = {0, 0, 1, 1, 1, 2, 2, 3, 3, 4}     → k = 5,  nums = {0, 1, 2, 3, 4, _, _, _, _, _}
```

### Key idea: sorted means duplicates are neighbours

Because the array is **sorted**, all copies of the same number sit **next to each other**:

```text
 0  0 | 1  1  1 | 2  2 | 3  3 | 4
```

So to know whether `nums[r]` is new, we don't need a HashMap or a second loop. Just compare it with the element **right before it**:

- `nums[r] == nums[r - 1]` → it's a duplicate, skip it.
- `nums[r] != nums[r - 1]` → it's a **new** value, keep it.

This is the same read/write pattern as Problem 2. Only the "keep it?" test changed.

### Approach

- `nums[0]` is always unique (nothing comes before it), so it stays where it is. Start the write pointer at `l = 1`.
- `r` (read pointer) walks from index `1` to the end.
- When `nums[r]` is a new value, copy it to `nums[l]` and move `l` forward.
- At the end, `l` is the number of unique elements.

### Trace: `nums = {0, 0, 1, 1, 1, 2, 2, 3, 3, 4}`

```text
 r   nums[r-1]  nums[r]   new?   action                l     nums
                                                        1     0  0  1  1  1  2  2  3  3  4
 1       0         0       no    skip                   1     0  0  1  1  1  2  2  3  3  4
 2       0         1       yes   nums[1] = 1, l++       2     0  1  1  1  1  2  2  3  3  4
 3       1         1       no    skip                   2     0  1  1  1  1  2  2  3  3  4
 4       1         1       no    skip                   2     0  1  1  1  1  2  2  3  3  4
 5       1         2       yes   nums[2] = 2, l++       3     0  1  2  1  1  2  2  3  3  4
 6       2         2       no    skip                   3     0  1  2  1  1  2  2  3  3  4
 7       2         3       yes   nums[3] = 3, l++       4     0  1  2  3  1  2  2  3  3  4
 8       3         3       no    skip                   4     0  1  2  3  1  2  2  3  3  4
 9       3         4       yes   nums[4] = 4, l++       5     0  1  2  3  4  2  2  3  3  4

return l = 5     first 5 elements: 0  1  2  3  4  ✔
```

:::note[Doesn't writing break the `nums[r - 1]` check?]
We read `nums[r - 1]`, but we also write to `nums[l]`. Could an earlier write have changed `nums[r - 1]`? The write pointer never gets ahead of the read pointer (`l ≤ r`), so the only step that could have written to index `r - 1` is the one where **both** `l` and `r` were `r - 1`. That write was `nums[r - 1] = nums[r - 1]`, which changes nothing. So the comparison always sees the **original** value, which is why the trace can use the original `nums[r - 1]` every time.
:::

### Code

```java
public class removeDuplicatesFromSoredArray {

    public static int removeDuplicates(int[] nums) {
        int l = 1;

        for (int r = 1; r < nums.length; r++) {
            if (nums[r] != nums[r - 1]) {
                nums[l] = nums[r];
                l += 1;
            }
        }
        return l;
    }

    public static void main(String[] args) {
        int[] nums = {1, 1, 2};
        System.out.println(removeDuplicates(nums));
    }
}
```

Output:

```text
2
```

**`TC = O(n)`**: one pass. **`SC = O(1)`**.

:::caution
This only works because the array is **sorted**. On an unsorted array like `{1, 2, 1}`, the second `1` is not next to the first one, so `nums[r] != nums[r - 1]` would wrongly treat it as new.
:::

## Summary

| Problem | Pointers | Idea | Time | Space |
| --- | --- | --- | --- | --- |
| [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) | `p1`, `p2`, `p3` from the **back** | Free space is at the end, so place the **largest** element there first | `O(m + n)` | `O(1)` |
| [27. Remove Element](https://leetcode.com/problems/remove-element/) | read `i`, write `k` | Keep every element `!= val` by copying it to `nums[k]` | `O(n)` | `O(1)` |
| [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) | read `r`, write `l` | Sorted → duplicates are neighbours; keep `nums[r]` if it differs from `nums[r - 1]` | `O(n)` | `O(1)` |

The pattern to remember:

```text
write = start
for read in the array:
    if nums[read] should be kept:
        nums[write] = nums[read]
        write++
return write
```

Problems 27 and 26 are this exact template, only the **"should be kept?"** test is different. Problem 88 uses the same idea of a separate write pointer, but runs **backwards** so it never overwrites data it still needs.
