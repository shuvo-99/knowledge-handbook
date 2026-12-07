---
title: Class 5
description: Linear search, binary search and why it is O(log n), then bubble sort, selection sort, insertion sort, and stable vs unstable sorting.
sidebar:
  order: 50
---

Topics covered:

1. [Linear search](#linear-search)
2. [Binary search](#binary-search): how it works, code, why it is `O(log n)`
3. [Bubble sort](#bubble-sort): and the "already sorted" optimization
4. [Selection sort](#selection-sort)
5. [Insertion sort](#insertion-sort)
6. [Stable vs unstable sorting](#stable-vs-unstable-sorting)
7. [Summary](#summary)

## Linear search

**Problem:** given an array and a `target`, return the index of `target`, or `-1` if it isn't there.

The simplest idea: start at index `0` and check every element one by one until we find it.

```java
public static int linearSearch(int arr[], int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) {
            return i;
        }
    }
    return -1;
}
```

```text
arr = {3, 5, 8, 12, 15, 20, 25, 30}     target = 25

i = 0   3   ✘
i = 1   5   ✘
i = 2   8   ✘
i = 3  12   ✘
i = 4  15   ✘
i = 5  20   ✘
i = 6  25   ✔  → return 6        (7 checks)
```

In the worst case (target at the end, or not there at all) we look at **all `n` elements**.

**`TC = O(n)`**, **`SC = O(1)`**. It works on **any** array, sorted or not.

## Binary search

If the array is **sorted**, we can do much better.

Think of finding a word in a dictionary. You don't read page 1, then page 2, then page 3. You open the middle, see whether your word comes before or after, and **throw away half the book**. Then you repeat with the half that's left.

:::note
Binary search only works on a **sorted** array. On an unsorted array, "the target is bigger than the middle, so it must be on the right" is no longer true.
:::

### How it works

Keep two pointers, `low` and `high`, around the part of the array where the target could still be. Then repeat:

1. Find the middle: `mid = (low + high) / 2`.
2. Compare `arr[mid]` with `target`:
   - **Equal** → found it, return `mid`.
   - `arr[mid] < target` → the target is **bigger**, so it must be on the **right**. Move `low = mid + 1`.
   - `arr[mid] > target` → the target is **smaller**, so it must be on the **left**. Move `high = mid - 1`.
3. Stop when `low > high`: nothing is left to search, so return `-1`.

### Trace: `target = 25`

<figure>
<svg viewBox="0 0 820 262" role="img" aria-label="Binary search for 25 in the array 3, 5, 8, 12, 15, 20, 25, 30. Step 1: low 0, high 7, mid 3 holds 12, which is less than 25, so go right. Step 2: low 4, high 7, mid 5 holds 20, less than 25, go right. Step 3: low 6, high 7, mid 6 holds 25, found." style="width:100%;max-width:820px;height:auto;font-family:var(--sl-font-system-mono, monospace);">
  <g fill="currentColor" text-anchor="middle" font-size="12" opacity="0.6">
    <text x="108" y="20">0</text><text x="168" y="20">1</text><text x="228" y="20">2</text><text x="288" y="20">3</text>
    <text x="348" y="20">4</text><text x="408" y="20">5</text><text x="468" y="20">6</text><text x="528" y="20">7</text>
  </g>
  <g fill="currentColor" font-size="14" font-weight="bold">
    <text x="10" y="56">step 1</text>
    <text x="10" y="136">step 2</text>
    <text x="10" y="216">step 3</text>
  </g>
  <!-- step 1: everything active, mid = 3 -->
  <g fill="none" stroke="currentColor" stroke-width="2">
    <rect x="80" y="30" width="56" height="40" rx="4" />
    <rect x="140" y="30" width="56" height="40" rx="4" />
    <rect x="200" y="30" width="56" height="40" rx="4" />
    <rect x="260" y="30" width="56" height="40" rx="4" stroke-width="4" fill="currentColor" fill-opacity="0.12" />
    <rect x="320" y="30" width="56" height="40" rx="4" />
    <rect x="380" y="30" width="56" height="40" rx="4" />
    <rect x="440" y="30" width="56" height="40" rx="4" />
    <rect x="500" y="30" width="56" height="40" rx="4" />
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="16">
    <text x="108" y="56">3</text><text x="168" y="56">5</text><text x="228" y="56">8</text><text x="288" y="56" font-weight="bold">12</text>
    <text x="348" y="56">15</text><text x="408" y="56">20</text><text x="468" y="56">25</text><text x="528" y="56">30</text>
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="12" opacity="0.75">
    <text x="108" y="88">low</text><text x="288" y="88">mid</text><text x="528" y="88">high</text>
  </g>
  <text x="580" y="56" fill="currentColor" font-size="14">12 &lt; 25 → go right</text>
  <!-- step 2: left half gone, mid = 5 -->
  <g opacity="0.25">
    <g fill="none" stroke="currentColor" stroke-width="2">
      <rect x="80" y="110" width="56" height="40" rx="4" />
      <rect x="140" y="110" width="56" height="40" rx="4" />
      <rect x="200" y="110" width="56" height="40" rx="4" />
      <rect x="260" y="110" width="56" height="40" rx="4" />
    </g>
    <g fill="currentColor" text-anchor="middle" font-size="16">
      <text x="108" y="136">3</text><text x="168" y="136">5</text><text x="228" y="136">8</text><text x="288" y="136">12</text>
    </g>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="2">
    <rect x="320" y="110" width="56" height="40" rx="4" />
    <rect x="380" y="110" width="56" height="40" rx="4" stroke-width="4" fill="currentColor" fill-opacity="0.12" />
    <rect x="440" y="110" width="56" height="40" rx="4" />
    <rect x="500" y="110" width="56" height="40" rx="4" />
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="16">
    <text x="348" y="136">15</text><text x="408" y="136" font-weight="bold">20</text><text x="468" y="136">25</text><text x="528" y="136">30</text>
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="12" opacity="0.75">
    <text x="348" y="168">low</text><text x="408" y="168">mid</text><text x="528" y="168">high</text>
  </g>
  <text x="580" y="136" fill="currentColor" font-size="14">20 &lt; 25 → go right</text>
  <!-- step 3: only 6..7 left, mid = 6 -->
  <g opacity="0.25">
    <g fill="none" stroke="currentColor" stroke-width="2">
      <rect x="80" y="190" width="56" height="40" rx="4" />
      <rect x="140" y="190" width="56" height="40" rx="4" />
      <rect x="200" y="190" width="56" height="40" rx="4" />
      <rect x="260" y="190" width="56" height="40" rx="4" />
      <rect x="320" y="190" width="56" height="40" rx="4" />
      <rect x="380" y="190" width="56" height="40" rx="4" />
    </g>
    <g fill="currentColor" text-anchor="middle" font-size="16">
      <text x="108" y="216">3</text><text x="168" y="216">5</text><text x="228" y="216">8</text>
      <text x="288" y="216">12</text><text x="348" y="216">15</text><text x="408" y="216">20</text>
    </g>
  </g>
  <g fill="none" stroke="currentColor" stroke-width="2">
    <rect x="440" y="190" width="56" height="40" rx="4" stroke-width="4" fill="currentColor" fill-opacity="0.12" />
    <rect x="500" y="190" width="56" height="40" rx="4" />
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="16">
    <text x="468" y="216" font-weight="bold">25</text><text x="528" y="216">30</text>
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="12" opacity="0.75">
    <text x="468" y="248">low, mid</text><text x="528" y="248">high</text>
  </g>
  <text x="580" y="216" fill="currentColor" font-size="14" font-weight="bold">25 == 25 → return 6</text>
</svg>
<figcaption>Every step throws away half of what's left. Linear search needed 7 checks to find 25; binary search needs 3.</figcaption>
</figure>

```text
 low  high  mid  arr[mid]   compare        next
  0    7     3     12       12 < 25        low  = 4
  4    7     5     20       20 < 25        low  = 6
  6    7     6     25       25 == 25       return 6  ✔
```

### Trace: target not in the array (`target = 10`)

```text
 low  high  mid  arr[mid]   compare        next
  0    7     3     12       12 > 10        high = 2
  0    2     1      5        5 < 10        low  = 2
  2    2     2      8        8 < 10        low  = 3
  3    2                    low > high     return -1  ✘
```

When `low` passes `high`, there is no place left where `10` could be.

### Code

```java
public class binarySearch {

    public static int binarySearchFunc(int arr[], int target) {

        int low = 0;
        int high = arr.length - 1;
        while (low <= high) {
            int mid = (low + high) / 2;
            if (arr[mid] == target) {
                return mid;
            }
            else if (arr[mid] < target) {
                low = mid + 1;
            }
            else {
                high = mid - 1;
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        int arr[] = {3, 5, 8, 12, 15, 20, 25, 30};
        int target = 25;
        int result = binarySearchFunc(arr, target);
        System.out.println("Index for key is = "+ result);
    }
}
```

Output:

```text
Index for key is = 6
```

:::tip
For very large arrays, `low + high` can go past the largest `int` and overflow. The safe way to write the same thing is `int mid = low + (high - low) / 2;`. You'll see this version a lot in competitive programming.
:::

### Why is binary search `O(log n)`?

Count how many elements are **left to search** after each step. Every step cuts it in **half**:

```text
step 0:   n
step 1:   n / 2
step 2:   n / 4      = n / 2²
step 3:   n / 8      = n / 2³
  ...
step k:   n / 2ᵏ
```

In the worst case we keep going until only **1** element is left. Say that happens after `k` steps:

```text
n / 2ᵏ = 1
     n = 2ᵏ
     k = log₂ n
```

So the loop runs about **`log₂ n`** times, and each step does `O(1)` work (one comparison, one pointer move).

**`TC = O(log n)`**, **`SC = O(1)`**.

For our array, `n = 8`: `8 → 4 → 2 → 1` is **3 halvings**, and `log₂ 8 = 3`. That's exactly the 3 steps in the trace.

The difference becomes huge as `n` grows:

| `n` | Linear search (worst) | Binary search (worst) |
| --- | --- | --- |
| 8 | 8 | 3 |
| 1,000 | 1,000 | 10 |
| 1,000,000 | 1,000,000 | 20 |
| 1,000,000,000 | 1,000,000,000 | 30 |

Doubling the array adds just **one** more step to binary search.

## Bubble sort

Binary search needs a sorted array, so how do we sort one? We'll start with three simple `O(n²)` sorts. All the examples use the same array:

```text
arr = {4, 1, 5, 2, 3}
```

**Basic idea:**

```text
(n - 1) passes
      ↓
in each pass, compare adjacent elements
      ↓
if the left one is larger, swap them
      ↓
the largest element "bubbles up" to the end
```

After pass 1 the **largest** element is in its final place at the end. After pass 2 the second largest is in place, and so on. That's why we need only `n - 1` passes: once `n - 1` elements are in place, the last one is too.

### Trace

Each line compares the pair in `[ ]`. `|` marks the part that's already sorted.

```text
Pass 1 (i = 0)                       Pass 2 (i = 1)
[4  1] 5  2  3   4 > 1  swap         [1  4] 2  3 | 5   1 < 4
 1 [4  5] 2  3   4 < 5                1 [4  2] 3 | 5   4 > 2  swap
 1  4 [5  2] 3   5 > 2  swap          1  2 [4  3]| 5   4 > 3  swap
 1  4  2 [5  3]  5 > 3  swap          1  2  3  4 | 5
 1  4  2  3 | 5                                    swaps = 2
                 swaps = 3

Pass 3 (i = 2)                       Pass 4 (i = 3)
[1  2] 3 | 4  5  1 < 2               [1  2]| 3  4  5   1 < 2
 1 [2  3]| 4  5  2 < 3                1 | 2  3  4  5
 1  2 | 3  4  5                                    swaps = 0
                 swaps = 0

Total swaps = 3 + 2 + 0 + 0 = 5
```

### Why `j < n - i - 1`?

The inner loop compares `arr[j]` with `arr[j + 1]`. Count the comparisons in each pass for `n = 5`:

```text
i = 0  →  4 comparisons  =  n - 0 - 1
i = 1  →  3 comparisons  =  n - 1 - 1
i = 2  →  2 comparisons  =  n - 2 - 1
i = 3  →  1 comparison   =  n - 3 - 1
```

So pass `i` makes `n - i - 1` comparisons:

- the `- 1` is because we look at `j + 1`, so `j` must stop one before the end (otherwise `arr[j + 1]` goes out of bounds);
- the `- i` is because after `i` passes the last `i` elements are already sorted, so there's no need to check them again.

### Code

```java
public class bubbleSort {

    public static void bubbleSortFunc(int arr[], int n) {

        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }
    }

    public static void main(String[] args) {
        int arr[] = {4,1,5,2,3};
        bubbleSortFunc(arr, arr.length);
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

Output:

```text
1 2 3 4 5
```

**Time complexity:** total comparisons are

```text
(n - 1) + (n - 2) + ... + 2 + 1  =  n(n - 1) / 2  =  n²/2 - n/2   →   O(n²)
```

**`TC = O(n²)`**, **`SC = O(1)`** (we sort inside the same array).

### Optimization: stop early if the array is already sorted

Look at pass 3 in the trace: **no swaps at all**. If a whole pass makes no swap, every adjacent pair is already in order, so the array is sorted. Every pass after that is wasted work.

So we keep a flag `isSwapped`. If a pass ends with `isSwapped == false`, we stop.

```java
public static void bubbleSortFunc(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        boolean isSwapped = false;
        for (int j = 0; j < n - 1 - i; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                isSwapped = true;
            }
        }
        if (!isSwapped) {
            break;   // no swap in this pass → array is already sorted
        }
    }
}
```

On `{4, 1, 5, 2, 3}` this stops after pass 3 instead of running pass 4.

The big win is the special case where the array is **already sorted**, e.g. `{1, 2, 3, 4, 5}`. Pass 1 makes `n - 1` comparisons, no swaps, and we stop. That's **`O(n)`** instead of `O(n²)`.

| Case | Without flag | With flag |
| --- | --- | --- |
| Best (already sorted) | `O(n²)` | `O(n)` |
| Worst (reverse sorted) | `O(n²)` | `O(n²)` |

## Selection sort

Split the array into two parts: a **sorted** part on the left and an **unsorted** part on the right.

```text
[  sorted  |  unsorted  ]
      ↑            │
      └── pick the smallest from the unsorted part
          and put it at the end of the sorted part
```

1. At the start, consider the **whole array unsorted**.
2. Find the **smallest** element in the unsorted part.
3. **Swap** it with the **first** element of the unsorted part. Now the sorted part is one element bigger.
4. Repeat `n - 1` times: after `n - 1` smallest elements are placed, the last one is automatically the largest.

### Trace

`|` separates sorted (left) from unsorted (right). `( )` is the smallest element found.

```text
i = 0    | 4 (1) 5  2  3     smallest = 1, swap with 4     swap = 1
           1 | 4  5  2  3

i = 1      1 | 4  5 (2) 3     smallest = 2, swap with 4     swap = 1
           1  2 | 5  4  3

i = 2      1  2 | 5  4 (3)    smallest = 3, swap with 5     swap = 1
           1  2  3 | 4  5

i = 3      1  2  3 |(4) 5     smallest = 4, already first   swap = 0
           1  2  3  4 | 5

Total swaps = 3
```

### Code

```java
public class selectionSort {

    public static void selectionSortFunc(int arr[], int n) {
        for (int i = 0; i < n - 1; i++) {
            int minIndex = i;
            // find the smallest element in the unsorted part arr[i..n-1]
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }

            // put it at the front of the unsorted part
            int temp = arr[i];
            arr[i] = arr[minIndex];
            arr[minIndex] = temp;
        }
    }

    public static void main(String[] args) {
        int arr[] = {4,1,5,2,3};
        selectionSortFunc(arr, arr.length);
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

Output:

```text
1 2 3 4 5
```

(The code swaps even when `minIndex == i`; that just swaps an element with itself, so the array doesn't change. In the trace we counted it as `0` swaps.)

**Time complexity:** to find the smallest, pass `i` always scans the whole unsorted part: `(n - 1) + (n - 2) + ... + 1 = n(n - 1) / 2` comparisons. There is no early exit, so even a sorted array costs the same.

**`TC = O(n²)`** in every case, **`SC = O(1)`**.

:::note[Minimum swaps]
Selection sort does **at most one swap per pass**, so at most `n - 1` swaps in total. Bubble and insertion sort can do up to `n²/2`. When swapping (writing to memory) is expensive, selection sort is the one that **minimizes swaps**.
:::

## Insertion sort

Think of holding **playing cards**. The cards in your hand are already in order. You pick up a new card and slide it into the right place.

```text
 ┌───┐ ┌───┐ ┌───┐       ┌───┐
 │ 1 │ │ 4 │ │ 8 │   ←── │ 2 │  new card
 └───┘ └───┘ └───┘       └───┘
 └──── sorted ────┘

 → 1  2  4  8
```

Insertion sort does exactly this:

1. Treat `arr[0]` as a sorted hand of one card.
2. Take the next element as `curr`.
3. Walk left through the sorted part with `prev`. While `arr[prev] > curr`, **shift** `arr[prev]` one place right to make room.
4. When you find an element `≤ curr` (or run off the left end), drop `curr` into the gap at `prev + 1`.

### Trace

`|` separates sorted (left) from unsorted (right). `_` is the gap made by shifting.

```text
iter 1:  4 | (1) 5  2  3     curr = 1
         prev = 4  →  4 > 1  shift          _  4 | 5  2  3
         prev runs off the left end  → place 1
         1  4 | 5  2  3                      shifts = 1

iter 2:  1  4 | (5) 2  3     curr = 5
         prev = 4  →  4 > 5 ?  no           no change
         1  4  5 | 2  3                      shifts = 0

iter 3:  1  4  5 | (2) 3     curr = 2
         prev = 5  →  5 > 2  shift          1  4  _  5 | 3
         prev = 4  →  4 > 2  shift          1  _  4  5 | 3
         prev = 1  →  1 > 2 ?  no  → place 2
         1  2  4  5 | 3                      shifts = 2

iter 4:  1  2  4  5 | (3)    curr = 3
         prev = 5  →  5 > 3  shift          1  2  4  _  5
         prev = 4  →  4 > 3  shift          1  2  _  4  5
         prev = 2  →  2 > 3 ?  no  → place 3
         1  2  3  4  5                       shifts = 2

Total shifts = 1 + 0 + 2 + 2 = 5
```

Notice bubble sort also needed **5** swaps on this array. That's not a coincidence: both count the number of pairs that are in the wrong order (here `(4,1) (4,2) (4,3) (5,2) (5,3)`), and each swap or shift fixes exactly one of them.

### Code

```java
public class insertionSort {

    public static void insertionSortFunc(int arr[], int n) {
        for (int i = 1; i < n; i++) {
            int curr = arr[i];
            int prev = i - 1;
            // shift bigger elements one step right
            while (prev >= 0 && arr[prev] > curr) {
                arr[prev + 1] = arr[prev];
                prev--;
            }
            // drop curr into the gap
            arr[prev + 1] = curr;
        }
    }

    public static void main(String[] args) {
        int arr[] = {4,1,5,2,3};
        insertionSortFunc(arr, arr.length);
        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }
}
```

Output:

```text
1 2 3 4 5
```

Two details in the `while` condition:

- `prev >= 0` stops us from going past the left end (iter 1 above, where `1` is smaller than everything).
- `arr[prev] > curr` uses `>`, not `>=`, so equal elements are **not** shifted past each other. This is what makes insertion sort **stable** (next section).

**Time complexity:**

- **Worst case** (reverse sorted, e.g. `{5, 4, 3, 2, 1}`): every new element shifts all the way to the front: `1 + 2 + ... + (n - 1) = n(n - 1) / 2` → **`O(n²)`**.
- **Best case** (already sorted): the `while` loop never runs; each element needs one comparison → **`O(n)`**.

**`SC = O(1)`**. Because it's fast when the array is *almost* sorted, insertion sort is often used for small or nearly sorted inputs in practice.

## Stable vs unstable sorting

Sometimes an array has **equal values**. Mark the second `5` as `5'` so we can tell them apart:

```text
arr = | 3 | 5 | 2 | 1 | 5' | 10 |       unsorted, 5 comes before 5'
```

**Stable sort:**

```text
      | 1 | 2 | 3 | 5 | 5' | 10 |       5 is still before 5'
```

Both are `5`, but they kept the **same relative order** as in the unsorted array. A sort that always does this is called **stable**.

**Unstable sort:**

```text
      | 1 | 2 | 3 | 5' | 5 | 10 |       5' jumped ahead of 5
```

The array is still sorted, but the initial order of the equal elements is **not maintained**. A sort that can do this is called **unstable**.

**Why does it matter?** Equal *keys* don't always mean equal *data*. Say you sort students by marks, and they were already in alphabetical order. A stable sort keeps students with the same marks in alphabetical order; an unstable one may shuffle them.

### Why selection sort is unstable

Selection sort swaps elements that are **far apart**, and an element can be thrown over its equal twin:

```text
i = 0    | 5  5' (1)      smallest = 1, swap with 5
           1 | 5' 5       ← 5 was sent to the end, behind 5'
```

The result is sorted, but `5'` now comes before `5`. Bubble and insertion sort only move an element past a **strictly** larger neighbour (`>`), so equal elements never cross each other.

| Stable | Unstable |
| --- | --- |
| Bubble sort | Quick sort |
| Insertion sort | Heap sort |
| Merge sort | Selection sort |
| Counting sort | |

## Summary

| Algorithm | Best | Average | Worst | Space | Stable? | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Linear search | `O(1)` | `O(n)` | `O(n)` | `O(1)` | – | Works on any array |
| Binary search | `O(1)` | `O(log n)` | `O(log n)` | `O(1)` | – | Array **must be sorted** |
| Bubble sort | `O(n)`* | `O(n²)` | `O(n²)` | `O(1)` | Yes | *with the `isSwapped` flag |
| Selection sort | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` | No | Fewest swaps (≤ `n - 1`) |
| Insertion sort | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` | Yes | Fast on nearly sorted data |
