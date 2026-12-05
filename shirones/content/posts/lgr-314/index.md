---
title: "LGR-314 NOIP 模拟赛 做题记录"
published: 2026-11-14
description: map 维护有序表做贪心枚举、二分答案 + 树形 DP 求连通块权值和中位数的最大值
tags: [洛谷, 模拟赛]
category: 题解
lang: zh_CN
draft: false
---
有点绝望了，100+100 挂到 55+75，如果不是 T1 接近正解就重现 NOIP 2024 了。

## [A 糖葫芦 / tanghulu](https://www.luogu.com.cn/problem/P17877)

**题意：** 给定长度为 $n$ 的正整数数组，进行 $m$ 次查询（查询后造成的修改不恢复）。每次查询给两个正整数 $b,c$，要求完成以下操作 $c$ 次：在正整数数组中选择任意一个不小于 $b$ 的数，将其减一。每次选择前后你可以选择数组中的两个数 $x,y$ 将其合并为 $x+y-k$（$k$ 是给定的正整数）。输出完成全部 $m$ 次查询所需的最少合并总次数；若无论如何都无法完成，输出 $-1$。

有点难绷，场上判断出无解之后直接 return 了，导致没读完整组输入直接挂到 55。

考虑贪心，每轮的最优情况就是先选择不小于 $b$ 的最小的数，然后用掉。如果不小于 $b$ 的数全部用完就用小于 $b$ 的数中最大的数来合并。如果最大的数不超过 $k$ 那么合并后不可能更好，因为 $x+y-k\le\max(x,y)$，于是无解。

我们发现这样我们需要一个能够插入、删除元素，找到最小的不小于 $b$ 的数和最大的小于 $b$ 的数的数据结构，考虑使用 `map` 维护。将所有的数塞进 `map` 中，然后 `lower_bound` 就能得到最小的不小于 $b$ 的位置，然后依次做。如果做完之后 $c$ 还要剩余，那么就每次从 `map` 的末尾取数合并。由于最多合并 $n-1$ 次（总共 $n$ 个数，每个数最多和旁边合并一次），复杂度是 $O(n\log n)$。记得维护时顺便删除已经变成 $0$ 的位置。

```cpp
void solve() {
    ll n, m, k, cnt = 0;
    fr(n, m, k);
    map<ll, ll> a;
    for (ll i = 1, x; i <= n; ++i) fr(x), ++a[x];
    for (ll b, c; m--;) {
        fr(b, c);
        auto ret = [&]() -> ll {
            ll cnt = 0;
            for (auto it = a.lower_bound(b); it != a.end();) {
                auto& [va, ca] = *it;
                if ((lll)ca * (va - b + 1) <= c) {
                    c -= ca * (va - b + 1), a[b - 1] += ca, it = a.erase(it);
                } else {
                    if (c >= va - b + 1)
                        ca -= c / (va - b + 1), a[b - 1] += c / (va - b + 1);
                    ++a[va - c % (va - b + 1)], --ca, c = 0;
                    if (!ca) a.erase(it);
                    break;
                }
            }
            auto it = a.lower_bound(0);
            if (it != a.end() && it->first == 0) a.erase(it);
            if (!c) return 0;
            if (!a.size()) return -1;
            while (c) {
                auto it = prev(a.end());
                auto& [v, ca] = *it;
                if (v <= k) return -1;
                if (ca > 1) {
                    ++cnt, ca -= 2;
                    ll vt = v * 2 - k;
                    if (vt < b) ++a[vt];
                    else if (vt - b + 1 <= c) c -= vt - b + 1, ++a[b - 1];
                    else ++a[vt - c], c = 0;
                    if (!ca) a.erase(it);
                } else {
                    if (a.size() < 2) return -1;
                    ll v1 = v;
                    it = prev(a.erase(it));
                    auto& [v2, c2] = *it;
                    if (v2 <= k) return -1;
                    --c2, ++cnt;
                    ll vt = v1 + v2 - k;
                    if (vt < b) ++a[vt];
                    else if (vt - b + 1 <= c) c -= vt - b + 1, ++a[b - 1];
                    else ++a[vt - c], c = 0;
                    if (!c2) a.erase(it);
                }
            }
            return cnt;
        }();
        if (cnt >= 0 && ret != -1) cnt += ret;
        else cnt = -1;
    }
    fwn(cnt);
}
```

## [B 中位树 / median](https://www.luogu.com.cn/problem/P17878)

**题意：** 给定一个有 $n$ 个节点的带点权的无根树，切断其偶数条边，求产生的连通块权值和的中位数最大值。

二分 + DP，神题！

先二分答案，判断是否存在切割方案使得大于等于 $m$ 的连通块多于小于的。如果差值为偶数，此时可以任意合并，不难证明此时对块数差值的影响至多为 $1$，于是仍然可行，所以不需要判定奇偶。

考虑设 $f(u,0/1)$ 为 $u$ 连通的未封闭块权值最大值且子树内满足差值为 $g(u)-0/1$。为什么只需要维护两个呢？因为如果不是最大值，之后采取相同方案最大值一定更优；如果差值差距超过 $1$，那么即使最终封闭块是合法块（大于等于 $m$）仍然整体不会更优。所以只需维护差值不超过 $1$ 的即可。

转移就暴力做，这里为了方便书写建立 $h(j)$ 来暂存结果，于是枚举 $x,y$，就有：
$$
\begin{aligned}
h(x+y+1)&=\max(f(u,x)+f(v,y)) \\
h(x+y+2-2[f(v,y)\ge m]) &= \max(f(u,x)) \\
f(u,0/1)&=h(j+0/1) \\
g(u)&=\sum( g(v)+1-j)
\end{aligned}
$$

最后封闭根节点 $1$ 所在的块。枚举 $t\in\{0,1\}$，如果某个状态使 $g(1)-t+2[f(1,t)\ge m]-1>0$，就判定可行。

```cpp
const ll I = -2e18;
void solve() {
    int n;
    fr(n);
    vector<ll> w(n + 1);
    frn(w, n);
    vector<vector<int>> gr(n + 1);
    for (int i = 1, u, v; i < n; ++i)
        fr(u, v), gr[u].emplace_back(v), gr[v].emplace_back(u);
    auto check = [&](ll m) -> bool {
        vector<array<ll, 2>> f(n + 1, { I, I });
        vector<ll> g(n + 1);
        auto dfs = [&](this auto&& self, int u, int fa) -> void {
            f[u][0] = w[u];
            for (int v : gr[u]) {
                if (v == fa) continue;
                self(v, u);
                auto h = array { I, I, I, I };
                for (int x = 0; x < 2; ++x) {
                    for (int y = 0; y < 2; ++y) {
                        if (f[u][x] <= I || f[v][y] <= I) continue;
                        h[x + y + 1] = max(h[x + y + 1], f[u][x] + f[v][y]);
                        int z = x + y + 1 + (f[v][y] >= m ? -1 : 1);
                        if (z < 4) h[z] = max(h[z], f[u][x]);
                    }
                }
                for (int i = 0; i < 3; ++i) {
                    if (h[i] > I) {
                        g[u] += g[v] + 1 - i, f[u][0] = h[i],
                                              f[u][1] = h[i + 1];
                        break;
                    }
                }
            }
        };
        return dfs(1, 0),
               max((f[1][0] >= m ? 1 : -1) + g[1],
                   (f[1][1] >= m ? 1 : -1) + g[1] - 1)
                   > 0;
    };
    ll l = -3e18, r = 3e18;
    while (l < r) {
        ll m = (l + r + 1) >> 1;
        if (check(m)) l = m;
        else r = m - 1;
    }
    fwn(l);
}
```