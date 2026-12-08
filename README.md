# Count Vowel Strings in Ranges

You are given a 0-indexed array of strings `words` and a 2D array of integers `queries`. Each query `queries[i] = [l, r]` asks for the number of strings at indices `l` to `r` (both inclusive) of `words` that **start and end with a vowel**. Return an array `ans` of size `queries.length`, where `ans[i]` is the answer to the `i`-th query.

The vowel letters are `'a'`, `'e'`, `'i'`, `'o'` and `'u'`. A word such as `"aba"` or a single letter such as `"e"` counts as valid, because its first and last characters are both vowels.

**LeetCode:** [2559. Count Vowel Strings in Ranges](https://leetcode.com/problems/count-vowel-strings-in-ranges/)  
**NeetCode:** [Count Vowel Strings in Ranges](https://neetcode.io/problems/count-vowel-strings-in-ranges/question)

## Examples

### Example 1

```text
Input: words = ["aba","bcb","ece","aa","e"], queries = [[0,2],[1,4],[1,1]]
Output: [2,3,0]
```

The words that start and end with a vowel are `"aba"`, `"ece"`, `"aa"` and `"e"`. Query `[0,2]` contains 2 of them, query `[1,4]` contains 3, and query `[1,1]` covers only `"bcb"`, so its answer is 0.

### Example 2

```text
Input: words = ["a","e","i"], queries = [[0,2],[0,1],[2,2]]
Output: [3,2,1]
```

Every word is a single vowel, so each query counts all the words in its range.

### Example 3

```text
Input: words = ["b","a","ab","ba","u"], queries = [[0,4],[1,1],[2,3]]
Output: [2,1,0]
```

Only `"a"` and `"u"` are valid. `"ab"` ends with a consonant and `"ba"` starts with one, so query `[2,3]` returns 0.

## Constraints

- `1 <= words.length <= 10^5`
- `1 <= words[i].length <= 40`
- `words[i]` consists only of lowercase English letters.
- `1 <= queries.length <= 10^5`
- `0 <= l <= r < words.length`

## C++ Solution

**File:** [`Count_Vowel_Strings_in_Ranges.cpp`](./Count_Vowel_Strings_in_Ranges.cpp)

```cpp
class Solution {
public:
    vector<int> vowelStrings(vector<string>& words, vector<vector<int>>& queries) {
        unordered_set<char> vowels = {'a', 'e', 'i', 'o', 'u'};
        int n = words.size();
        vector<int> prefixCnt(n + 1, 0);

        for (int i = 0; i < n; i++) {
            prefixCnt[i + 1] = prefixCnt[i];
            if (vowels.count(words[i][0]) && vowels.count(words[i].back())) {
                prefixCnt[i + 1]++;
            }
        }

        vector<int> res;
        for (auto& q : queries) {
            int l = q[0], r = q[1];
            res.push_back(prefixCnt[r + 1] - prefixCnt[l]);
        }

        return res;
    }
};
```

## Approach

1. A word is valid if both its first and last characters are vowels. Only these two characters are checked, so the length of the word does not matter.
2. Build a prefix array `prefixCnt` of size `n + 1`, where `prefixCnt[i]` is the number of valid words among `words[0 .. i-1]`. The leading `prefixCnt[0] = 0` removes the special case for queries that start at index 0.
3. For each query `[l, r]`, the answer is `prefixCnt[r + 1] - prefixCnt[l]`, which is the number of valid words in `words[l .. r]`.
4. Store the answers in the same order as the queries and return them.

For Example 1, the valid flags are `1, 0, 1, 1, 1`, so `prefixCnt = [0, 1, 1, 2, 3, 4]`. The queries give `2 - 0 = 2`, `4 - 1 = 3` and `1 - 1 = 0`.

## Complexity Analysis

- **Time:** `O(n + q)`, where `n` is `words.length` and `q` is `queries.length`. Building the prefix array takes `O(n)` and each query takes `O(1)`. A brute-force scan of each range would take `O(n × q)`.
- **Space:** `O(n)` auxiliary for the prefix array, or `O(n + q)` if the output array is included.

## Repository Structure

- [`Count_Vowel_Strings_in_Ranges.cpp`](./Count_Vowel_Strings_in_Ranges.cpp) — C++ implementation
- [`Count_Vowel_Strings_in_Ranges_Output.pdf`](./Count_Vowel_Strings_in_Ranges_Output.pdf) — output/documentation
