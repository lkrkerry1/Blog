---
title: "LGR-315 (Div. 3) 做题记录"
published: 2026-11-17
description: 二分答案判定 01 矩阵的叠键最小值、四状态 DP 加滚动数组预处理
tags: [洛谷, 模拟赛, "Div. 3"]
category: 题解
lang: zh_CN
draft: false
---
其实是补的题，当时没空打。AB 很简单跳过。

## [C BOOF](https://www.luogu.com.cn/problem/P17883)

**题意：** 给定整数 $n,k,m$ 以及序列 $a_1,\dots,a_n$。构造一个 $n$ 行 $k$ 列的 01 矩阵 $A$，要求不存在 $1\le i\le n-2$，$1\le j\le k$ 使得 $A_{i,j}=A_{i+1,j}=A_{i+2,j}=1$。同时第 $i$ 行中 $1$ 的个数应为 $a_i$，但你最多可以违反这 $n$ 个行约束中的 $m$ 个。求 $\max_{1\le i<n}\sum_{j=1}^k [A_{i,j}=A_{i+1,j}=1]$ 的最小值。无解输出 $-1$。

注意到最大值最小，考虑二分。此时需要判断是否存在构造使得每对相邻行在同一列上均为 $1$ 的位置最多有 $\mathrm{mid}$ 个。不难发现每行构造是否违规只由前两行决定，如果该行与上一行和超过 $k$，那么就有叠键，三行超过 $2k$ 就有“纵连”。代码遇到任一限制不满足时，放弃当前行的个数约束，将该行置零，最后检查放弃的行数是否超过 $m$。于是可以 $O(n)$ 判断。

```cpp
void solve() {
    ll n, k, m;
    fr(n, k, m);
    vector<ll> a(n + 1);
    frn(a, n);
    auto check = [&](int mid) -> bool {
        int cm = 0;
        auto at = a;
        for (int i = 1; i <= n; ++i)
            if ((i > 1 && at[i - 2] + at[i - 1] + at[i] > k * 2)
                || (at[i - 1] + at[i] - k > mid))
                ++cm, at[i] = 0;
        return cm <= m;
    };
    ll l = 0, r = 1e9;
    while (l < r) {
        int mid = (l + r) >> 1;
        if (check(mid)) r = mid;
        else l = mid + 1;
    }
    fwn(l >= 1e9 ? -1 : l);
}
```

## [D 欸，云朵！？](https://www.luogu.com.cn/problem/P17884)

**题意：** 求小于 $2^n$ 的自然数 $a,b$ 满足 $\operatorname{popcount}(a\oplus b)=\operatorname{popcount}(a+b)$ 的有序对数。

考虑 DP。设 $f(i,j,k)$ 为处理完最低 $i$ 个二进制位后的方案数，其中 $j$ 是这两段低位对应的数相加与异或所得结果的 $1$ 位数之差（加法结果计入进位），$k$ 代表第 $i$ 位的取值和进位情况：$0$ 代表都取零，$1$ 代表没有进位时一个 $1$ 一个 $0$，$2$ 代表有进位的情况下一个 $0$ 一个 $1$，$3$ 代表 $a,b$ 的当前位都取 $1$。于是不难写出递推：
$$
\begin{aligned}
f(i,j,0)&=\sum_kf(i-1,j,k) \\
f(i,j,1)&=2\bigl(f(i-1,j,0)+f(i-1,j,1)\bigr) \\
f(i,j,2)&=2\bigl(f(i-1,j+1,2)+f(i-1,j+1,3)\bigr) \\
f(i,j,3)&=\sum_kf(i-1,j-1,k)
\end{aligned}
$$

然后通过滚动数组压掉第一维然后预处理所有答案（或者离线）即可，复杂度 $O(n^2+q)$。注意 $j$ 这一维可能为负数，需要平移。

```cpp
const int N = 1e4 + 5, mod = 998244353;
ll f[2][N + 10][4], ans[N];
void init() {
    f[0][N >> 1][0] = 1;
    for (int i = 1, c = 0; i < N; ++i, c ^= 1) {
        for (int j = 1; j < N; ++j) {
            f[i & 1][j][0] = accumulate(f[c][j], f[c][j] + 4, 0ll) % mod;
            f[i & 1][j][1] = (f[c][j][0] + f[c][j][1]) * 2 % mod;
            f[i & 1][j][2] = (f[c][j + 1][2] + f[c][j + 1][3]) * 2 % mod;
            f[i & 1][j][3]
                = accumulate(f[c][j - 1], f[c][j - 1] + 4, 0ll) % mod;
        }
        ans[i] = accumulate(f[i & 1][N >> 1], f[i & 1][N >> 1] + 4, 0ll) % mod;
    }
}
void solve() {
    int n;
    fr(n), fwn(ans[n]);
}
```