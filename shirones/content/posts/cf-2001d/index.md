---
title: "Codeforces 2001D Longest Max Min Subsequence"
published: 2026-12-15
description: 用双指针维护可选区间，交替贪心选择最大值和最小值
tags: [Codeforces, 构造, 贪心, 双指针]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 2001D](https://codeforces.com/problemset/problem/2001/D)

**题意：** 给定一个长度为 $n$ 的正整数数组，求一个包含所有不同数值且每个数值恰好出现一次的子序列，使其奇数位置上的元素取相反数后字典序最小。

## 思路

先求出每个数最后一次出现的位置 $pos$，然后考虑用双指针维护每次可选区间。

每一次向后移动右端点不能超过未选数值中最小的最后出现位置，然后可以在该范围内求出最大/最小值用于处理奇偶，随后将左端点跳到选择位置右边，以此类推即可。

实现时注意跳过已经选过的数，可以用一个 $vis$ 维护。

## 代码

```cpp
void solve() {
    int n;
    fr(n);
    vector<int> a(n + 1), pos(n + 1), ans, vis(n + 1);
    frn(a, n);
    for (int i = 1; i <= n; ++i) pos[a[i]] = i;
    priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> mx, mn;
    for (int l = 1, r = 0, c = 0; l <= n;) {
        while (r < n && (!r || vis[a[r]] || r != pos[a[r]]))
            ++r, mx.emplace(-a[r], r), mn.emplace(a[r], r);
        while (mx.size() && (vis[-mx.top().first] || mx.top().second < l))
            mx.pop();
        while (mn.size() && (vis[mn.top().first] || mn.top().second < l))
            mn.pop();
        if (mx.empty() || mn.empty()) break;
        if (!c) {
            auto [x, p] = mx.top();
            ans.emplace_back(-x), vis[-x] = 1, l = p + 1, c = 1;
        } else {
            auto [x, p] = mn.top();
            ans.emplace_back(x), vis[x] = 1, l = p + 1, c = 0;
        }
    }
    fwn(ans.size()), fwn(ans);
}
```
