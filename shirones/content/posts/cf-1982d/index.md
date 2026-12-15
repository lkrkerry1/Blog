---
title: "Codeforces 1982D Beauty of the mountains"
published: 2026-12-15
description: 用二维前缀和求高度差的变化量，再用最大公因数判定可行性
tags: [Codeforces, 数论]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 1982D](https://codeforces.com/problemset/problem/1982/D)

**题意：** 给定一个矩阵代表区间内的高度，有两种类型的点。每次可以将一个不越界的边长为 $k$ 的正方形内的所有点高度增加或减少任意整数值。判断能否通过若干操作使得整个矩阵内两种类型的点高度和相等。

## 思路

先用二维前缀和求出每个正方形增加 $1$ 时对整体高度差的影响量，于是相当于判断 $c+\sum_i c_ix_i=0$，$c$ 是初始高度差，$c_i$ 为每个正方形影响量。

由裴蜀定理，若 $c=0$，无需操作；否则，记 $g=\gcd_i |c_i|$，方程有解当且仅当 $g\ne 0$ 且 $g\mid c$。

## 代码

```cpp
void solve() {
    int n, m, k;
    fr(n, m, k);
    vector<vector<ll>> a(n + 1, vector<ll>(m + 1)), s(n + 1, vector<ll>(m + 1));
    for (int i = 1; i <= n; ++i) frn(s[i], m);
    ll d = 0;
    for (int i = 1; i <= n; ++i) {
        for (int j = 1; j <= m; ++j) {
            char c;
            fr(c), a[i][j] = (c == '1' ? 1 : -1);
            d += s[i][j] * a[i][j];
        }
    }
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            a[i][j] += a[i - 1][j] + a[i][j - 1] - a[i - 1][j - 1];
    ll g = 0;
    for (int i = 1; i <= n + 1 - k; ++i)
        for (int j = 1; j <= m + 1 - k; ++j)
            g = gcd(g,
                a[i + k - 1][j + k - 1] - a[i - 1][j + k - 1]
                    - a[i + k - 1][j - 1] + a[i - 1][j - 1]);
    if (!d || (g && d % g == 0)) fwn("YES");
    else fwn("NO");
}
```
