---
title: "洛谷 CCPC 2026 长春重现赛 做题记录"
published: 2026-12-01
description: "Ad-hoc 场"
tags: [洛谷, xCPC, 模拟赛]
category: 题解
lang: zh_CN
draft: false
---
想着说借这个模拟一下周六的校队选拔，结果状态不好被薄纱了，没想到选拔赛和这个作答感受极其接近。说真的，真应该仔细研究这一套题的。可惜了。

## [A 又一道纸笔问题](https://www.luogu.com.cn/problem/P18091)

**题意：** 给一个 $n\times m$ 自然数矩阵 $a_{ij}$，每次可以选一段连续的列中行坐标单调不降的点将其减去 $1$，求最终将整个矩阵变为 $0$ 需要最少的操作次数。

比较巧妙的贪心题。

首先第一列肯定每一个数都会贡献对应大小次操作，然后我们可以逐列处理，每次可以连接到上一列的序列，并且从上到下处理即可保证行坐标单调不降。可以维护当前剩余可以选择的序列（每到新的一行加上左边一列），以及当前已经成功匹配的数量，还有当前列的总数，答案贡献就是其差值。

```cpp
void solve() {
    int n, m;
    fr(n, m);
    vector<vector<ll>> a(n + 1, vector<ll>(m + 1));
    for (int i = 1; i <= n; ++i) frn(a[i], m);
    ll ans = 0;
    for (int i = 1; i <= m; ++i) {
        ll l = 0, t = 0, s = 0;
        for (int j = 1; j <= n; ++j) {
            l += a[j][i - 1], t += min(l, a[j][i]);
            s += a[j][i], l -= min(l, a[j][i]);
        }
        ans += s - t;
    }
    fwn(ans);
}
```

## [C 无忧旋律](https://www.luogu.com.cn/problem/P18093)

**题意：** 给一个长度为 $n$ 的正整数序列以及一个正整数 $k$，求将序列变换为长度为 $k$ 的循环位移反复重复的最少改变的位置数。

被签到题卡 1h 的来了。

显然若某个位置满足是循环位移重复，可以考虑对 $k$ 的余数，就有：
$$
a_i-i\equiv c\pmod{k}
$$
然后如果原来的数已经大于 $k$，显然需要修改，不超过的数就放进余数桶里即可。最后用 $n$ 减去计数最多的余数桶中的元素个数。

```cpp
void solve() {
    int n, k;
    fr(n, k);
    vector<int> a(n + 1);
    frn(a, n);
    unordered_map<int, int> cnt;
    for (int i = 1; i <= n; ++i)
        if (a[i] <= k) ++cnt[((a[i] - i) % k + k) % k];
    int ans = 0;
    for (auto [x, c] : cnt) ans = max(ans, c);
    fwn(n - ans);
}
```

## [J 送给好友的惊喜](https://www.luogu.com.cn/problem/P18100)

**题意：** 给定正整数 $n,m,k$，随后给出 $m$ 组关系 $a_x\operatorname{and}a_y=z$，求是否存在一个长度为 $n$ 且各元素均满足 $0\le a_i<2^k$ 的整数数组满足上述所有关系，并求其和最小值。

位运算+贪心。

和最小显然就是尽量少取 $1$，然后给定的按位与关系中为 $1$ 的位置必须为 $1$，将这些位置全部设置为 $1$。全部做完后，再检查每条约束中 $z$ 为 $0$ 的位。如果 $a_x$ 和 $a_y$ 在该位都为 $1$，则无解。

```cpp
void solve() {
    int n, m, k;
    fr(n, m, k);
    vector<int> a(n + 1);
    vector<tuple<int, int, int>> d(m);
    for (auto& [x, y, z] : d) fr(x, y, z);
    for (auto [x, y, z] : d) {
        for (int i = 0; i < k; ++i)
            if (z >> i & 1) a[x] |= (1 << i), a[y] |= (1 << i);
    }
    for (auto [x, y, z] : d) {
        for (int i = 0; i < k; ++i)
            if (!(z >> i & 1) && (((a[x] >> i) & (a[y] >> i)) & 1))
                return fwn(-1);
    }
    fwn(accumulate(a.begin() + 1, a.end(), 0ll));
}
```

## [M 余镜](https://www.luogu.com.cn/problem/P18103)

**题意：** 给定一个长度为 $n$ 的自然数数列，以及正整数 $M$，求在模 $m(2\le m\le M)$ 意义下的回文子串个数。

数学好题！

先观察一下模 $m$ 意义下的回文意味着什么，$a_l\equiv a_r(\mod m)$，也就是 $0\equiv|a_l-a_r|(\mod m)$。

考虑枚举回文串的中间点向两侧扩展，扩展过程中合并最大公因数。假设最终得到的公因数为 $g$，那么能够贡献答案的模数应当整除 $g$。于是先预处理所有数的因数，当 $g>0$ 时，只统计满足 $2\le m\le M$ 的因数，预处理的因数个数减一用来去掉 $1$。如果 $g=0$，说明子段中的每对对称元素都相等，所有 $2\le m\le M$ 均可，贡献为 $M-1$。

```cpp
void solve() {
    int n, m;
    fr(n, m);
    vector<int> a(n + 1), d(m + 1);
    for (int i = 1; i <= m; ++i)
        for (int j = i; j <= m; j += i) ++d[j];
    frn(a, n), d[0] = m;
    ll ans = 0;
    for (int i = 2; i < n; ++i)
        for (int j = 1, g = 0; i - j >= 1 && i + j <= n; ++j)
            g = gcd(g, abs(a[i - j] - a[i + j])), ans += d[g] - 1;
    for (int i = 1; i < n; ++i)
        for (int j = 0, g = 0; i - j >= 1 && i + j + 1 <= n; ++j)
            g = gcd(g, abs(a[i - j] - a[i + j + 1])), ans += d[g] - 1;
    fwn(ans);
}
```