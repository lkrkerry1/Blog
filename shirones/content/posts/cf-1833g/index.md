---
title: "Codeforces 1833G Ksyusha and Chinchilla"
published: 2026-12-15
description: 用树形 DP 构造断边方案，将树分成大小为 3 的连通块
tags: [Codeforces, DP, 构造]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[Codeforces 1833G](https://codeforces.com/problemset/problem/1833/G)

**题意：** 将一棵树的若干边断开使得每个连通块的大小均为 $3$，求一种断边方案。

## 思路

树形 DP，设 $f(u)$ 为处理 $u$ 子树后剩余未分入连通块的个数，如果 $f(u)=2$，再定义 $g(u)$ 为和 $u$ 相连的且未被分入块的那个点。

合并 $u$ 的子树时，若有一个子节点留下两个点，就让这两个点与 $u$ 组成一个块。此时若还有其他子树留下未分组的点，则无解。若没有子节点留下两个点，就统计恰好留下一个点的子节点：超过两个则无解，恰好两个则与 $u$ 组成一个块，恰好一个则将该点与 $u$ 一起向上传，零个则只将 $u$ 向上传。

于是代码极其容易。记录断边时要区分父边和子边，也别漏掉 $u$ 与满足 $f(v)=0$ 的子节点 $v$ 之间的边。

## 代码

```cpp
void solve() {
    int n;
    fr(n);
    vector<vector<pair<int, int>>> gr(n + 1);
    for (int i = 1, u, v; i < n; ++i)
        fr(u, v), gr[u].emplace_back(v, i), gr[v].emplace_back(u, i);
    if (n % 3) return fwn(-1);
    vector<int> f(n + 1), g(n + 1);
    set<int> ans;
    bool ret = 0;
    auto dfs = [&](this auto&& self, int u, int fa) -> void {
        if (ret) return;
        f[u] = 1;
        array<vector<int>, 3> cnt { };
        for (auto [v, w] : gr[u]) {
            if (v == fa) continue;
            self(v, u), cnt[f[v]].emplace_back(v);
        }
        if (cnt[2].size() > 1) return ret = 1, void();
        else if (cnt[2].size() == 1) {
            if (cnt[1].size()) return ret = 1, void();
            for (auto [v, w] : gr[g[cnt[2][0]]])
                if (v != cnt[2][0]) ans.emplace(w);
            f[u] = 0;
        } else {
            if (cnt[1].size() > 2) return ret = 1, void();
            else if (cnt[1].size() == 2) {
                for (int x : cnt[1])
                    for (auto [v, w] : gr[x])
                        if (v != u) ans.emplace(w);
                f[u] = 0;
            } else if (cnt[1].size() == 1) f[u] = 2, g[u] = cnt[1][0];
        }
        for (auto [v, w] : gr[u])
            if (v != fa && !f[v]) ans.emplace(w);
    };
    dfs(1, 0);
    if (ret) fwn(-1);
    else {
        fwn(ans.size());
        for (int x : ans) fw(x), fw(' ');
        fw('\n');
    }
}
```
