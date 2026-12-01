---
title: Class 4
description: Hashing, HashMap, LinkedHashMap, and two classic HashMap problems.
sidebar:
  order: 40
---

Topics covered:

1. [Hashing](#hashing): hash functions, storing passwords
2. [Map and Set](#map-and-set)
3. [HashMap](#hashmap): put, get, containsKey, remove, keySet
4. [LinkedHashMap](#linkedhashmap)
5. [Problems](#problems): majority element (n/3), valid anagram

## Hashing

**Hashing** means turning a piece of data into another value, often in a completely different format. The thing that does the conversion is called a **hash function**.

You've already seen functions that change a value. Take this one from math:

```text
f(x) = x² + 2

f(2) = 2² + 2 = 6
f(5) = 5² + 2 = 27
```

We put in `2` and got `6` back, so the value changed. A hash function does the same kind of thing, except it can also change the **format**: a word can go in and a number can come out.

**Example:** a toy hash function that adds up the character codes of a word and keeps the last digit (`% 10`).

```text
hash("cat") = ('c' + 'a' + 't') % 10
            = (99 + 97 + 116)   % 10
            = 312 % 10
            = 2
```

The word `"cat"` went in and the number `2` came out. The format changed from text to a number.

### Example: storing passwords

When you sign up for an app, say a **bank app**, you choose a password. The app has to save it somewhere so it can check it the next time you sign in.

If the bank saved the password **as it is** in the database and a hacker got access to that database, the hacker could read every password and log in to anyone's account.

So apps **don't store the password itself**. They store its **hash**:

<figure>
<svg viewBox="0 0 640 170" role="img" aria-label="The password hello123 goes into a hash function, which outputs a long string of letters and digits. Only that hashed string is saved in the database." style="width:100%;max-width:640px;height:auto;font-family:var(--sl-font-system-mono, monospace);">
  <defs>
    <marker id="hs-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="8" markerHeight="8" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="currentColor" />
    </marker>
  </defs>
  <g fill="none" stroke="currentColor" stroke-width="2">
    <rect x="10" y="55" width="130" height="50" rx="6" />
    <rect x="200" y="45" width="150" height="70" rx="10" stroke-width="3" />
    <rect x="410" y="55" width="220" height="50" rx="6" />
    <line x1="140" y1="80" x2="196" y2="80" marker-end="url(#hs-arrow)" />
    <line x1="350" y1="80" x2="406" y2="80" marker-end="url(#hs-arrow)" />
  </g>
  <g fill="currentColor" text-anchor="middle">
    <text x="75" y="86" font-size="16">hello123</text>
    <text x="275" y="76" font-size="15" font-weight="bold">hash</text>
    <text x="275" y="96" font-size="15" font-weight="bold">function</text>
    <text x="520" y="86" font-size="14">27cc6994fc1c01ce…</text>
    <text x="75" y="35" font-size="13" opacity="0.7">password you type</text>
    <text x="520" y="35" font-size="13" opacity="0.7">what the database stores</text>
    <text x="520" y="135" font-size="13" opacity="0.7">a hacker sees only this</text>
  </g>
</svg>
<figcaption>The database keeps only the hash. Seeing <code>27cc6994…</code> doesn't tell a hacker that the password was <code>hello123</code>.</figcaption>
</figure>

When you sign in, the app hashes what you typed and compares it with the stored hash. Same password, same hash, so you're let in. A small change gives a completely different hash:

```text
hello123  →  27cc6994fc1c01ce6659c6bddca9b69c4c6a9418065e612c69d110b3f7b11f8a
hello124  →  0adab7ae55361051e894624d2e8f35438e7193f160c8de94e72190142cb02d12
```

(These are real outputs of a hash function called **SHA-256**.)

## Map and Set

For data structures and algorithms, we don't need to know exactly **how** hashing works inside. What matters is that hashing lets Java give us two very useful data structures: **map** and **set**.

Their operations, like **insert**, **search** and **delete**, are very fast: `O(1)` on average. That's why they show up again and again when we **optimize** a solution.

| Type | Versions in Java |
| --- | --- |
| Map | `HashMap`, `LinkedHashMap`, `TreeMap` |
| Set | `HashSet`, `LinkedHashSet`, `TreeSet` |

This class covers `HashMap` and `LinkedHashMap`.

## HashMap

A **HashMap** stores information as a **table**.

Think of a restaurant menu. Every item has a **name** and a **price**:

<figure>
<svg viewBox="0 0 420 250" role="img" aria-label="A HashMap drawn as a two-column table. Keys are Tea, Pizza, Burger and Coffee. Values are 10, 150, 250 and 150. Keys are unique; the value 150 appears twice." style="width:100%;max-width:420px;height:auto;font-family:var(--sl-font-system-mono, monospace);">
  <g fill="none" stroke="currentColor" stroke-width="2">
    <rect x="40" y="20" width="300" height="200" rx="6" />
    <line x1="190" y1="20" x2="190" y2="220" />
    <line x1="40" y1="60" x2="340" y2="60" stroke-width="3" />
    <line x1="40" y1="100" x2="340" y2="100" />
    <line x1="40" y1="140" x2="340" y2="140" />
    <line x1="40" y1="180" x2="340" y2="180" />
  </g>
  <g fill="currentColor" text-anchor="middle" font-size="16">
    <text x="115" y="46" font-weight="bold">key</text>
    <text x="265" y="46" font-weight="bold">value</text>
    <text x="115" y="86">Tea</text><text x="265" y="86">10</text>
    <text x="115" y="126">Pizza</text><text x="265" y="126">150</text>
    <text x="115" y="166">Burger</text><text x="265" y="166">250</text>
    <text x="115" y="206">Coffee</text><text x="265" y="206">150</text>
  </g>
  <g fill="currentColor" font-size="13" opacity="0.7" text-anchor="middle">
    <text x="115" y="242">unique</text>
    <text x="265" y="242">can repeat</text>
  </g>
</svg>
<figcaption>Food names are the keys, prices are the values. Pizza and Coffee both cost 150, and that's fine.</figcaption>
</figure>

If the price of tea goes up, we **don't add tea again**. We just **update** the price of the tea that's already there. So:

- The food **name** is always **unique**.
- The **price** can be **duplicated** (Pizza and Coffee are both 150).

In a HashMap we call these the **key** and the **value**, and every entry is stored as a **(key, value) pair**:

- **Keys are unique.** Putting an existing key again replaces its value.
- **Values can repeat.**

```java
HashMap<String, Integer> menu = new HashMap<>();
//      ↑ key type  ↑ value type
```

### Operations

| Operation | What it does | Time complexity |
| --- | --- | --- |
| `put(key, value)` | Add a pair. If the key already exists, **replace** its value | `O(1)` |
| `get(key)` | Return the value for `key`, or `null` if the key isn't there | `O(1)` |
| `containsKey(key)` | `true` if `key` exists | `O(1)` |
| `remove(key)` | Delete the pair with this key | `O(1)` |
| `size()` | Number of pairs | `O(1)` |
| `isEmpty()` | `true` if there are no pairs | `O(1)` |
| `containsValue(value)` | `true` if any key has this value | `O(n)` |
| `clear()` | Remove every pair | `O(n)` |
| `keySet()` | All the keys, so we can loop over them | `O(n)` to loop |

`containsValue` is the slow one: keys are hashed, values aren't, so Java has to check every pair.

#### `put()`

Adds a new pair, or updates the value if the key is already there.

```text
menu.put("Tea", 10)    {Tea=10}
menu.put("Pizza", 150) {Tea=10, Pizza=150}
menu.put("Tea", 15)    {Tea=15, Pizza=150}    ← Tea already existed: value replaced, not added twice
```

#### `get()`

Looks up a key and gives back its value.

```text
menu.get("Pizza")  →  150
menu.get("Momo")   →  null     ← no such key
```

:::caution
If the key doesn't exist, `get()` returns `null`. Storing that in an `int` (`int v = hm.get("Momo");`) crashes with a `NullPointerException`. Check with `containsKey()` first, or use `getOrDefault()` (see [Problem 1](#optimized-version-getordefault)).
:::

#### `containsKey()`

Answers "is this key in the map?" with `true` or `false`.

```text
menu.containsKey("Tea")   →  true
menu.containsKey("Momo")  →  false
```

#### `remove()`

Deletes the key **and** its value.

```text
{Tea=15, Pizza=150}  →  menu.remove("Tea")  →  {Pizza=150}
```

### Code

```java
import java.util.*;

public class hashmap {
    public static void main(String[] args) {

        // Create HashMap
        HashMap<String, Integer> hm = new HashMap<>();

        // put() → Insert key-value pairs
        hm.put("Apple", 10);
        hm.put("Banana", 20);
        hm.put("Mango", 30);

        System.out.println("hm after put: " + hm);

        // size()
        System.out.println("Size: " + hm.size()); // 3

        // isEmpty()
        System.out.println("Is map empty? " + hm.isEmpty()); // false

        // get() → Retrieve value by key
        int value = hm.get("Apple");
        System.out.println("Value for Apple: " + value);

        // remove() → Remove key-value pair
        hm.remove("Banana");
        System.out.println("hm after remove: " + hm);

        // containsKey() → Check if key exists
        boolean hasBanana = hm.containsKey("Banana");
        System.out.println("Contains key 'Banana': " + hasBanana);

        // containsValue() → Check if value exists
        boolean hasValue30 = hm.containsValue(30);
        System.out.println("Contains value 30: " + hasValue30);

        // clear()
        hm.clear();

        // check again
        System.out.println("After clear, size: " + hm.size()); // 0
        System.out.println("Is hm empty now? " + hm.isEmpty()); // true

        // put() → Insert key-value pairs
        hm.put("Apple", 10);
        hm.put("Banana", 20);
        hm.put("Mango", 30);

        System.out.println("hm after put: " + hm);

        // Iterate
        Set<String> keys = hm.keySet();
        System.out.println(keys);

        for (String k : keys) {
            System.out.println("key = " + k + ", value = " + hm.get(k));
        }
    }
}
```

Output:

```text
hm after put: {Apple=10, Mango=30, Banana=20}
Size: 3
Is map empty? false
Value for Apple: 10
hm after remove: {Apple=10, Mango=30}
Contains key 'Banana': false
Contains value 30: true
After clear, size: 0
Is hm empty now? true
hm after put: {Apple=10, Mango=30, Banana=20}
[Apple, Mango, Banana]
key = Apple, value = 10
key = Mango, value = 30
key = Banana, value = 20
```

`containsKey("Banana")` is `false` because we removed Banana just before.

### `keySet()`

A HashMap has no index like an array, so we can't write `hm.get(0)`. To visit every pair, we ask for **all the keys** with `keySet()`, loop over them, and use `get(key)` to fetch each value.

```text
hm                       hm.keySet()                 loop
{Apple=10,               [Apple, Mango, Banana]      k = Apple  → hm.get(k) = 10
 Mango=30,      →                              →     k = Mango  → hm.get(k) = 30
 Banana=20}                                          k = Banana → hm.get(k) = 20
```

`keySet()` returns a `Set`, a collection of keys we can loop through like a list. It's a set because keys are unique.

### Why is the output in a different order?

We inserted **Apple, Banana, Mango**, but Java printed **Apple, Mango, Banana**.

**That's not a bug.** A HashMap places each pair according to the **hash of its key**, not according to when it was added. So when you print it, the order looks random (**unordered**). Every pair is still there with the right value; only the order in which they're shown is different.

If the order matters, use a `LinkedHashMap`.

## LinkedHashMap

A **LinkedHashMap** is the **same as a HashMap**: same methods, same `O(1)` operations. The one difference is that it **remembers the insertion order**, so it prints the pairs in the same order you put them in.

```java
import java.util.*;

public class linkedhashmap {
    public static void main(String[] args) {
        HashMap<String, Integer> hm = new HashMap<>();
        LinkedHashMap<String, Integer> lhm = new LinkedHashMap<>();

        hm.put("Tea", 10);      lhm.put("Tea", 10);
        hm.put("Pizza", 150);   lhm.put("Pizza", 150);
        hm.put("Burger", 250);  lhm.put("Burger", 250);
        hm.put("Coffee", 150);  lhm.put("Coffee", 150);

        System.out.println("HashMap:       " + hm);
        System.out.println("LinkedHashMap: " + lhm);
    }
}
```

```text
HashMap:       {Pizza=150, Burger=250, Tea=10, Coffee=150}     ← unordered
LinkedHashMap: {Tea=10, Pizza=150, Burger=250, Coffee=150}     ← same order as inserted
```

**When to use which:** if you only need fast lookups, use `HashMap`. If you also need the output in the order the data was inserted, use `LinkedHashMap`.

## Problems

### Problem 1: Majority element (n/3)

**Problem:** given an integer array of size `n`, find all the elements that appear **more than `⌊n/3⌋` times**.

```text
arr = {1, 3, 2, 5, 1, 3, 1, 5, 1}       n = 9,  n/3 = 3

1 appears 4 times   → 4 > 3  ✔
3 appears 2 times   ✘
2 appears 1 time    ✘
5 appears 2 times   ✘

Answer: 1
```

#### Approach 1: brute force, `O(n²)`

For every element, walk the whole array again and count how many times it appears.

```java
for (int i = 0; i < arr.length; i++) {
    int count = 0;
    for (int j = 0; j < arr.length; j++) {
        if (arr[j] == arr[i]) {
            count++;
        }
    }
    if (count > arr.length / 3) {
        System.out.println(arr[i]);   // careful: prints the same element more than once
    }
}
```

Two nested loops over `n` elements gives **`O(n²)`**. It also counts the same number again every time it shows up.

#### Approach 2: HashMap, `O(n)`

Walk the array **once** and keep a **frequency table** in a HashMap:

- **key** = the number
- **value** = how many times we've seen it so far

For each number: if it's already a key, add 1 to its count. If not, put it in with count `1`. Then loop over the keys and print every key whose count is more than `n/3`.

```java
// Task: Given an integer array of size n,
// find all the elements that appear more than [n/3] times.

import java.util.*;

public class p1 {
    public static void main(String[] args) {
        int arr[] = {1, 3, 2, 5, 1, 3, 1, 5, 1};
        HashMap<Integer, Integer> hm = new HashMap<>();

        // Count the frequency of every element
        for (int i = 0; i < arr.length; i++) {
            if (hm.containsKey(arr[i])) {
                hm.put(arr[i], hm.get(arr[i]) + 1);
            } else {
                hm.put(arr[i], 1);
            }
        }

        // Print the elements that appear more than n/3 times
        Set<Integer> keySet = hm.keySet();
        for (Integer key : keySet) {
            if (hm.get(key) > arr.length / 3) {
                System.out.println(key);   // 1
            }
        }
    }
}
```

#### Trace

```text
 i   arr[i]   in map?   action          hm
 0     1        no      put(1, 1)       {1=1}
 1     3        no      put(3, 1)       {1=1, 3=1}
 2     2        no      put(2, 1)       {1=1, 2=1, 3=1}
 3     5        no      put(5, 1)       {1=1, 2=1, 3=1, 5=1}
 4     1        yes     put(1, 1+1)     {1=2, 2=1, 3=1, 5=1}
 5     3        yes     put(3, 1+1)     {1=2, 2=1, 3=2, 5=1}
 6     1        yes     put(1, 2+1)     {1=3, 2=1, 3=2, 5=1}
 7     5        yes     put(5, 1+1)     {1=3, 2=1, 3=2, 5=2}
 8     1        yes     put(1, 3+1)     {1=4, 2=1, 3=2, 5=2}
```

Then check each key against `n/3 = 3`:

```text
key   count                     > 3 ?
 1      4    ████ ┆               ✔   → print 1
 2      1    █    ┆               ✘
 3      2    ██   ┆               ✘
 5      2    ██   ┆               ✘
             limit = 3
```

**`TC = O(n)`**: one pass to count, and each HashMap operation is `O(1)`. Checking the keys is at most another `n`.
**`SC = O(n)`**: in the worst case every element is different and gets its own key.

#### Optimized version: `getOrDefault()`

`hm.getOrDefault(key, 0)` returns the value for `key` if it exists, otherwise `0`. That replaces the whole `if / else`:

```java
// Count: one line instead of the if / else
for (int i = 0; i < arr.length; i++) {
    hm.put(arr[i], hm.getOrDefault(arr[i], 0) + 1);
}

// Loop over keySet() directly, no extra variable
for (Integer key : hm.keySet()) {
    if (hm.get(key) > arr.length / 3) {
        System.out.println(key);
    }
}
```

```text
First time we see 1:   getOrDefault(1, 0) → 0   →  put(1, 0 + 1)
Next time we see 1:    getOrDefault(1, 0) → 1   →  put(1, 1 + 1)
```

Same logic and same complexity, just shorter.

### Problem 2: Valid anagram

**Problem:** given two strings `s` and `t`, return `true` if `t` is an **anagram** of `s`.

Two words are **anagrams** when both of these hold:

1. They have the **same length**.
2. Every letter appears the **same number of times** in both (same letter frequency).

In other words, one word is just the letters of the other **rearranged**.

```text
"race"  and "care"    → same letters, same counts  → anagram ✔
"aab"   and "aba"     → a×2, b×1 in both           → anagram ✔
"tulip" and "lipid"   → tulip has no second 'i'    → not an anagram ✘
"cat"   and "cats"    → different length           → not an anagram ✘
```

#### Approach

1. If the lengths are different, return `false` right away.
2. Build a frequency map of `s`: each letter → how many times it appears.
3. Walk through `t` and **use up** letters from the map:
   - Letter not in the map (`null`) → `t` has a letter `s` doesn't have enough of → return `false`.
   - Count is `1` → this was the last one, so **remove** the letter.
   - Count is more than `1` → **decrease** it by 1.
4. At the end, if every letter was used up exactly, the map is **empty** → anagram.

```java
// Task: Find Valid Anagram

import java.util.*;

public class p2 {

    public static boolean isAnagram(String s, String t) {

        if (s.length() != t.length()) {
            return false;
        }

        HashMap<Character, Integer> map = new HashMap<>();

        // Frequency of every letter in s
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            map.put(ch, map.getOrDefault(ch, 0) + 1);
        }

        // Use up the letters of t
        for (int i = 0; i < t.length(); i++) {
            char ch = t.charAt(i);
            if (map.get(ch) != null) {
                if (map.get(ch) == 1) {
                    map.remove(ch);
                } else {
                    map.put(ch, map.get(ch) - 1);
                }
            } else {
                return false;
            }
        }
        return map.isEmpty();
    }

    public static void main(String[] args) {
        String s = "tulip";
        String t = "lipid";

        System.out.println(isAnagram(s, t));   // false
    }
}
```

#### Trace 1: `s = "aab"`, `t = "aba"` → `true`

Build the map from `s`:

```text
'a' → {a=1}
'a' → {a=2}
'b' → {a=2, b=1}
```

Use up the letters of `t`:

```text
 t[i]   map.get   action             map
  a       2       2 > 1 → decrease   {a=1, b=1}
  b       1       == 1  → remove     {a=1}
  a       1       == 1  → remove     {}

map.isEmpty() → true   ✔ anagram
```

```text
 s = "aab"               t = "aba"
┌───┬───┐              uses up  a → a: 2 → 1
│ a │ 2 │                       b → b: 1 → gone
├───┼───┤                       a → a: 1 → gone
│ b │ 1 │
└───┴───┘              nothing left → every letter matched
```

#### Trace 2: `s = "tulip"`, `t = "lipid"` → `false`

Both have length 5, so we keep going. Build the map from `s`:

```text
{t=1, u=1, l=1, i=1, p=1}
```

Use up the letters of `t`:

```text
 t[i]   map.get   action             map
  l       1       == 1 → remove      {t=1, u=1, i=1, p=1}
  i       1       == 1 → remove      {t=1, u=1, p=1}
  p       1       == 1 → remove      {t=1, u=1}
  i      null     not there!         → return false  ✘
```

`"tulip"` has only **one** `i`, and we already used it up. `"lipid"` needs a second one, so they can't be anagrams. We stop early without even looking at the last letter.

**`TC = O(n)`**: one pass over `s` and one over `t`, each HashMap operation `O(1)`.
**`SC = O(k)`**, where `k` is the number of **different** letters in `s`. For lowercase English words that's at most 26, so it's effectively `O(1)`.
