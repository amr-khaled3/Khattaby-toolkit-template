# Dual-BIT Range-Update & Range-Sum Fenwick Tree Usage Guide

A C++ **Dual Binary Indexed Tree** (`FenwickTree`) maintaining two internal Fenwick arrays (`bit1` and `bit2`) to support both **$O(\log N)$ range additions** (`add(l, r, val)`) and **$O(\log N)$ range sum queries** (`query(l, r)`) over **0-indexed** arrays without the memory or constant-factor overhead of a Lazy Segment Tree.

---

## Complexity Overview

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **`FenwickTree(n)`** | $O(N)$ | $O(N)$ | Initializes two zero-filled internal BITs (`bit1`, `bit2`) of size `n + 2`. |
| **`FenwickTree(a)`** | $O(N \log N)$ | $O(N)$ | Initializes the Dual BIT from `vector<ll> a` (`0..n-1`). |
| **`add(l, r, val)`** | $O(\log N)$ | $O(1)$ | Adds `val` to every element in the **0-based inclusive** range $[l, r]$ (`no-op` if $l > r$). |
| **`add(idx, val)`** | $O(\log N)$ | $O(1)$ | Adds `val` to single **0-indexed** element `a[idx]` (delegates to `add(idx, idx, val)`). |
| **`query(idx)`** | $O(\log N)$ | $O(1)$ | Returns prefix sum $\sum_{i=0}^{\text{idx}} a[i]$ (`0` if `idx < 0`). |
| **`query(l, r)`** | $O(\log N)$ | $O(1)$ | Returns **0-based inclusive** range sum $\sum_{i=l}^{r} a[i]$ (`0` if $l > r$). |

---

## Implementation

```cpp
using ll = long long;

struct FenwickTree {
    int n;
    vector<ll> bit1, bit2;

    FenwickTree(int n) : n(n), bit1(n + 2, 0), bit2(n + 2, 0) {}

    FenwickTree(const vector<ll>& a) : FenwickTree((int)a.size()) {
        for (int i = 0; i < n; i++) {
            add(i, i, a[i]);
        }
    }

    void add(vector<ll>& bit, int idx, ll val) {
        for (; idx <= n; idx += idx & -idx) {
            bit[idx] += val;
        }
    }

    ll query(const vector<ll>& bit, int idx) const {
        ll res = 0;
        for (; idx > 0; idx -= idx & -idx) {
            res += bit[idx];
        }
        return res;
    }

    void add(int l, int r, ll val) {
        if (l > r) return;
        l++, r++;
        add(bit1, l, val);
        add(bit1, r + 1, -val);
        add(bit2, l, val * (l - 1));
        add(bit2, r + 1, -val * r);
    }

    void add(int idx, ll val) {
        add(idx, idx, val);
    }

    ll query(int idx) const {
        if (idx < 0) return 0;
        idx++;
        return idx * query(bit1, idx) - query(bit2, idx);
    }

    ll query(int l, int r) const {
        if (l > r) return 0;
        return query(r) - query(l - 1);
    }
};
```

---

## Usage

### 1. Initialize from Size or Existing Array (0-Indexed)
```cpp
vector<ll> a = {1, 2, 3, 4, 5};
FenwickTree bit(a);

// Or start with n zeros:
// FenwickTree bit(5);
```

### 2. Range Additions & Range Sum Queries (0-Based Inclusive)
All public methods (`add` and `query`) take **0-based inclusive** indices $[l, r]$:
```cpp
// Add +10 to indices [1, 3] -> array becomes {1, 12, 13, 14, 5}
bit.add(1, 3, 10);

ll rangeSum = bit.query(0, 2); // 1 + 12 + 13 = 26
ll prefSum  = bit.query(3);    // 1 + 12 + 13 + 14 = 40

// Point update: add -5 to index 2 -> array becomes {1, 12, 8, 14, 5}
bit.add(2, -5);
```

---

## Complete Example

```cpp
#include <bits/stdc++.h>
using namespace std;

// Paste ll and FenwickTree struct here

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n = 6;
    vector<ll> initial = {2, 4, 1, 5, 3, 7};
    FenwickTree bit(initial);

    // 1. Query initial sum on [1, 4] -> 4 + 1 + 5 + 3 = 13
    cout << "Initial sum [1..4]: " << bit.query(1, 4) << "\n";

    // 2. Range add +3 on [2, 5] -> {2, 4, 4, 8, 6, 10}
    bit.add(2, 5, 3);

    // 3. Query updated sum on [1, 4] -> 4 + 4 + 8 + 6 = 22
    cout << "Updated sum [1..4]: " << bit.query(1, 4) << "\n";

    return 0;
}
```

---

## Important Notes

1. **Mathematical Formula Behind Dual BIT:** Maintaining two difference arrays $D_1$ (`bit1`) and $D_2$ (`bit2`) allows expressing the 1-based prefix sum $P(k) = \sum_{i=1}^{k} a_i$ as:
   $$P(k) = k \sum_{i=1}^{k} D_1[i] - \sum_{i=1}^{k} D_2[i]$$
   Adding `val` on 1-based $[l, r]$ adds `+val` at $l$ and `-val` at $r + 1$ in `bit1`, and `+val * (l - 1)` at $l$ and `-val * r` at $r + 1$ in `bit2`.
2. **Extra Padding (`n + 2`) Prevents Out-of-Bounds at `r = n - 1`:** When `r == n - 1`, `r++` becomes `n`, so `r + 1 == n + 1`. Allocating `bit1(n + 2, 0)` and `bit2(n + 2, 0)` ensures `add(bit1, r + 1, ...)` never accesses out of bounds (`add` checks `idx <= n`).
3. **128-Bit Overflow Guard (`__int128`):** Because `query(idx)` computes `idx * query(bit1, idx)`, intermediate products can approach $N^2 \cdot |val| \approx 10^{10} \cdot 10^9 = 10^{19}$ (exceeding 64-bit `long long` max $\approx 9.22 \times 10^{18}$ when $N \ge 10^5$ and cumulative range updates exceed $10^{13}$). Cast to `(__int128)idx * query(bit1, idx) - query(bit2, idx)` if values or updates are very large.
4. **Supported Operations vs. Lazy Segment Tree:** Dual BIT supports **invertible** range updates (`+val` / `-val`) and **sum** queries with roughly 3× faster runtime than a Lazy Segment Tree. For **non-invertible** updates (e.g., range assignment `a[i] = val`) or **range min/max** queries, use a Lazy Segment Tree instead.