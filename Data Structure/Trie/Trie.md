# Upsert Autocomplete & Frequency-Tracking Prefix Trie Usage Guide

An updated dynamic C++ **Prefix Tree (Trie)** (`Trie`) with **upsert semantics** (`insert(s, freq)` cleanly overwrites or removes existing frequencies) and **root-level tracking** (`root->prefix`, `root->bestWord`, `root->bestFreq`), supporting **$O(\vert{}S\vert{} \cdot \Sigma)$** frequency updates and deletions alongside **$O(\vert{}S\vert{})$** global (`query("")`) and prefix (`query(s)`) autocomplete queries.

---

## Complexity Overview

| Operation | Time Complexity | Space Complexity | Notes |
| :--- | :--- | :--- | :--- |
| **`insert(s, freq)`** | $O(\Vert{}S\Vert{})$ (new) / $O(\Vert{}S\Vert{} \cdot \Sigma)$ (update) | $O(\Vert{}S\Vert{} \cdot \Sigma)$ | Inserts `s` with frequency `freq`, updates `s` if already present, or removes `s` if `freq <= 0`. |
| **`remove(s)`** | $O(\Vert{}S\Vert{} \cdot \Sigma)$ | $O(\Vert{}S\Vert{})$ | Deletes `s`, frees nodes with `prefix == 0`, and recomputes `bestWord` bottom-up up to `root`. |
| **`query(s)`** | $O(\Vert{}S\Vert{})$ | $O(1)$ | Returns `{bestWord, bestFreq}` for prefix `s` (pass `""` for the global best word across the entire Trie). |
| **`countWordsEqualTo(s)`** | $O(\Vert{}S\Vert{})$ | $O(1)$ | Returns `1` if `s` is currently active in the Trie, `0` otherwise. |
| **`countWordsStartingWith(s)`** | $O(\Vert{}S\Vert{})$ | $O(1)$ | Returns total active words starting with `s` (pass `""` for total words in the Trie). |

---

## Implementation

```cpp
using LL = long long;

struct Trie {
    struct Node {
        Node *ch[26];
        int endCount;
        int endFreq;
        int prefix;

        int bestFreq;
        string bestWord;

        Node() {
            memset(ch, 0, sizeof ch);
            endCount = 0;
            endFreq = 0;
            prefix = 0;
            bestFreq = 0;
            bestWord = "";
        }
    };

    Node *root = new Node();

    bool isBetter(const string &candWord, int candFreq, const string &curWord, int curFreq) const {
        if (candFreq == 0) return false;
        if (candFreq != curFreq) return candFreq > curFreq;
        return curWord.empty() || candWord < curWord;
    }

    void recomputeBest(Node *node, const string &currentPrefix) {
        node->bestFreq = 0;
        node->bestWord = "";

        if (node->endCount > 0) {
            node->bestFreq = node->endFreq;
            node->bestWord = currentPrefix;
        }

        for (int i = 0; i < 26; i++) {
            Node *child = node->ch[i];
            if (child && isBetter(child->bestWord, child->bestFreq, node->bestWord, node->bestFreq)) {
                node->bestFreq = child->bestFreq;
                node->bestWord = child->bestWord;
            }
        }
    }

    // Inserts s with frequency `freq` (if s already exists, updates its frequency cleanly)
    void insert(const string &s, int freq) {
        if (freq <= 0) {
            remove(s);
            return;
        }
        if (countWordsEqualTo(s) > 0) {
            remove(s);
        }

        Node *cur = root;
        cur->prefix++;
        if (isBetter(s, freq, cur->bestWord, cur->bestFreq)) {
            cur->bestFreq = freq;
            cur->bestWord = s;
        }

        for (char c : s) {
            int idx = c - 'a';
            if (!cur->ch[idx])
                cur->ch[idx] = new Node();

            cur = cur->ch[idx];
            cur->prefix++;

            if (isBetter(s, freq, cur->bestWord, cur->bestFreq)) {
                cur->bestFreq = freq;
                cur->bestWord = s;
            }
        }

        cur->endCount = 1;
        cur->endFreq = freq;
    }

    bool remove(const string &s) {
        if (countWordsEqualTo(s) == 0) return false;

        vector<Node*> path;
        Node *cur = root;

        for (char c : s) {
            int idx = c - 'a';
            cur = cur->ch[idx];
            path.push_back(cur);
        }

        cur->endCount = 0;
        cur->endFreq = 0;

        root->prefix--;
        for (Node *node : path) {
            node->prefix--;
        }

        string currentPrefix = s;
        for (int i = (int)path.size() - 1; i >= 0; i--) {
            Node *node = path[i];
            Node *parent = (i == 0) ? root : path[i - 1];
            int charIdx = s[i] - 'a';

            if (node->prefix == 0) {
                delete node;
                parent->ch[charIdx] = nullptr;
            } else {
                recomputeBest(node, currentPrefix);
            }
            currentPrefix.pop_back();
        }

        recomputeBest(root, "");
        return true;
    }

    pair<string, int> query(const string &s) const {
        Node *cur = root;
        for (char c : s) {
            int idx = c - 'a';
            if (!cur->ch[idx])
                return {"", 0};
            cur = cur->ch[idx];
        }
        return {cur->bestWord, cur->bestFreq};
    }

    LL countWordsEqualTo(const string &s) const {
        Node *cur = root;
        for (char c : s) {
            int idx = c - 'a';
            if (!cur->ch[idx]) return 0;
            cur = cur->ch[idx];
        }
        return cur->endCount;
    }

    LL countWordsStartingWith(const string &s) const {
        Node *cur = root;
        for (char c : s) {
            int idx = c - 'a';
            if (!cur->ch[idx]) return 0;
            cur = cur->ch[idx];
        }
        return cur->prefix;
    }
};
```

---

## Usage

### 1. Insert, Update Frequency (Upsert), & Auto-Delete (`freq <= 0`)
Calling `insert(s, newFreq)` on an existing word automatically removes the stale entry and propagates the new frequency cleanly:
```cpp
Trie tr;
tr.insert("apple", 10);
tr.insert("banana", 12);

// Global best word across the entire Trie (empty prefix "")
auto [topWord, topFreq] = tr.query(""); // {"banana", 12}

// Update "apple" to frequency 15 -> now beats "banana"
tr.insert("apple", 15);
auto [newTop, newFreq] = tr.query("");  // {"apple", 15}

// Setting frequency <= 0 automatically removes the word
tr.insert("apple", 0);
auto [afterDel, freq] = tr.query("");   // {"banana", 12}
```

### 2. Prefix Autocomplete & Total Active Word Count
```cpp
tr.insert("ball", 12);
auto [bestB, freqB] = tr.query("ba");          // {"ball", 12} ("ball" < "banana")
LL totalWords = tr.countWordsStartingWith(""); // 2 ("ball", "banana")
```

---

## Complete Example

```cpp
#include <bits/stdc++.h>
using namespace std;

// Paste LL and Trie struct here

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    Trie tr;
    tr.insert("algo", 5);
    tr.insert("algorithm", 8);
    tr.insert("algebra", 8);

    // Tie at freq 8 -> "algebra" < "algorithm"
    auto r1 = tr.query("alg");
    cout << r1.first << " " << r1.second << "\n"; // algebra 8

    // Downgrade "algebra" to freq 3 -> "algorithm" becomes best
    tr.insert("algebra", 3);
    auto r2 = tr.query("alg");
    cout << r2.first << " " << r2.second << "\n"; // algorithm 8

    // Global queries with empty string ""
    cout << "Total words: " << tr.countWordsStartingWith("") << "\n"; // 3
    auto globalBest = tr.query("");
    cout << "Global best: " << globalBest.first << " (" << globalBest.second << ")\n"; // algorithm (8)

    return 0;
}
```

---

## Important Notes

1. **Key Improvements Over the Previous Version:**
   * **Clean Frequency Overwrites (Upsert):** Calling `insert(s, freq)` when `s` already exists first calls `remove(s)` so old higher frequencies never linger as "ghost" winners in ancestor `bestFreq` / `bestWord` fields.
   * **Root Node Maintenance:** `root->prefix` and `recomputeBest(root, "")` are updated on every `insert` and `remove`, making empty-string queries `query("")` and `countWordsStartingWith("")` valid $O(1)$ global queries.
   * **Set Semantics (`endCount` is `0` or `1`):** Each distinct string `s` represents a unique dictionary key with a single current frequency `endFreq`.
2. **Accumulating Frequencies Instead of Overwriting:** If a problem asks to **add** `delta` to a word's existing frequency rather than replacing it, look up `int curFreq = (countWordsEqualTo(s) ? query(s).second : 0);` and call `insert(s, curFreq + delta);`.
3. **Memory Limit Warning on Long Strings:** Because every node stores `string bestWord`, inserting $N$ words of length $L$ uses $O(N \cdot L^2)$ memory in the worst case (e.g., $N = 10^4, L = 10^4 \implies \text{MLE}$). If $\sum |S|$ is large with long strings, replace `string bestWord` with `int bestId` referencing a global `vector<string> words` (and array-backed nodes `vector<Node> pool` instead of `new` / `delete`).