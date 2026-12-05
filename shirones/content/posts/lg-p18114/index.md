---
title: "P18114 [入门赛 #54] 找搭档"
published: 2026-12-01
description: 手写链表模拟并优化
tags: [洛谷, 模拟]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P18114](https://www.luogu.com.cn/problem/P18114)

**题意：** 给长度为 $n$ 的正整数序列 $h_i$，反复进行配对直到无法继续，每轮选择身高差绝对值较小的相邻学生，两侧差值相等时选左侧。只有一个邻居时选该邻居，没有邻居时跳过。互相选择的两人配对，并在本轮结束时同时离开。求每名学生离开的轮次，从未配对则输出 $0$。

## 思路

你管这叫 Div. 4 最后一题？我还以为是 Div. 3 呢。谁家 Div. 4 最后一题 1800。

先考虑平方做法。先维护一个链表，每个位置维护当前左右相邻位置，然后每轮判断相邻位置是否匹配，然后统一删去。这样是平方的。

考虑优化，注意到每次需要新判断的位置只有新删除的位置的相邻位置。每个位置只会被删一次，每次删除最多触发常数次新判断，所以链表更新与检查的总次数是线性的。下面的实现用 `set` 去重，时间复杂度为 $O(n\log n)$。

## 代码

```cpp
void solve() {
    int n;
    fr(n);
    vector<int> a(n + 2), l(n + 2), r(n + 2), ans(n + 2);
    frn(a, n);
    for (int i = 1; i <= n; ++i) r[i] = i + 1, l[i] = i - 1;
    auto getfr = [&](int x) {
        if (!l[x]) return r[x];
        if (r[x] > n) return l[x];
        return abs(a[r[x]] - a[x]) < abs(a[l[x]] - a[x]) ? r[x] : l[x];
    };
    queue<pair<int, int>> q;
    auto check = [&](int x) {
        if (x <= 0 || x > n || r[x] > n) return;
        if (getfr(x) == r[x] && x == getfr(r[x])) q.emplace(x, r[x]);
    };
    for (int i = 1; i < n; ++i) check(i);
    for (int c = 1; q.size(); ++c) {
        set<int> d, af;
        while (q.size()) {
            auto [x, y] = q.front();
            q.pop();
            if (r[x] != y || getfr(x) != y || getfr(y) != x) continue;
            d.emplace(x), d.emplace(y);
        }
        if (d.empty()) break;
        for (int x : d) {
            af.emplace(r[x]), af.emplace(l[x]), ans[x] = c;
            r[l[x]] = r[x], l[r[x]] = l[x];
        }
        for (int x : af) {
            check(x);
            if (l[x]) check(l[x]);
        }
    }
    for (int i = 1; i <= n; ++i) fw(ans[i]), fw(' ');
}
```
