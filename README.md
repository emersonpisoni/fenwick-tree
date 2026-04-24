# Fenwick Tree

A study implementation of the Fenwick Tree (also known as **Binary Indexed Tree**, or **BIT**) in Kotlin, including the classic variant for **range update / point query**.

---

## The problem

Given an array of `n` numbers, support these two operations efficiently:

- **`update(i, delta)`** — add `delta` to position `i`
- **`prefixSum(i)`** — return the sum of elements from `0` to `i`

Naive approaches force a bad trade-off:

| Approach | `update` | `prefixSum` |
|----------|----------|-------------|
| Plain array | O(1) | O(n) |
| Precomputed prefix sums | O(n) | O(1) |

When updates and queries are interleaved, neither is good enough. The Fenwick Tree (proposed by Peter Fenwick, 1994) provides **both operations in O(log n)** using a single auxiliary array of size `n`.

---

## The core intuition

Instead of storing individual elements, each position in the auxiliary array stores a **partial sum of an interval whose length is a power of 2**. The binary representation of the index decides which interval that position covers.

Using **1-based indexing**, position `i` stores the sum of the last `lowbit(i)` elements ending at `i`, where `lowbit(i)` is the lowest set bit of `i`.

```
i = 1 (0001) → lowbit = 1 → covers [1..1]   (1 element)
i = 2 (0010) → lowbit = 2 → covers [1..2]   (2 elements)
i = 3 (0011) → lowbit = 1 → covers [3..3]   (1 element)
i = 4 (0100) → lowbit = 4 → covers [1..4]   (4 elements)
i = 5 (0101) → lowbit = 1 → covers [5..5]   (1 element)
i = 6 (0110) → lowbit = 2 → covers [5..6]   (2 elements)
i = 7 (0111) → lowbit = 1 → covers [7..7]   (1 element)
i = 8 (1000) → lowbit = 8 → covers [1..8]   (8 elements)
```

Visually (each bar is the interval covered by one position):

```
index:   1   2   3   4   5   6   7   8
        [■] [■] [■] [■] [■] [■] [■] [■]
        [■■■■■] [■] [■■■■■] [■] [■■■■■]
        [■■■■■■■■■■■■■] [■■■■■■■■■■■■■]
        [■■■■■■■■■■■■■■■■■■■■■■■■■■■■■]
```

---

## The `lowbit` trick

```
lowbit(i) = i and (-i)
```

This isolates the rightmost set bit. It works because in two's complement, `-i` equals `~i + 1`, which flips every bit below the lowest set bit while keeping that bit set.

Example: `i = 12 = 01100` → `-i = 10100` → `i and -i = 00100 = 4`

---

## How the two operations use `lowbit`

### `prefixSum(i)` — sum of `[1..i]`

Start at `i` and repeatedly **strip** the lowest set bit until `i` reaches 0, accumulating `tree[i]` at each step:

```
prefixSum(7):  tree[7] + tree[6] + tree[4]
               (7 → 6 → 4 → 0, removing lowbit each step)
```

Each iteration turns off one bit — at most **log₂(n) iterations**.

### `update(i, delta)` — add `delta` to position `i`

Start at `i` and repeatedly **add** the lowest set bit, updating each position until going past the array end:

```
update(3):  tree[3] += delta; tree[4] += delta; tree[8] += delta
            (3 → 4 → 8 → 16, adding lowbit each step)
```

Also **O(log n)**.

The two paths are **dual**: `prefixSum` walks "down" through intervals that together cover `[1..i]`; `update` walks "up" through every aggregate that includes position `i`.

---

## Complexity comparison

| Structure | `update` | `rangeSum` | Memory |
|-----------|----------|------------|--------|
| Fenwick Tree | O(log n) | O(log n) | O(n) |
| Segment Tree | O(log n) | O(log n) | O(4n) |
| Plain prefix sums | O(n) | O(1) | O(n) |

**When to prefer Fenwick over Segment Tree?**
- Significantly shorter code, smaller constant factor in practice
- Lower memory footprint
- Limitation: only works well with **invertible operations** (sum, XOR). For min/max, Segment Tree is more natural, since `rangeSum` relies on subtracting two prefix sums

---

## Range update / point query variant

The classic basic Fenwick Tree handles **point update + range query**. Swapping these — **range update + point query** — is solvable with the same structure plus one insight: the **difference array**.

Given an array `a`, define:

```
d[i] = a[i] - a[i-1]   (with a[0] = 0)
```

Then:

```
a[i] = d[1] + d[2] + ... + d[i] = prefixSum(d, i)
```

That is, **`a[i]` equals the prefix sum of `d` up to `i`**.

When you add `delta` to every `a[j]` for `j` in `[l..r]`, only **two** values of `d` change:

```
d[l]   += delta    (a[l] grew but a[l-1] didn't)
d[r+1] -= delta    (a[r+1] didn't change but a[r] grew)
```

All other `d[i]` stay the same inside the range, because the gap between neighbors is preserved.

So the variant maps to the basic BIT cleanly:

| Desired operation | Implementation on BIT of `d` | Cost |
|---|---|---|
| `rangeUpdate(l, r, delta)` | `bit.update(l, delta); bit.update(r+1, -delta)` | O(log n) |
| `pointQuery(i)` | `bit.prefixSum(i)` | O(log n) |

Both stay **O(log n)** regardless of range width.

---

## Code walkthrough

### Basic BIT — [src/FenwickTree.kt](src/FenwickTree.kt)

```kotlin
private val tree = LongArray(size + 1)
```

**Why `size + 1`?** The BIT is **1-indexed**. Slot `0` exists but is never used — it is only a "sentinel" that keeps the arithmetic simple. With 0-based indexing, `lowbit(0) = 0` would cause an infinite loop in `update` (since `i += 0` never advances).

**Why `Long`?** Accumulated sums overflow `Int` easily (e.g. 10⁵ elements of value 10⁵ already exceeds 2³¹). `Long` is the defensive choice.

Each `tree[i]` stores the **sum of an interval** of length `lowbit(i)` ending at `i`:

```
tree[6] (6 = 110, lowbit = 2) holds a[5] + a[6]
tree[8] (8 = 1000, lowbit = 8) holds a[1] + a[2] + ... + a[8]
```

#### `update`

```kotlin
var i = index
while (i <= size) {
    tree[i] += delta
    i += i and -i
}
```

The core question: *"when `a[index]` changes, which tree positions must be updated?"*
Answer: **every position whose interval contains `index`** — and there are exactly O(log n) of them.

`i += i and -i` jumps to the **next ancestor**. Since `i and -i = lowbit(i)`, each addition promotes `i` to the next node that still covers the original position.

Walkthrough — `update(3, +1)` with `size = 8`:

```
i=3 (011):  tree[3] += 1   (interval [3..3])
            lowbit=1, i = 4
i=4 (100):  tree[4] += 1   (interval [1..4] — contains 3 ✓)
            lowbit=4, i = 8
i=8 (1000): tree[8] += 1   (interval [1..8] — contains 3 ✓)
            lowbit=8, i = 16 > 8, stop
```

Three updates — exactly `log₂(8) = 3`.

#### `prefixSum`

```kotlin
var i = index
var sum = 0L
while (i > 0) {
    sum += tree[i]
    i -= i and -i
}
```

The dual question: *"how do I decompose `[1..index]` into already-computed chunks?"*

`i -= i and -i` **clears the lowest set bit**, jumping to the start of the next precomputed chunk on the left.

Walkthrough — `prefixSum(7)`:

```
i=7 (111): sum += tree[7]   (interval [7..7])
           lowbit=1, i = 6
i=6 (110): sum += tree[6]   (interval [5..6])
           lowbit=2, i = 4
i=4 (100): sum += tree[4]   (interval [1..4])
           lowbit=4, i = 0, stop
```

The three intervals `[7..7]`, `[5..6]`, `[1..4]` perfectly tile `[1..7]`. **Each `1` bit in `i` picks one chunk of the decomposition.**

#### `rangeSum`

```kotlin
return prefixSum(right) - prefixSum(left - 1)
```

A straightforward application of `sum[l..r] = sum[1..r] - sum[1..l-1]`. This subtraction is precisely why Fenwick Trees need an **invertible** operation.

---

### Range update / point query — [src/RangeUpdateFenwick.kt](src/RangeUpdateFenwick.kt)

```kotlin
fun rangeUpdate(left: Int, right: Int, delta: Long) {
    bit.update(left, delta)
    if (right + 1 <= size) {
        bit.update(right + 1, -delta)
    }
}

fun pointQuery(index: Int): Long = bit.prefixSum(index)
```

The whole variant is just **two point updates** (on the difference array) plus **one prefix-sum query** — delegated entirely to the basic BIT. The `if (right + 1 <= size)` guard handles the edge case where the range extends to the end of the array and there is no `r+1` to subtract at.

---

## Running the demo

Prerequisites: Kotlin and Java.

```bash
kotlinc src/FenwickTree.kt src/RangeUpdateFenwick.kt src/Demo.kt -include-runtime -d fenwick.jar
java -jar fenwick.jar
```

Expected output:

```
Initial array: [0, 0, 0, 0, 0, 0, 0, 0]
After +3 on [2..5]: [0, 3, 3, 3, 3, 0, 0, 0]
After +10 on [4..8]: [0, 3, 3, 13, 13, 10, 10, 10]
After -1 on [1..3]: [-1, 2, 2, 13, 13, 10, 10, 10]
Value at a[5]: 13
```

---

## One-line summary

> A Fenwick Tree is an array where each slot stores a **power-of-two-sized aggregate**, and the **bits of the index** tell you exactly which aggregate to read and how to hop between them — climbing up to update, stepping down to query.
