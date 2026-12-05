---
title: "CF2288 (Div. 2) 做题记录"
published: 2026-11-22
description: 贪心+模拟、构造、二分+贪心+双指针
tags: [Codeforces, 模拟赛, "Div. 2"]
category: 题解
lang: zh_CN
draft: false
---
AK-1 rk444，打得挺好，虽然中间有些题吃了一大堆罚时，要不然还能高一点。

## [A. Youmu Konpaku and the Duel](https://codeforces.com/contest/2288/problem/A)

**题意：** 有一个生命值为 $x$ 的怪物，你初始攻击力为 $1$，每回合可以蓄力增加 $1$ 攻击力或者直接攻击造成攻击力大小的伤害并使攻击力下降 $1$（不会小于 $1$）。求击杀怪物的最少回合。

考虑直接贪心。不难发现最优情况就是一直蓄力，然后连续攻击几次直到击杀。每回合比较蓄力和攻击造成的伤害大小，选择较大的一个即可。

维护蓄力后的攻击力和连续攻击次数。多蓄力一次会提高已有攻击的总伤害，多攻击一次则增加末次攻击的伤害。每次选总伤害增量较大的操作。

```cpp
void solve() {
    int n, ans = 0;
    fr(n);
    if (n == 1) return fwn(1);
    for (int cur = 1, l = 1; n > 0; ++ans) {
        if (max(1, cur - l) <= l) ++cur, n -= l;
        else ++l, n -= max(1, cur - l);
    }
    fwn(ans);
}
```

## [B1. Yukari Yakumo and the Boundary Stones (Easy Version)](https://codeforces.com/contest/2288/problem/B1)

**题意：** 给定长度为 $n$ 的字符串（由 `+` 和 `-` 组成）和 $x$ 个 $1$，$y$ 个 $2$。选择字符串的一个前缀使得从左到右遍历该前缀时如果遇到 `+` 选择 $1$ 就将其变为 $2$，选择 $2$ 就增加一个 $2$；如果遇到 `-` 选择 $1$ 就将其删除，选择 $2$ 就将其变为 $1$。选择一个前缀长度使得最终剩余数字个数最大，求该最大值。

直接贪心模拟，注意到数据范围，直接暴力枚举所有前缀，如果遇到 `+` 那么直接贪心选 $2$，如果遇到 `-`，就先看能否把一个 $2$ 降为 $1$ 而仍保留另一个 $2$。如果只剩一个 $2$、当前前缀后面还有 `+` 且还有 $1$，就先删一个 $1$，把这个 $2$ 留给后面的 `+`。

赛场上给 $2$ 降级时忘记增加 $1$ 的个数，卡了一会。

```cpp
void solve() {
    int n, x, y;
    fr(x, y, n);
    string s;
    fr(s), s = ' ' + s;
    int ans = x + y;
    for (int p = 1; p <= n; ++p) {
        map<int, int> cnt;
        cnt[1] = x, cnt[2] = y;
        for (int i = 1; i <= p; ++i) {
            if (s[i] == '+') {
                if (cnt[2]) ++cnt[2];
                else if (cnt[1]) --cnt[1], ++cnt[2];
                else cnt[1] = cnt[2] = -1e9;
            } else {
                bool f = 0;
                for (int j = i + 1; j <= p; ++j) f |= (s[j] == '+');
                if (cnt[2] > 1) --cnt[2], ++cnt[1];
                else if (f && cnt[1]) --cnt[1];
                else if (cnt[2] == 1) --cnt[2], ++cnt[1];
                else cnt[1] = cnt[2] = -1e9;
            }
        }
        ans = max(ans, cnt[1] + cnt[2]);
    }
    fwn(ans);
}
```

## [B2. Yukari Yakumo and the Boundary Stones (Hard Version)](https://codeforces.com/contest/2288/problem/B2)

**题意：** 交互题。给定正整数 $n$，你需要构造一个字符串交给评测，评测会根据该字符串选出一个使得最终数字个数最大的前缀并返回选择的前缀长度（如果有相同个数就返回最短长度），你需算出评测中的所有数字之和。

梦里想到的结论（）

对一个 $2$ 执行一次 `+` 会复制出另一个 $2$，随后两个 `-` 可以各把一个 $2$ 降成 $1$。因此，一个 `+--` 单元可以把一个 $2$ 变成两个 $1$，于是直接输出一个这样的循环串，如果没有 $2$ 了就不会继续选择，于是 $2$ 的个数就是 $\lfloor\frac{k+2}{3}\rfloor$，$k$ 为返回值。

注意求的是所有数字之和，我因此吃 -3（甚至返回 TLE 给我骗了）。

```cpp
inline void solve() {
    int n, k;
    cin >> n;
    for (int i = 1; i <= n; ++i) cout << "+--";
    cout << endl, cin >> k;
    if (k < 0) exit(0);
    cout << n + (k + 2) / 3 << endl;
}
```

## [C. Reimu Hakurei and the Youkai](https://codeforces.com/contest/2288/problem/C)

**题意：** 有 $n$ 个怪物，每个血量为 $a_i$，你每次可以选择小于 $n$ 的怪物同时造成 $x$ 伤害，如果没有一个怪物被杀死就造成 1 的代价否则无代价。求只保留一只怪物的最小代价。

发现直接贪心选保留血量最大的怪物肯定最优，然后每个怪物需要被攻击的次数就是 $\lceil\frac{a_i}x\rceil$，然后不妨钦定从小到大进行操作，显然如果次数小于等于 $i$，轮到它的时候就能被杀死，即答案为 $\max_{i}\max(0,\lceil\frac{a_i}x\rceil-i)$。

```cpp
void solve() {
    int n, x;
    fr(n, x);
    vector<int> a(n + 1);
    frn(a, n), ranges::sort(a);
    for (int i = 1; i < n; ++i) a[i] = (a[i] + x - 1) / x;
    int ans = 0;
    for (int i = 1; i < n; ++i) ans = max(ans, a[i] - i);
    fwn(ans);
}
```

## [D. Satori Komeiji and the Metro](https://codeforces.com/contest/2288/problem/D)

**题意：** 有 $n$ 个车站，你需要决定两辆列车分别在哪些站停留，每个站停留的时间为 $a_i$，求乘客最长乘坐用时的最小值。其中乘客不会换乘，用时为中途经过的站的停留时间之和。

这个 2000 分吗，感觉有点水了？

显然二分答案，判断是否存在列车方案使得最长用时不超过 $mid$。考虑如何判断。显然一辆列车必须经过所有车站，否则就有乘客没法去所有站。

停留时间为正，因此对任一车站，乘坐站站停的列车时，最耗时的行程可从通往两个端点的行程中找到。

代码用前缀和找两组必停站。若 $i\rightarrow n$ 乘坐站站停的列车会超时，第二辆车就必须停靠 $i$ 和 $n$，这样的 $i$ 构成一个前缀。类似地，若 $1\rightarrow j$ 会超时，第二辆车就必须停靠 $1$ 和 $j$，这样的 $j$ 构成一个后缀。最后检查这两段的停留时间之和是否超过二分上限。

```cpp
void solve() {
    int n;
    fr(n);
    vector<ll> a(n + 1), s(n + 1);
    for (int i = 1; i <= n; ++i) fr(a[i]), s[i] = s[i - 1] + a[i];
    auto check = [&](ll mid) -> bool {
        int i = 1, j = n;
        for (; i <= n && s[n] - s[i - 1] > mid; ++i);
        for (; j >= 1 && s[j] > mid; --j);
        return s[i - 1] + s[n] - s[j] <= mid;
    };
    ll l = 0, r = 1e14;
    while (l < r) {
        ll mid = (l + r) >> 1;
        if (check(mid)) r = mid;
        else l = mid + 1;
    }
    fwn(l);
}
```