# Bitwise Binary Trie (`BinaryTrie`) Usage Guide

A C++ **Bitwise Binary Trie** (`BinaryTrie`) storing non-negative integers bit-by-bit from the most significant bit (`MAX_BIT`) down to bit `0`, supporting **$O(\text{MAX\_BIT})$** multiset insertions (`insert`), safe deletions (`remove`), exact multiplicity lookups (`count`), **maximum/minimum XOR** queries (`maxXor`, `minXor`), and counting elements satisfying **$(x \oplus y) < k$** (`queryTrie`).

---

## Complexity Overview

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **`insert(num)`** | $O(\text{MAX\_BIT})$ | $O(\text{MAX\_BIT})$ | Inserts one copy of `num` and increments `cnt` along the root-to-leaf path. |
| **`remove(num)`** | $O(\text{MAX\_BIT})$ | $O(1)$ | Decrements `cnt` along the path if `num` exists (`false` no-op if absent). |
| **`count(num)`** | $O(\text{MAX\_BIT})$ | $O(1)$ | Returns the exact multiplicity of `num` currently in the trie. |
| **`maxXor(num)`** | $O(\text{MAX\_BIT})$ | $O(1)$ | Returns $\max_{y \in T} (\text{num} \oplus y)$, or `-1` if the trie is empty. |
| **`minXor(num)`** | $O(\text{MAX\_BIT})$ | $O(1)$ | Returns $\min_{y \in T} (\text{num} \oplus y)$, or `-1` if the trie is empty. |
| **`queryTrie(x, k)`** | $O(\text{MAX\_BIT})$ | $O(1)$ | Counts elements $y \in T$ (with multiplicity) satisfying $(x \oplus y) < k$. |

*(Total space complexity is $O(N \cdot \text{MAX\_BIT})$ across $N$ inserted integers.)*

---

## Implementation

```cpp
using LL = long long;
using ULL = unsigned long long;

struct BinaryTrie {
    // Use 30 for non-negative 32-bit ints (0 <= x < 2^31)
    // Use 62 for non-negative 64-bit ints (0 <= x < 2^63)
    static constexpr int MAX_BIT = 30;

    struct Node {
        int child[2] = {-1, -1};
        int cnt = 0;
    };

    vector<Node> nodes;

    BinaryTrie(int expected_insertions = 0) {
        if (expected_insertions > 0) {
            nodes.reserve(expected_insertions * (MAX_BIT + 1) + 1);
        }
        nodes.emplace_back(); // root at index 0
    }

    // Returns how many copies of `num` are currently in the trie
    int count(LL num) const {
        if (num < 0) return 0;
        int curr = 0;
        for (int i = MAX_BIT; i >= 0; i--) {
            int bit = (ULL(num) >> i) & 1ULL;
            int nxt = nodes[curr].child[bit];
            if (nxt == -1 || nodes[nxt].cnt == 0) {
                return 0;
            }
            curr = nxt;
        }
        return nodes[curr].cnt;
    }

    void insert(LL num) {
        int curr = 0;
        nodes[curr].cnt++;
        for (int i = MAX_BIT; i >= 0; i--) {
            int bit = (ULL(num) >> i) & 1ULL;
            if (nodes[curr].child[bit] == -1) {
                nodes[curr].child[bit] = (int)nodes.size();
                nodes.emplace_back();
            }
            curr = nodes[curr].child[bit];
            nodes[curr].cnt++;
        }
    }

    // Safely removes one instance of `num` (no-op if `num` is not present)
    bool remove(LL num) {
        if (count(num) == 0) return false;

        int curr = 0;
        nodes[curr].cnt--;
        for (int i = MAX_BIT; i >= 0; i--) {
            int bit = (ULL(num) >> i) & 1ULL;
            curr = nodes[curr].child[bit];
            nodes[curr].cnt--;
        }
        return true;
    }

    // Maximum value of (num ^ y) for y in trie (-1 if trie is empty)
    LL maxXor(LL num) const {
        if (nodes[0].cnt == 0) return -1;

        int curr = 0;
        LL res = 0;
        for (int i = MAX_BIT; i >= 0; i--) {
            int bit = (ULL(num) >> i) & 1ULL;
            int want = 1 - bit;
            int nxt = nodes[curr].child[want];
            if (nxt != -1 && nodes[nxt].cnt > 0) {
                res |= (1LL << i);
                curr = nxt;
            } else {
                curr = nodes[curr].child[bit];
            }
        }
        return res;
    }

    // Minimum value of (num ^ y) for y in trie (-1 if trie is empty)
    LL minXor(LL num) const {
        if (nodes[0].cnt == 0) return -1;

        int curr = 0;
        LL res = 0;
        for (int i = MAX_BIT; i >= 0; i--) {
            int bit = (ULL(num) >> i) & 1ULL;
            int nxt = nodes[curr].child[bit];
            if (nxt != -1 && nodes[nxt].cnt > 0) {
                curr = nxt;
            } else {
                res |= (1LL << i);
                curr = nodes[curr].child[1 - bit];
            }
        }
        return res;
    }

    // Count of numbers y in the trie such that (x ^ y) < k
    LL queryTrie(LL x, LL k) const {
        if (nodes[0].cnt == 0 || k <= 0) return 0;

        // If k exceeds all representable values in [0, 2^(MAX_BIT+1) - 1]
        if (ULL(k) >= (1ULL << (MAX_BIT + 1))) {
            return nodes[0].cnt;
        }

        int cur = 0;
        LL res = 0;
        for (int i = MAX_BIT; i >= 0; i--) {
            if (cur == -1 || nodes[cur].cnt == 0) break;

            int xb = (ULL(x) >> i) & 1ULL;
            int kb = (ULL(k) >> i) & 1ULL;

            if (kb == 1) {
                int same = nodes[cur].child[xb];
                if (same != -1) {
                    res += nodes[same].cnt;
                }
                cur = nodes[cur].child[xb ^ 1];
            } else {
                cur = nodes[cur].child[xb];
            }
        }
        return res;
    }
};
```

---

## Usage

### 1. Multiset Insert, Delete & Max/Min XOR Queries
```cpp
BinaryTrie bt;
bt.insert(3);  // 0011
bt.insert(10); // 1010
bt.insert(5);  // 0101

LL bestMax = bt.maxXor(6); // 6 ^ 10 = 12
LL bestMin = bt.minXor(6); // 6 ^ 5  = 3

bt.remove(10);             // true; 10 is now removed
LL newMax  = bt.maxXor(6); // 6 ^ 5  = 3
```

### 2. Count Subarrays with XOR Less Than $K$ (`queryTrie`)
Maintain prefix XOR `pref = a[0] ^ ... ^ a[i]` (inserting `0` initially) and add `bt.queryTrie(pref, k)` before `bt.insert(pref)`:
```cpp
// Count y in trie with (x ^ y) < k
LL lessThan8  = bt.queryTrie(6, 8); // Counts y with (6 ^ y) < 8
LL atMost8    = bt.queryTrie(6, 9); // Inclusive bound (x ^ y) <= 8 -> pass k + 1
```

---

## Complete Example

```cpp
#include <bits/stdc++.h>
using namespace std;

// Paste LL and BinaryTrie struct here

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    vector<LL> a = {4, 1, 2, 7};
    LL k = 6;

    BinaryTrie bt;
    bt.insert(0); // Empty prefix XOR

    LL prefXor = 0;
    LL subarraysLessThanK = 0;
    LL maxSubarrayXor = 0;

    for (LL x : a) {
        prefXor ^= x;
        subarraysLessThanK += bt.queryTrie(prefXor, k);
        maxSubarrayXor = max(maxSubarrayXor, bt.maxXor(prefXor));
        bt.insert(prefXor);
    }

    cout << "Max subarray XOR: " << maxSubarrayXor << "\n";          // 7 ({4, 1, 2})
    cout << "Subarrays with XOR < " << k << ": " << subarraysLessThanK << "\n"; // 6

    return 0;
}
```

---

## Important Notes

1. **Bit-Width Configuration (`MAX_BIT`):**
   * Set `MAX_BIT = 30` for non-negative `int` values ($0 \le x < 2^{31}$).
   * Set `MAX_BIT = 62` for non-negative `long long` values ($0 \le x < 2^{63}$).
   * In `queryTrie(x, k)`, ensure `k < (1LL << (MAX_BIT + 1))`—if `k` can exceed the maximum representable `(MAX_BIT + 1)`-bit integer (e.g., `k >= (1LL << 31)` when `MAX_BIT = 30`), every element satisfies `(x ^ y) < k`, so return `root->cnt` immediately.
2. **Array-Backed Pool Alternative for Tight Memory / Time Limits:** Allocating individual `new Node()` objects on the heap works well up to $N \approx 2 \times 10^5$ (`MAX_BIT = 30`), using $\sim 150\text{ MB}$. If $N \ge 3 \times 10^5$ or `MAX_BIT = 62` under a $256\text{ MB}$ limit, replace pointer nodes with a flat static/vector node pool (`int ch[MAX_NODES][2], cnt[MAX_NODES]`) to cut memory usage by $3\times$ and speed up traversal.
3. **Zero-Count Branch Checks:** Notice both `maxXor` and `minXor` check `curr->child[...]->cnt > 0` (not just pointer non-null), ensuring soft-deleted nodes (`cnt == 0`) are never traversed.