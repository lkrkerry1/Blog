---
title: "Codeforces 2122C Manhattan Pairs"
published: 2026-12-15
description: 按横、纵坐标分组，最大化两两配对的曼哈顿距离之和
tags: [Codeforces, 构造, 贪心]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 2122C](https://codeforces.com/problemset/problem/2122/C)

**题意：** 给定偶数个点，将它们两两配对，使各对的曼哈顿距离之和最大，输出一种配对方案。

## 思路

考虑将这些点按照横、纵坐标的大小顺序（是否在前后半）分为四类。不难发现在对角方向上的点集数量相等，并且将其配对可使距离和最大（可以用调整法简单证明）。于是直接计算即可。

## 代码

```cpp
void solve() {
    int n;
    fr(n);
    vector<tuple<ll, ll, ll>> p;
    for (int i = 1; i <= n; ++i) {
        ll x, y;
        fr(x, y), p.emplace_back(x, y, i);
    }
    ranges::sort(p, [&](auto a, auto b) {
        auto [x1, y1, i] = a;
        auto [x2, y2, j] = b;
        return x1 < x2;
    });
    vector<vector<int>> c(4);
    vector<int> f(n + 1);
    for (int i = 0; i < (n >> 1); ++i) {
        auto [x, y, j] = p[i];
        f[j] |= 1;
    }
    ranges::sort(p, [&](auto a, auto b) {
        auto [x1, y1, i] = a;
        auto [x2, y2, j] = b;
        return y1 < y2;
    });
    for (int i = 0; i < (n >> 1); ++i) {
        auto [x, y, j] = p[i];
        f[j] |= 2;
    }
    for (auto [x, y, j] : p) c[f[j]].emplace_back(j);
    for (auto [i, x] : c[0] | views::enumerate) { fwn(x, c[3][i]); }
    for (auto [i, x] : c[1] | views::enumerate) { fwn(x, c[2][i]); }
}
```
