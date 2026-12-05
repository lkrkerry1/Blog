---
title: "P1433 吃奶酪"
published: 2026-12-01
description: "状压 dp，或者大力剪枝优化求最短平面非整点路径"
tags: [洛谷, DP, 剪枝]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P1433](https://www.luogu.com.cn/problem/P1433)

**题意：** 给定平面上的 $n$ 个点，从原点出发经过这些点，求最短路程。

## 做法一：搜索+剪枝+卡常

先说朴素做法，直接做阶乘枚举，然后剪枝：如果当前路程已经超过答案就直接跳过，然后存一下当前状态对应的答案（包含经过的点和当前点），如果超过也直接跳过。这样复杂度是玄学的可以通过（需要吸氧）。

```cpp
void solve() {
    int n;
    fr(n);
    vector<pair<ldb, ldb>> p(n + 1);
    frn(p, n);
    auto dis = [&](int i, int j) -> ldb {
        auto [x1, y1] = p[i];
        auto [x2, y2] = p[j];
        return sqrt((x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2));
    };
    ldb ans = 1e99;
    vector<vector<ldb>> tmp(1 << (n + 1), vector<ldb>(n + 1, 1e99));
    auto dfs = [&](this auto&& self, int x, ldb cur, int vis) -> void {
        if (cur >= ans || cur >= tmp[vis][x]) return;
        tmp[vis][x] = cur;
        if (vis + 2 == (1 << (n + 1))) ans = min(ans, cur);
        for (int k = 1; k <= n; ++k) {
            if (!(vis >> k & 1)) self(k, cur + dis(x, k), vis | (1 << k));
        }
    };
    IO::_fix = 2, dfs(0, 0, 0), fwn(ans);
}
```

## 做法二：状压 DP

定义 $f(S,x)$ 为已经经过集合 $S$ 中的点、当前位于 $x$ 时走完剩余点的最短距离。枚举下一个未经过的点 $k$，转移为 $f(S,x)=\min_{k\notin S}\bigl(f(S\cup\{k\},k)+\operatorname{dis}(x,k)\bigr)$。共有 $O(n2^n)$ 个状态，每个状态最多枚举 $n$ 个点，时间复杂度为 $O(n^2 2^n)$。
 
```cpp
void solve() {
    int n;
    fr(n);
    vector<pair<ldb, ldb>> p(n + 1);
    frn(p, n);
    auto dis = [&](int i, int j) -> ldb {
        auto [x1, y1] = p[i];
        auto [x2, y2] = p[j];
        return sqrt((x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2));
    };
    vector<vector<ldb>> ans(1 << (n + 1), vector<ldb>(n + 1, 1e99));
    auto dfs = [&](this auto&& self, int x, int vis) -> ldb {
        if (vis + 2 == (1 << n + 1)) return 0;
        if (ans[vis][x] <= 1e98) return ans[vis][x];
        for (int k = 1; k <= n; ++k) {
            if (!(vis >> k & 1))
                ans[vis][x]
                    = min(ans[vis][x], dis(x, k) + self(k, vis | (1 << k)));
        }
        return ans[vis][x];
    };
    IO::_fix = 2, fwn(dfs(0, 0));
}
```
