# Two-Heap Running Median & Distance Sum (with Lazy Deletion) Usage Guide

A C++ dual-heap data structure (`MedianFinder`) that maintains a dynamic multiset of integers split into a lower half (`left`, max-heap) and an upper half (`right`, min-heap) using **lazy deletion** (`delayed` frequency map + `prune`), supporting **$O(\log N)$ amortized** insertions and arbitrary deletions alongside **$O(1)$** queries for the **running median**, half-sums, and half-counts—ideal for sliding-window median problems and minimizing $\sum \vert{}a_i - x\vert{}$ in **$O(1)$** per query.

---

## Complexity Overview

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **`add(x)`** | $O(\log N)$ | $O(1)$ amortized | Inserts `x` into the appropriate heap, updates counts/sums, and rebalances. |
| **`remove(x)`** | $O(\log N)$ amortized | $O(1)$ | Marks `x` in `delayed`, updates counts/sums immediately, prunes if at heap top, and rebalances. |
| **`prune(heap)`** | $O(\log N)$ amortized | $O(1)$ | Pops logically deleted elements from the top of `heap` so `.top()` is always valid. |
| **`balance()`** | $O(\log N)$ amortized | $O(1)$ | Enforces `leftSize == rightSize` or `leftSize == rightSize + 1` and prunes exposed tops. |
| **`median()`** | $O(1)$ | $O(1)$ | Returns the exact median as `double` (lower median is always `left.top()`). |
| **`leftSum()` / `rightSum()`** | $O(1)$ | $O(1)$ | Returns the `long long` sum of active elements in the lower or upper half. |
| **`leftCount()` / `rightCount()`** | $O(1)$ | $O(1)$ | Returns the number of active elements in the lower or upper half. |

*(Total space complexity is $O(N)$ across $N$ inserted elements.)*

---

## Implementation

```cpp
#include <queue>
#include <vector>
#include <unordered_map>

using namespace std;

struct MedianFinder {
    priority_queue<int> left;
    priority_queue<int, vector<int>, greater<int>> right;
    unordered_map<int, int> delayed;

    int leftSize = 0, rightSize = 0;
    long long sumLeft = 0, sumRight = 0;

    // Helper to clean up logically deleted elements at the top of a heap
    template <typename T>
    void prune(T& heap) {
        while (!heap.empty()) {
            int num = heap.top();
            if (delayed.count(num)) {
                if (--delayed[num] == 0) {
                    delayed.erase(num);
                }
                heap.pop();
            } else {
                break;
            }
        }
    }

    void balance() {
        if (leftSize > rightSize + 1) {
            int x = left.top();
            left.pop();
            sumLeft -= x;
            leftSize--;

            right.push(x);
            sumRight += x;
            rightSize++;

            prune(left); // Expose the next valid top element
        } else if (rightSize > leftSize) {
            int x = right.top();
            right.pop();
            sumRight -= x;
            rightSize--;

            left.push(x);
            sumLeft += x;
            leftSize++;

            prune(right); // Expose the next valid top element
        }
    }

    void add(int x) {
        if (left.empty() || x <= left.top()) {
            left.push(x);
            sumLeft += x;
            leftSize++;
        } else {
            right.push(x);
            sumRight += x;
            rightSize++;
        }
        balance();
    }

    void remove(int x) {
        // Assumes x is guaranteed to exist in the structure
        delayed[x]++;

        if (x <= left.top()) {
            sumLeft -= x;
            leftSize--;
            if (x == left.top()) {
                prune(left);
            }
        } else {
            sumRight -= x;
            rightSize--;
            if (!right.empty() && x == right.top()) {
                prune(right);
            }
        }
        balance();
    }

    double median() {
        if (leftSize == rightSize)
            return ((long long)left.top() + right.top()) / 2.0;
        return left.top();
    }

    long long leftSum() const { return sumLeft; }
    long long rightSum() const { return sumRight; }

    int leftCount() const { return leftSize; }
    int rightCount() const { return rightSize; }
};
```

---

## Usage

### 1. Add, Remove & Query Running Median
```cpp
MedianFinder mf;
mf.add(5);
mf.add(15);
mf.add(1);
mf.add(3);

// Active sorted elements: [1, 3 | 5, 15]
double med1 = mf.median();     // (3 + 5) / 2.0 = 4.0

mf.remove(15);
// Active sorted elements: [1, 3 | 5]
double med2 = mf.median();     // 3.0
int lowerMed = mf.left.top();  // 3 (always the integer/lower median)
```

### 2. Compute Minimum Cost to Make All Active Elements Equal ($\sum \vert{}a_i - m\vert{}$)
Because `left` holds all active elements $\le m$ and `right` holds all active elements $\ge m$ (where $m = \text{left.top()}$), the minimum total absolute deviation is computed in **$O(1)$**:
```cpp
long long m = mf.left.top();
long long minCost = (m * mf.leftCount() - mf.leftSum())
                  + (mf.rightSum() - m * mf.rightCount());
```

---

## Complete Example (Sliding Window Median & Equalization Cost)

```cpp
#include <bits/stdc++.h>
using namespace std;

// Paste MedianFinder struct here

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    vector<int> a = {2, 4, 3, 5, 8, 1, 2, 1};
    int k = 3;
    MedianFinder mf;

    for (int i = 0; i < (int)a.size(); i++) {
        mf.add(a[i]);
        if (i >= k) {
            mf.remove(a[i - k]);
        }
        if (i >= k - 1) {
            long long m = mf.left.top();
            long long cost = (m * mf.leftCount() - mf.leftSum())
                           + (mf.rightSum() - m * mf.rightCount());
            cout << "Window end " << i
                 << " | Lower Median: " << m
                 << " | Min L1 Cost: " << cost << "\n";
        }
    }

    return 0;
}
```

---

## Important Notes

1. **Valid Heap Tops Invariant:** Thanks to `prune(left)` and `prune(right)` inside `remove()` and `balance()`, `left.top()` and `right.top()` are always guaranteed to be active (non-deleted) elements whenever `leftCount() > 0` or `rightCount() > 0`.
2. **Only Remove Present Elements:** `remove(x)` assumes `x` currently exists in the active multiset (`leftCount() + rightCount() >= 1`). Calling `remove(x)` on an element not present will corrupt `leftSize`/`rightSize` and `sumLeft`/`sumRight`.
3. **Non-Empty Requirement:** Never call `median()` or read `left.top()` when `leftCount() == 0` (e.g., before any `add(x)` or after removing all elements).
4. **64-Bit Elements (`long long`):** If values exceed $2 \times 10^9$, change `int` to `long long` in `left`, `right`, `delayed`, `add(long long x)`, `remove(long long x)`, and `balance()`.
5. **Anti-Hash Safety on Codeforces:** If inputs are adversarial and `delayed` experiences hash collisions, supply a custom `splitmix64` hash to `unordered_map<int, int, CustomHash>` or call `delayed.reserve(N)`.