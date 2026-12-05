---
title: "Codeforces 1768D Lucky Permutation"
published: 2026-12-05
description: 将置换问题转换为图论问题，随后贪心处理。
tags: [Codeforces, 构造, 贪心]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 1768D](https://codeforces.com/problemset/problem/1768/D)

**题意：** 给定一个长度为 $n$ 的排列，每次可以交换任意两个元素。求将排列变为一个逆序数为 $1$ 的排列需要的最小交换次数。

## 思路

考虑将排列视作置换环，于是就可以发现如果逆序数为 $1$，仅能由正序排列交换一次相邻位置形成，也就是仅有 $n-1$ 个环。

如果将序列排序，设当前有 $c$ 个环，就要将这些环全部拆开，交换次数为 $n-c$。

考虑枚举最终构成一个环的两个元素，如果这两个元素已经在同一个环里，答案就是移动次数减一，也就是 $n-c-1$，反之就是 $n-c+1$。

## 代码

```cpp
void solve() {
    int n, ans = 0;
    fr(n), ans = n;
    vector<int> p(n + 1), vis(n + 1);
    frn(p, n);
    for (int i = 1, c = 0; i <= n; ++i) {
        if (vis[i]) continue;
        ++c, --ans;
        for (int x = i; !vis[x]; x = p[x]) vis[x] = c;
    }
    for (int i = 1; i < n; ++i)
        if (vis[i] == vis[i + 1]) return fwn(ans - 1);
    fwn(ans + 1);
}
```
