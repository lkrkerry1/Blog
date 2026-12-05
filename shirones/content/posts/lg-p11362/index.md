---
title: "P11362 [NOIP2024] 遗失的赋值"
published: 2026-12-05
description: 对固定赋值排序去重，分段计数相邻限制的合法方案
tags: [洛谷, 计数]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P11362](https://www.luogu.com.cn/problem/P11362)

**题意：** 给定 $n$ 个未知数，值域不超过 $v$，有 $m$ 组固定关系 $x_{c_i}=d_i$ 以及 $n-1$ 组相邻限制，即若 $x_i=a_i$ 那么 $x_{i+1}=b_i$。给你这 $m$ 组固定关系，求有解情况下相邻限制的方案数。 

## 思路

绝望吗，在正赛上漏乘系数 100pts -> 35pts。

先对固定关系排序去重，如果有重复限制而且矛盾就无解。

随后从小到大枚举固定关系的位置，考虑简单容斥，若在 $c_i$ 之前的不合法方案数为 $ans$，那么区间 $[c_i,c_{i+1})$ 的方案数可以分为两类：

如果之前不合法，之后任意选，即 $v^{2(c_{i+1}-c_i)}ans$。之前合法，新的一段不合法，而不合法的情况需要从 $c_i$ 位置一路连续到 $c_{i+1}$ 前，此时中间一共有 $c_{i+1}-c_i-1$ 个 $b_i$ 需要指定，最后一个位置不等于 $d_{i+1}$，于是答案为 $(v^{2(c_i-1)}-ans)(v-1)v^{c_{i+1}-c_i-1}$。

注意，这里还没有计算最后一个 $c_m$ 到 $n$ 可以任意选，当 $c_m<n$ 时非法情况还要乘以 $v^{2(n-c_m)}$，这里价值 65pts！

最后用全部 $v^{2(n-1)}$ 种方案减去非法方案数，记得取模。

## 代码

```cpp
const int mod = 1e9 + 7;
ll bfp(ll a, ll b) {
    ll ans = 1;
    for (a %= mod; b; b >>= 1, a = a * a % mod)
        if (b & 1) ans = ans * a % mod;
    return ans;
}
void solve() {
    ll n, m, v;
    fr(n, m, v);
    vector<ll> c(1);
    map<ll, ll> cd;
    bool fl = 0;
    for (int i = 1, x, y; i <= m; ++i) {
        fr(x, y);
        if (!cd[x]) cd[x] = y;
        else if (cd[x] != y) fl = 1;
    }
    if (fl) return fwn(0);
    for (auto [x, y] : cd) c.emplace_back(x);
    m = c.size() - 1;
    ll ans = 0;
    for (int i = 2; i <= m; ++i) {
        ans = (ans * bfp(v, (c[i] - c[i - 1]) << 1) % mod
                  + ((bfp(v, (c[i - 1] - 1) << 1) - ans) % mod + mod) % mod
                      * (v - 1) % mod * bfp(v, c[i] - c[i - 1] - 1) % mod)
            % mod;
    }
    ans = ans * bfp(v, (n - c[m]) << 1);
    fwn(((bfp(v, (n - 1) << 1) - ans) % mod + mod) % mod);
}
```
