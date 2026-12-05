---
title: "P4072 [SDOI2016] 征途"
published: 2026-12-01
description: 斜率优化进阶题
tags: [洛谷, DP, 斜率优化]
category: 题解
series: dp-opt
seriesOrder: 1
lang: zh_CN
draft: false
---
> 来源：[洛谷 P4072](https://www.luogu.com.cn/problem/P4072)

**题意：** 给定一段分为 $n$ 段的道路，要求在 $m$ 天时恰好到终点，每天必须走完整段。求每天走的路的长度的方差 $v$ 乘以 $m^2$ 的最小值。

## 思路

先化简一下式子：
$$
\begin{aligned}
vm^2 &=m\sum(x_i-\frac 1m\sum x_i)^2 \\
     &=m\sum x_i^2-(\sum x_i)^2
\end{aligned}
$$

后面那一串是定值，考虑最小化 $\sum x_i^2$。设 $f(i,k)$ 为用时 $k$ 天且处理前 $i$ 段后的平方和最小值。于是有：
$$
f(i,k)=\min_{j<i}(f(j,k-1)+(s_i-s_j)^2)
$$

其中 $a_i$ 为第 $i$ 段的长度，$s_i$ 为前 $i$ 段的长度之和。然后使用斜率优化的经典化简方法得到：
$$
\begin{aligned}
f(i,k) &=s_i^2+\min_{j<i}(f(j,k-1)+s_j^2-2s_is_j) \\
       &=s_i^2+\min_{j<i}(Y(j,k-1)-K(i)X(j))
\end{aligned}
$$

然后维护一个下凸包，斜率递增于是能得到最小值。使用单调队列维护，一侧保证斜率递增，一侧保证斜率不超过当前值即可。

## 代码

```cpp
void solve() {
    int n, m;
    fr(n, m);
    vector<vector<ll>> f(n + 1, vector<ll>(m + 1));
    vector<ll> dq(n + 1), s(n + 1);
    frn(s, n);
    for (int i = 1; i <= n; ++i) s[i] += s[i - 1];
    auto X = [&](int j) -> ldb { return s[j]; };
    auto Y = [&](int j, int k) -> ldb { return f[j][k] + (ldb)s[j] * s[j]; };
    auto K = [&](int i, int j, int k) -> ldb {
        return (Y(j, k) - Y(i, k)) / (X(j) - X(i));
    };
    for (int i = 1; i <= n; ++i) f[i][1] = s[i] * s[i];
    for (int k = 2; k <= m; ++k) {
        dq[1] = k - 1;
        for (int i = k, h = 1, t = 1, j; i <= n; ++i) {
            while (h < t && K(dq[h], dq[h + 1], k - 1) <= s[i] * 2) ++h;
            j = dq[h], f[i][k] = f[j][k - 1] + (s[i] - s[j]) * (s[i] - s[j]);
            while (h < t && K(dq[t - 1], dq[t], k - 1) >= K(dq[t], i, k - 1))
                --t;
            dq[++t] = i;
        }
    }
    fwn(f[n][m] * m - s[n] * s[n]);
}
```
