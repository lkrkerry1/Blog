---
title: "CF2289 (Div. 2) 做题记录"
published: 2026-11-22
description: "因数奇偶博弈、双指针计数、单调栈数子段、前缀和转逆序对 + 树状数组、树上维护堆启发式合并+倍增贪心取点"
tags: [Codeforces, 模拟赛, "Div. 2"]
category: 题解
lang: zh_CN
draft: false
---
乐。rk800 喜提 -22。不会做 E 导致的。

## [A. Problem from Dolgoderevenskoye](https://codeforces.com/contest/2289/problem/A)

**题意：** 给定 $n$，两个人分别从 $n$ 的因数中取数，两个人取数的奇偶不同，取不了的人败。判断先手能否取胜。

注意到模四余二的数奇偶因数个数相同，于是该情况必败，其他必胜。

```cpp
void solve() {
    ll x;
    fr(x);
    if (x % 2 == 0 && x % 4) fwn("No");
    else fwn("Yes");
}
```

## [B. Problem from Chebarkul](https://codeforces.com/contest/2289/problem/B)

**题意：** 给定长度为 $n$ 的正整数数组和正整数 $k$，判断所有长度为 $k$ 的子序列对应位置相等的位置个数。

这个对应相等其实就是 $a_i=a_{i+1}=\dots=a_{n-k+i}$，然后双指针数满足这个的 $i$ 个数即可。

```cpp
void solve() {
    int n, k, ans = 0;
    fr(n, k);
    vector<int> a(n + 2);
    frn(a, n);
    if (n == k) return fwn(n);
    for (int i = 1, j = 1; i <= n + 1; ++i) {
        if (a[i] != a[j]) ans += max({ 0, i - j - n + k }), j = i;
    }
    fwn(ans);
}
```

## [C. Problem from Ust-Katav](https://codeforces.com/contest/2289/problem/C)

**题意：** 给定长度为 $n$ 的排列 $p_i$，求排列中不存在相同长度且最小值相等的子段个数。

前面想正难则反想半天，然后发现正不难（）。

先求出每个数左边和右边第一个比他小的数，记作 $l_i,r_i$，然后考虑他们与当前位置的距离。

如果这个距离很近（$\min(i-l_i,r_i-i)=1$）那么就可以向一侧一直扩展到比自己小的前一个数都合法，答案为两个的和再减去重复的只选自己。

如果距离比较远，那么就只有两个情况符合题意，整段全选和只选自己（其他都可以平移从而不合法）。

```cpp
void solve() {
    ll n, ans = 0;
    fr(n);
    vector<int> a(n + 1), pre(n + 1), nxt(n + 1, n + 1);
    frn(a, n);
    stack<int> s;
    for (int i = 1; i <= n; ++i) {
        while (s.size() && a[s.top()] > a[i]) s.pop();
        if (s.size()) pre[i] = s.top();
        s.emplace(i);
    }
    while (s.size()) s.pop();
    for (int i = n; i >= 1; --i) {
        while (s.size() && a[s.top()] > a[i]) s.pop();
        if (s.size()) nxt[i] = s.top();
        s.emplace(i);
    }
    for (int i = 1; i <= n; ++i) {
        int a = i - pre[i], b = nxt[i] - i;
        if (min(a, b) == 1) ans += a + b - 1;
        else ans += 2;
    }
    fwn(ans);
}
```

## [D. Problem from Yuzhnouralsk](https://codeforces.com/contest/2289/problem/D)

**题意：** 给定长度为 $n$ 的整数数组，每次可以选择一个整数 $i\in[2,n]$，依次进行 $a_{i-1}\leftarrow a_{i-1}+a_i, a_{i+1}\leftarrow a_{i+1}+a_i(i<n), a_i\leftarrow -a_i$，求能否使最后数组全部非负且求最小操作次数。

经典 trick！这种相邻操作优先考虑差分和前缀和，这题是前缀和。

注意到操作依次相当于将前缀和 $s_{i-1}$ 和 $s_i$ 交换，最终情况是要将 $s_i$ 从小到大排序并且第一个不能为负数。直接遍历一遍寻找是否有负数就能判无解，然后交换次数由结论就是逆序对个数，用树状数组统计即可。

```cpp
void solve() {
    int n;
    fr(n);
    vector<ll> a(n + 1);
    frn(a, n);
    for (int i = 1; i <= n; ++i) a[i] += a[i - 1];
    for (int i = 1; i <= n; ++i)
        if (a[i] < 0) return fwn(-1);
    auto b = a;
    ranges::sort(b), b.erase(unique(b.begin(), b.end()), b.end());
    int m = b.size();
    vector<ll> tr(m + 1);
    for (auto& x : a) x = ranges::lower_bound(b, x) - b.begin() + 1;
    auto mod = [&](int p) {
        for (; p <= m; p += p & -p) ++tr[p];
    };
    auto qry = [&](int p) {
        int ans = 0;
        for (; p; p -= p & -p) ans += tr[p];
        return ans;
    };
    ll ans = 0;
    for (int i = n; i >= 1; --i) { ans += qry(a[i] - 1), mod(a[i]); }
    fwn(ans);
}
```

## [E. The Problem from Silach](https://codeforces.com/contest/2289/problem/E)

**题意：** 给定 $n$ 名选手，编号 $1$ 到 $n$ 同时表示各自的力量，另给一个正整数 $d$，如果两个人力量差距不小于 $d$，那么力量较小的人胜出。比赛采用单淘汰制。接下来给出 $n-1$ 对编号，每对指定一场比赛的两个来源。编号不超过 $n$ 时表示选手，否则表示对应一场比赛的胜者。求每名选手最多能参加的场数。

树论好题。

注意到这样建树出来是个二叉树，考虑每个点上维护一个大根堆存储可能到达的人以及能到达这里的最大力量，于是合并时，力量小于对侧最大力量加 $d$ 的选手才能晋级。先弹掉力量大于或等于这个阈值的人，然后启发式合并堆并更新最大值即可。

再考虑如何查询答案。对于编号为 $x$ 的选手，只有当沿途每个祖先保存的最大力量都不小于 $x$ 时，才能一路晋级。倍增时预处理 $2^k$ 级祖先及这段路径上各祖先的最大力量的最小值，路径不含当前节点。查询时用这个最小值和 $x$ 比较，贪心向上跳。最终停在最上方的点，实现时取巧，利用根节点父亲定义为 $0$ 和根节点深度相等，返回停留点的父亲。答案为两者深度之差。

```cpp
void solve() {
    int n, d;
    fr(n, d);
    vector<pair<int, int>> gr(n << 1);
    for (int i = 1, u, v; i < n; ++i) fr(u, v), gr[i + n] = { u, v };
    vector<priority_queue<int>> tr(n << 1);
    vector<int> m(n << 1), dep(n << 1);
    for (int i = 1; i <= n; ++i) tr[i].emplace(i), m[i] = i;
    array<vector<int>, 20> f, mn;
    for (auto& x : mn) x.resize(n << 1, 0);
    for (auto& x : f) x.resize(n << 1, 0);
    auto dfs = [&](this auto&& self, int u) -> void {
        if (u <= n) return;
        auto [x, y] = gr[u];
        f[0][x] = f[0][y] = u, dep[x] = dep[y] = dep[u] + 1;
        for (int i = 1; i < 20; ++i)
            f[i][x] = f[i - 1][f[i - 1][x]], f[i][y] = f[i - 1][f[i - 1][y]];
        self(x), self(y);
        while (tr[x].size() && tr[x].top() >= m[y] + d) tr[x].pop();
        while (tr[y].size() && tr[y].top() >= m[x] + d) tr[y].pop();
        if (tr[x].size() > tr[y].size()) swap(x, y);
        swap(tr[u], tr[y]);
        while (tr[x].size()) tr[u].emplace(tr[x].top()), tr[x].pop();
        m[u] = tr[u].top();
    };
    auto dfs2 = [&](this auto&& self, int u) -> void {
        if (!u) return;
        mn[0][u] = m[f[0][u]];
        for (int i = 1; i < 20; ++i)
            mn[i][u] = min(mn[i - 1][u], mn[i - 1][f[i - 1][u]]);
        self(gr[u].first), self(gr[u].second);
    };
    dfs((n << 1) - 1), dfs2((n << 1) - 1);
    auto calc = [&](int u) -> int {
        for (int i = 19, x = u; i >= 0; --i)
            if (mn[i][u] >= x) u = f[i][u];
        return f[0][u];
    };
    for (int i = 1; i <= n; ++i) fw(dep[i] - dep[calc(i)]), fw(" \n"[i == n]);
}
```