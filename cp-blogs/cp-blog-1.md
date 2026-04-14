# 🚀 CP Blog 1: Medium–Hard Problems & Key Patterns

Recently worked on some medium–hard problems to regain my competitive programming rhythm. Sharing key ideas and patterns I learned.

---

## 🧩 Problems & Insights

### 1) Good Subsequence Queries (Segment Tree + GCD)

We need to check if a subsequence exists with gcd = p.

- Only multiples of p matter
- Use segment tree where non-multiples are treated as 0
- If overall gcd == p → valid

Edge case:
- If all elements are multiples:
  - Try removing one element and check

🔗 https://leetcode.com/problems/good-subsequence-queries/

---

### 2) Longest Balanced Substring After One Swap

Use prefix difference of 1s and 0s.

- Normal: same diff → balanced substring
- With one swap:
  - Track (diff ± 2) with constraints
  - Also consider swapping with right side to fix imbalance

🔗 https://leetcode.com/problems/longest-balanced-substring-after-one-swap/

---

### 3) Maximum Value of Concatenated Binary Segments

Greedy sorting problem.

- Maximize leading 1s
- Tie → fewer 0s preferred

Edge case:
- All-ones string should come first

Standard trick:
- Compare s1+s2 vs s2+s1

🔗 https://leetcode.com/problems/maximum-value-of-concatenated-binary-segments/

---

### 4) Minimum Distance to Type a Word (DP)

- At each step, choose finger 1 or finger 2
- Recursively minimize movement cost
- Use memoization

🔗 https://leetcode.com/problems/minimum-distance-to-type-a-word-using-two-fingers/

---

### 5) Matchsticks to Square (Meet in the Middle)

- Check sum % 4 == 0
- Split array into two halves
- Generate (sum1, sum2, sum3, sum4)
- Match complementary tuples

🔗 https://leetcode.com/problems/matchsticks-to-square/

---

### 6) XOR Paths (Meet in the Middle on Grid)

- Split paths at diagonal
- Store XOR values from both halves
- Combine results

---

### 7) Minimum Total Distance (DP + Sorting)

- Expand factories based on capacity
- Sort robots and factories
- Assign using DP

🔗 https://leetcode.com/problems/minimum-total-distance-traveled/

---

### 8) Tree Interaction Cost (DFS + Edge Contribution)

Instead of focusing on paths:

- Focus on edges
- For each edge:
  - contribution = freqAbove[i] * freqBelow[i]

🔗 https://leetcode.com/problems/total-sum-of-interaction-cost-in-tree-groups/

---

## 🧠 Key Patterns Observed

- Segment Tree + Math (GCD filtering)
- Meet in the Middle (arrays + grids)
- Greedy Comparator logic
- DP with state optimization
- Tree contribution technique (edge-based thinking)

---

## 📌 Takeaway

Instead of solving problems randomly, focusing on patterns like MITM, DP, and greedy comparators makes a big difference in contests.

---
