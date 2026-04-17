# 🧩 LeetCode 139: Word Break

## 📌 Problem Statement

Given a string `s` and a dictionary of strings `wordDict`, return **true** if `s` can be segmented into a space-separated sequence of one or more dictionary words.

> You may reuse the same word from the dictionary multiple times.

---

## 🧠 Approach: Dynamic Programming (DP)

We use a boolean DP array where:

* `dp[i] = true` → substring `s[0...i-1]` can be segmented
* Initialize:

  ```cpp
  dp[0] = true; // empty string
  ```

### 🔁 Transition Logic

For every index `i` from `1 → n`:

* Check all `j < i`
* If:

  * `dp[j] == true`
  * `s.substr(j, i - j)` exists in dictionary
    👉 then set `dp[i] = true`

---

## 🚀 C++ Implementation

```cpp id="code1"
class Solution {
public:
    bool wordBreak(string s, vector<string>& wordDict) {
        unordered_set<string> dict(wordDict.begin(), wordDict.end());
        
        int n = s.size();
        vector<bool> dp(n + 1, false);
        dp[0] = true;

        for (int i = 1; i <= n; i++) {
            for (int j = 0; j < i; j++) {
                if (dp[j] && dict.count(s.substr(j, i - j))) {
                    dp[i] = true;
                    break;
                }
            }
        }

        return dp[n];
    }
};
```

---

## ⏱ Complexity Analysis

* **Time Complexity:** `O(n³)`
  (Substring + nested loops)
* **Space Complexity:** `O(n)`

