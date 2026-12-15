---
title: "P6477 [NOI Online #2 提高组] 子序列问题"
published: 2026-12-15
description: 扫描线与线段树维护所有子段的不同元素个数平方和
tags: [洛谷, 扫描线, 线段树]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P6477](https://www.luogu.com.cn/problem/P6477)

**题意：** 给一个长度为 $n$ 的正整数组，求所有子段不同数的个数的平方和。

## 思路

看到所有子段考虑扫描线，先插入当前位置，维护当前前缀每个位置到当前位置的不同个数平方和。考虑插入一个数 $a_i=x$ 有什么影响。

发现可以动态维护每个数上一次出现的位置 $pos_x$，如果位置 $j\le pos_x$，于是加入新元素对 $[j,i]$ 区间的不同个数无影响。反之有影响，要进行区间加一。维护的是区间平方和，考虑线段树：$\sum(a_i+x)^2=\sum a_i^2+2x\sum a_i+cx^2$，直接维护区间和、区间平方和、区间大小即可。

## 代码

```cpp
const int mod = 1e9 + 7;
struct L {
    ll v = 0;
    void operator+=(L o) { v = (v + o.v) % mod; }
};
struct V {
    ll v = 0, v2 = 0, l = 0, r = 0;
    void operator+=(L o) {
        v2 = (v2 + v * o.v * 2 % mod + (r - l + 1) * o.v * o.v % mod) % mod;
        v = (v + o.v * (r - l + 1) % mod) % mod;
    }
};
V operator+(V l, V r) {
    return { (l.v + r.v) % mod, (l.v2 + r.v2) % mod, l.l, r.r };
}
void solve() {
    int n;
    fr(n);
    vector<int> a(n + 1), pre(n + 1);
    frn(a, n);
    auto b = a;
    ranges::sort(b), b.erase(unique(b.begin(), b.end()), b.end());
    for (auto& x : a) x = ranges::lower_bound(b, x) - b.begin();
    vector<V> val(n << 2 | 1);
    vector<L> laz(n << 2 | 1);
    auto ls = [](int x) { return x << 1; };
    auto rs = [](int x) { return x << 1 | 1; };
    auto build = [&](this auto&& self, int x, int l, int r) -> void {
        if (l == r) return val[x] = V { 0, 0, l, r }, void();
        int m = (l + r) >> 1;
        self(ls(x), l, m), self(rs(x), m + 1, r);
        val[x] = val[ls(x)] + val[rs(x)];
    };
    auto pushdown = [&](int x) {
        if (laz[x].v) {
            laz[ls(x)] += laz[x], laz[rs(x)] += laz[x];
            val[ls(x)] += laz[x], val[rs(x)] += laz[x], laz[x] = L();
        }
    };
    auto query = [&](this auto&& self, int x, int l, int r) -> V {
        if (l <= val[x].l && val[x].r <= r) return val[x];
        int m = (val[x].l + val[x].r) >> 1;
        pushdown(x);
        if (l > m) return self(rs(x), l, r);
        else if (r <= m) return self(ls(x), l, r);
        return self(ls(x), l, r) + self(rs(x), l, r);
    };
    auto modify = [&](this auto&& self, int x, int l, int r, L v) -> void {
        if (l <= val[x].l && val[x].r <= r) return val[x] += v, laz[x] += v;
        int m = (val[x].l + val[x].r) >> 1;
        pushdown(x);
        if (l <= m) self(ls(x), l, r, v);
        if (r > m) self(rs(x), l, r, v);
        val[x] = val[ls(x)] + val[rs(x)];
    };
    build(1, 1, n);
    ll ans = 0;
    for (int i = 1; i <= n; ++i) {
        modify(1, pre[a[i]] + 1, i, L { 1 });
        ans = (ans + query(1, 1, i).v2) % mod, pre[a[i]] = i;
    }
    fwn(ans);
}
```
