---
title: "ABC389 F Rated Range 题解"
published: 2026-12-05
description: 使用树状数组二分维护区间贡献
tags: [AtCoder, 树状数组, 二分]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[AtCoder abc389_f](https://atcoder.jp/contests/abc389/tasks/abc389_f)

**题意：** 给定 $n$ 个区间 $[l,r]$ 和 $q$ 次查询，每次给定一个初始分数 $x$。依次遍历所有区间，若当前的分数位于区间中，分数增加 $1$，求最终分数。

## 思路

考虑最终分数关于初始分数的函数，不难发现每个位置要么比前一个位置多 $1$，要么相等，于是单调递增。考虑将所有查询的答案预处理出来，然后 $O(1)$ 查询。

考虑依次插入区间，若插入一个区间 $[l,r]$，考察它对分数的影响，只有当前分数位于 $[l,r]$ 的会增加 $1$，于是相当于二分出当前分数在该范围的给其增加 $1$。

整理一下，你需要一个数据结构维护单点查找，区间修改，二分指定位置，考虑差分后放入树状数组即可。

## 代码

```cpp
const int N = 5e5 + 5;
ll tr[N], ans[N];
inline void mod(int p, ll x) {
    for (; p < N; p += p & -p) tr[p] += x;
}
inline void init() {
    for (int i = 1; i < N; ++i) mod(i, 1);
}
inline ll qry(int p) {
    ll ans = 0;
    for (; p; p -= p & -p) ans += tr[p];
    return ans;
}
inline int lbnd(ll v) {
    int p = 0;
    for (int j = 1 << __lg(N); j; j >>= 1)
        if ((p | j) < N && tr[p | j] < v) v -= tr[p |= j];
    return p + 1;
}
void solve() {
    int n, q;
    fr(n), init();
    for (int l, r; n--;) {
        fr(l, r), l = lbnd(l), r = lbnd(r + 1), mod(l, 1), mod(r, -1);
    }
    fr(q);
    for (int x; q--;) fr(x), fwn(qry(x));
}
```
