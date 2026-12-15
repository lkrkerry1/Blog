---
title: "ABC 487 做题记录"
published: 2026-12-06
description: 字典序极值确定平移量、乘法阶筛选位数、树形 DP 求最小染边代价
tags: [AtCoder, 模拟赛, ABC]
category: 题解
lang: zh_CN
draft: false
---
乐，被很水的 D 卡了，不过 E 比较难所以最后 perf 1600+。

ABC 签到跳过。

## [D - Two stamps](https://atcoder.jp/contests/abc487/tasks/abc487_d)

**题意：** 给两个整点图形 $S$ 和 $T$，将 $S$ 复制两份后分别平移使得能够拼接成 $T$（可以有重叠）。判断能否做到并给出移动的偏移量。

明明挺简单的，结果被卡住了。

考虑直接用 $S$ 和 $T$ 中字典序最大和最小的点求出两个可能的平移量，由于平移不改变图形字典序，于是这两个平移量必须都取到，然后就分别用哈希表之类的确认中间没有不存在的点即可。

```cpp
void solve() {
    int n, m;
    fr(n, m);
    set<pair<int, int>> s, t;
    for (int i = 1, x, y; i <= n; ++i) fr(x, y), s.emplace(x, y);
    for (int i = 1, x, y; i <= m; ++i) fr(x, y), t.emplace(x, y);
    auto gp = [&](auto it2, auto it1) -> pair<int, int> {
        return { it1->first - it2->first, it1->second - it2->second };
    };
    auto [x1, y1] = gp(s.begin(), t.begin());
    auto [x2, y2] = gp(prev(s.end()), prev(t.end()));
    for (auto [x, y] : s) {
        if (!t.count({ x + x2, y + y2 })) return fwn(-1);
    }
    for (auto [x, y] : s) {
        if (t.count({ x + x1, y + y1 })) t.erase({ x + x1, y + y1 });
        else return fwn(-1);
    }
    for (auto [x, y] : t) {
        if (!s.count({ x - x2, y - y2 })) return fwn(-1);
    }
    fwn(2), fwn(x1, y1), fwn(x2, y2);
}
```

## [E - D//v//sible](https://atcoder.jp/contests/abc487/tasks/abc487_e)

**题意：** 在仅由数字 $9$ 组成、能被 $a$ 整除且不能被 $b$ 整除的正整数中，求第 $k$ 小的数对 $998244353$ 取模的结果。若不存在，则输出 $-1$。

设 $m$ 为满足 $10^m\equiv 1\pmod a$ 的最小正整数。由欧拉定理，$m\mid\varphi(a)$，可以将 $\varphi(a)$ 质因数分解，逐个试除求出 $m$。

同样求出 $b$ 对应的周期 $n$。现在要找第 $k$ 个是 $m$ 的倍数且不是 $n$ 的倍数的正整数。令 $d=n/\gcd(m,n)$。若 $d=1$，则无解；否则所求位数为 $m\bigl(k+\lfloor (k-1)/(d-1)\rfloor\bigr)$。

求周期前先判断互质性。若 $\gcd(a,10)\ne 1$，则无解；若 $\gcd(b,10)\ne 1$，则无需排除任何位数，直接取 $km$ 位。

```cpp
const int N = 1e6 + 5, mod = 998244353;
int phi[N];
void solve() {
    phi[1] = 1;
    vector<int> prime;
    for (int i = 2; i < N; ++i) {
        if (!phi[i]) phi[i] = i - 1, prime.emplace_back(i);
        for (int p : prime) {
            if (i * p >= N) break;
            if (i % p == 0) {
                phi[i * p] = phi[i] * p;
                break;
            }
            phi[i * p] = phi[i] * (p - 1);
        }
    }
    ll a, b, k;
    fr(a, b, k);
    if (gcd(a, 10) != 1) return fwn(-1);
    auto bfp = [](ll a, ll b, ll mod) {
        ll ans = 1;
        for (a %= mod; b; b >>= 1, a = a * a % mod)
            if (b & 1) ans = ans * a % mod;
        return ans;
    };
    auto getm = [&](ll a) {
        ll ans = phi[a], x = ans;
        for (int i = 2; i * i <= x; ++i) {
            while (x % i == 0) x /= i;
            while (ans % i == 0 && bfp(10, ans / i, a) == 1) ans /= i;
        }
        while (x > 1 && ans % x == 0 && bfp(10, ans / x, a) == 1) ans /= x;
        return ans;
    };
    if (gcd(b, 10) != 1)
        return fwn((bfp(10, getm(a) * k % (mod - 1), mod) - 1 + mod) % mod);
    ll ga = getm(a), gb = getm(b), lc = lcm(ga, gb) / ga;
    if (lc == 1) return fwn(-1);
    k = (k + (k - 1) / (lc - 1)) % (mod - 1);
    return fwn((bfp(10, ga * k % (mod - 1), mod) - 1 + mod) % mod);
}
```

## [F - Uninchet](https://atcoder.jp/contests/abc487/tasks/abc487_f)

**题意：** 给一棵无根树，每次可以选一个点花 $c_u$ 的代价将不超过 $k$ 条与之相连的边染色。求将所有边染色的最小代价。

一眼树形 DP，但这个状态设计挺有意思。

设 $f(u,0/1)$ 表示 $u$ 子树内全部边染色，$u$ 父边不染/染的最小代价，然后考虑处理子节点转移，先假设子节点全部选 $f(v,1)$，当前总和为 $s=\sum f(v,1)$，考虑改选的收益 $g_i=f(v,1)-f(v,0)$，于是可以将收益从大到小排序，然后枚举前缀和。

这里多染一条边不会更省（对于某个子树而言），所以 $f(v,1)\ge f(v,0)$，于是收益均非负。

考虑枚举选择 $u$ 染色的次数，若选择了 $i$ 次，若还要染父边，则至多能染 $ik-1$ 条子边，否则至多能染 $ik$ 条子边，于是求出这部分前缀和，然后转移就行。特别地，如果要染父边，至少要选一次。设 $m$ 为子节点个数。
$$
\begin{aligned}
f(u,0)&=\min_{0\le i\le\lceil m/k\rceil}\left(s-\sum_{j=1}^{\min(m,ik)}g_j+ic_u\right) \\
f(u,1)&=\min_{1\le i\le\lceil (m+1)/k\rceil}\left(s-\sum_{j=1}^{\min(m,ik-1)}g_j+ic_u\right)
\end{aligned}
$$

```cpp
void solve() {
    int n, k;
    fr(n, k);
    vector<vector<int>> gr(n + 1);
    for (int i = 1, u, v; i < n; ++i)
        fr(u, v), gr[u].emplace_back(v), gr[v].emplace_back(u);
    vector<ll> c(n + 1);
    frn(c, n);
    vector<array<ll, 2>> f(n + 1, { LLONG_MAX, LLONG_MAX });
    auto dfs = [&](this auto&& self, int u, int fa) -> void {
        ll s = 0;
        vector<ll> g(1);
        for (auto v : gr[u])
            if (v != fa)
                self(v, u), s += f[v][1], g.emplace_back(f[v][1] - f[v][0]);
        sort(g.begin() + 1, g.end(), greater { });
        int m = g.size() - 1;
        for (int i = 1; i <= m; ++i) g[i] += g[i - 1];
        for (int i = 0; i <= (m - 1) / k + 1; ++i)
            f[u][0] = min(f[u][0], s - g[min(m, i * k)] + c[u] * i);
        for (int i = 1; i <= m / k + 1; ++i)
            f[u][1] = min(f[u][1], s - g[min(m, i * k - 1)] + c[u] * i);
    };
    dfs(1, 0), fwn(min(f[1][1], f[1][0]));
}
```
