---
title: "Codeforces 2113C Smilo and Minecraft"
published: 2026-12-15
description: 用二维前缀和最小化首次开采损失的矿石数
tags: [Codeforces, 构造, 贪心]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 2113C](https://codeforces.com/problemset/problem/2113/C)

**题意：** 给定一个含有若干矿石的网格，每次可以选一个空格作为中心，开采边长为 $2k+1$ 的正方形边缘上的矿石并破坏正方形内部的矿石。正方形可以超出网格。求最多能开采到的矿石数量。

## 思路

经典做法，先打开范围，然后再逐步移动。于是可以证明只有第一步会导致矿石被破坏。考虑二维前缀和枚举所有空格，求出以各空格为中心的正方形内部的矿石数量，再用矿石总数减去其中的最小值。

## 代码

```cpp
void solve() {
    int n, m, k;
    fr(n, m, k);
    vector<string> a(n + 1);
    for (int i = 1; i <= n; ++i) fr(a[i]), a[i] = ' ' + a[i];
    vector<vector<int>> s(n + 1, vector<int>(m + 1));
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j) s[i][j] += (a[i][j] == 'g');
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            s[i][j] += s[i][j - 1] + s[i - 1][j] - s[i - 1][j - 1];
    int ans = 0;
    auto g
        = [&](int x, int y) { return s[max(min(x, n), 0)][max(min(y, m), 0)]; };
    auto gs = [&](int x1, int y1, int x2, int y2) {
        return g(x2, y2) - g(x1 - 1, y2) - g(x2, y1 - 1) + g(x1 - 1, y1 - 1);
    };
    for (int i = 1; i <= n; ++i)
        for (int j = 1; j <= m; ++j)
            if (a[i][j] == '.')
                ans = max(ans,
                    s[n][m] - gs(i - k + 1, j - k + 1, i + k - 1, j + k - 1));
    fwn(ans);
}
```
