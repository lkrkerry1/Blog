---
title: "Codeforces 1854A2 Dual (Hard Version)"
published: 2026-12-15
description: 通过自加统一数组符号，再构造单调不降的序列
tags: [Codeforces, 构造, 贪心]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 1854A2](https://codeforces.com/problemset/problem/1854/A2)

**题意：** 给定一个长度为 $n\le20$ 的整数数组 $a_i$（$|a_i|\le 20$），执行不超过 $32$ 次操作 $a_i\leftarrow a_i+a_j$ 使得数组单调不降。求操作次序（不需要最小化操作次数）。

## 思路

先忽略操作次数限制。若所有数都非负，从左到右依次把前一个数加到当前数上即可；若所有数都非正，就从右到左依次把后一个数加到当前数上。

正负数都有时，可以选绝对值最大的正数或负数，反复自加，直到它的绝对值不小于异号数的最大绝对值。再把它分别加到各个异号数上，使数组全为非负数或全为非正数。

代码先尝试全部变为非正数，再尝试全部变为非负数，输出第一个操作次数不超过 $31$ 的方案。

## 代码

```cpp
void solve() {
    int n, x = 0, y = 0, lx = 0, ly = 0;
    fr(n);
    vector<int> a(n + 1);
    vector<pair<int, int>> a1, a2;
    frn(a, n);
    for (auto [i, v] : a | views::enumerate) {
        if (v < 0) {
            ++lx;
            if (abs(v) > abs(a[x])) x = i;
        } else if (v > 0) {
            ++ly;
            if (abs(v) > abs(a[y])) y = i;
        }
    }
    if (x) {
        auto b = a;
        while (b[x] + b[y] > 0) b[x] <<= 1, a1.emplace_back(x, x);
        for (int i = 1; i <= n; ++i)
            if (b[i] > 0) a1.emplace_back(i, x);
        for (int i = n - 1; i >= 1; --i) a1.emplace_back(i, i + 1);
        if (a1.size() <= 31) return fwn(a1.size()), fwn(a1);
    }
    if (y) {
        while (a[x] + a[y] < 0) a[y] <<= 1, a2.emplace_back(y, y);
        for (int i = 1; i <= n; ++i)
            if (a[i] < 0) a2.emplace_back(i, y);
        for (int i = 2; i <= n; ++i) a2.emplace_back(i, i - 1);
        if (a2.size() <= 31) return fwn(a2.size()), fwn(a2);
    }
    fwn(0);
}
```
