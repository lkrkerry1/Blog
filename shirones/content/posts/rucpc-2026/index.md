---
title: "ICPC/CCPC 校队选拔赛 做题记录"
published: 2026-12-01
description: 模拟、Ad-hoc、构造、贪心、计数、双指针、二分
tags: [正赛, xCPC]
category: 题解
lang: zh_CN
draft: false
---
小炸，5/10，rk 16，挂 D，然后在 F 浪费了大量时间，导致没写 H。

ABC 签到，跳过。

## [D. 微宝的交易第一课](https://qoj.ac/contest/4928/problem/25325/statement/zh_cn)

**题意：** 给一个股票账本上的购入卖出以及参考价，确定最优价格以及股数分配，其中最优价格依次满足：成交量最大，申报股数差值最小，与参考价格差距最小，价格最小。分配时按照市场最有效率进行分配（买单按报价从高到低分配，卖单按报价从低到高分配，同价时先申报者优先）。

小模拟，对账本排序，然后求出最优价格并依题意分配即可。当时没时间检查写挂了，下面贴的是赛后修正的代码。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

int main() {
    cin.tie(0)->sync_with_stdio(0);
    ll n, r, mn = 1e9, mx = 0;
    cin >> n >> r;
    vector<tuple<ll, ll, ll>> b, s;
    vector<ll> ps, ans(n + 1);
    for (ll i = 1, p, q; i <= n; ++i) {
        char op;
        cin >> op >> p >> q, ps.emplace_back(p);
        if (op == 'B') b.emplace_back(p, -i, q), mx = max(mx, p);
        else s.emplace_back(p, i, q), mn = min(mn, p);
    }
    if (mx < mn) {
        cout << "0 0\n";
        for (int i = 1; i <= n; ++i) cout << " 0";
        cout << '\n';
        return 0;
    }
    ranges::sort(b, greater { }), ranges::sort(s);
    auto gpv = [&](int pa) -> tuple<ll, ll, ll> {
        ll bp = 0, sp = 0, vp = 0, br = 0, sr = 0;
        for (auto [p, i, q] : b) {
            if (p >= pa) bp += q;
            if (p > pa) br += q;
        }
        for (auto [p, i, q] : s) {
            if (p <= pa) sp += q;
            if (p < pa) sr += q;
        }
        vp = min(bp, sp);
        if (vp > 0 && br <= vp && sr <= vp) return { bp, sp, vp };
        else return { 0, 0, -1 };
    };
    ranges::sort(ps, [&](int pa, int pb) {
        auto [bpa, spa, vpa] = gpv(pa);
        auto [bpb, spb, vpb] = gpv(pb);
        if (vpa != vpb) return vpa > vpb;
        if (abs(spa - bpa) != abs(bpb - spb))
            return abs(spa - bpa) < abs(bpb - spb);
        if (abs(pa - r) != abs(pb - r)) return abs(pa - r) < abs(pb - r);
        return pa < pb;
    });
    cout << ps[0] << ' ';
    auto [bp, sp, vp] = gpv(ps[0]);
    cout << vp << '\n';
    ll t = vp;
    for (auto [p, i, q] : b) { ans[-i] = min(q, t), t -= min(q, t); }
    t = vp;
    for (auto [p, i, q] : s) { ans[i] = min(q, t), t -= min(q, t); }
    for (int i = 1; i <= n; ++i) cout << ans[i] << ' ';
    cout << '\n';
    return 0;
}
```

## [E. 冒泡排序](https://qoj.ac/contest/4928/problem/25321/statement/zh_cn)

**题意：** 给定两个长度为 $n$ 的排列，每次操作选择一个前缀最大值与其后面的数交换。求将两个排列变成相同的排列需要的最小次数。

第四题开的这个，据说有一定难度，但其实感觉还好？

首先考虑两个排列的最大值的位置，显然肯定可以向后移动直到相等。在其后面的元素不可能直接调整位置，于是找到对齐后最靠右的不同位置，再把两边的最大值都向右移动到该位置，保证最大值之后的后缀完全相同。此时问题规模就会缩小一个常数。复杂度 $O(n^2)$。以下是赛时代码。

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
const int N=6005;
int p[N],q[N];

int main(){
    cin.tie(0)->sync_with_stdio(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;++i)cin>>p[i];
    for(int i=1;i<=n;++i)cin>>q[i];
    ll ans=0;
    for(int k=n;k>=1;--k){
        int pp=0,qp=0;
        for(int i=1;i<=n;++i){
            if(p[i]>p[pp])pp=i;
            if(q[i]>q[qp])qp=i;
        }
        if(pp<qp){
            for(int i=pp;i<qp;++i)++ans,swap(p[i],p[i+1]);
            pp=qp;
        }
        if(qp<pp){
            for(int i=qp;i<pp;++i)++ans,swap(q[i],q[i+1]);
            qp=pp;
        }
        int ls=pp;
        for(int i=n;i>pp;--i)if(p[i]!=q[i]){ls=i;break;}
        if(ls!=pp){
            for(int i=pp;i<ls;++i)ans+=2,swap(p[i],p[i+1]),swap(q[i],q[i+1]);
            pp=qp=ls;
        }
        n=pp-1;
    }
    cout<<ans;
    return 0; 
}
```

## [F. 大站快车](https://qoj.ac/contest/4928/problem/25320/statement/zh_cn)

**题意：** 地铁站有快慢车，快车每 $kh$ 一趟，到目的地需 $b$ 个单位时间。慢车每 $h$ 一趟，到目的地需 $a$ 个单位时间。求 $[l,r]$ 整数时间点中坐快车快于坐慢车的时间点数。

简单数数，但有一定细节。

考虑设时间点为 $t=yhk-xh-m$，于是题目条件就是 $m+a>xh+m+b$，这样就能求出 $x$ 的一个上界 $\min(k-1,\lceil\frac{a-b}h\rceil-1)$，然后类似数位 dp 的想法数合法情况。这里 $0\le x<k$，$0\le m<h$。计算前缀时，$y$ 小于最大值的整块直接计数，其中 $x$ 还要满足上述上界。$y$ 取最大值时，再根据前缀端点限制 $xh+m$ 的最小值。

回忆考场原做法：$t=yhk+xh+m$，然后题目条件是 $h-m+a>kh-xh-m+b$。然后类似做即可。但这里的 $x,y,m$ 不能直接计算，应该先减一取模再加回去，否则不满足上述拆分！

## [G. 挑战 Subset-Sum](https://qoj.ac/contest/4928/problem/25317/statement/zh_cn)

**题意：** 在正整数递增序列中删除 $m$ 个闭区间后重新排起来，求和为 $x$ 的段落个数。

这啥啊这是。

发现区间和最小为 $\frac{(n+1)n}2$，于是长度为 $O(\sqrt x)$ 级别，考虑从小到大枚举长度，然后由于长度增加，左端点向左单调，于是可以类似双指针扫过来。

考虑将删除区间反过来理解，当作只有互补的区间。排除掉空区间和超过 $x$ 的区间后剩余 $O(m)$ 个区间。

然后维护一个滑动窗口从右边向左移动，设当前和为 $s$，长度为 $k$。若 $s>x$，那么应该向左移动区间。反之，如果直接相等就增加答案，并且向左扩展一格区间。

考虑向左移动时如何快速移动到最优位置。给每一段维护一个当前位置相对于原来位置的偏移量 $c_i$，于是 $c_i=l_i-st_i$，$st$ 为当前实际位置。于是向左平移一格就会使和变为 $s-k-c_q+c_p$，其中新左端点位于第 $p$ 段，原来的右端点位于 $q$ 段。移动时每次直接移到相邻边界，或者直接移到离目标位置最近的地方：$\lceil\frac{s-x}d\rceil$，其中 $d$ 就是上面的变化量。

于是复杂度为 $O(\sqrt x+m)$。代码实现有一定难度。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;

int main() {
    cin.tie(0)->sync_with_stdio(0);
    ll x, m, pr = 1, c = 0, ans = 0;
    cin >> x >> m;
    vector<array<ll, 3>> seg;
    for (int i = 1; i <= m; ++i) {
        ll l, r;
        cin >> l >> r;
        if (l > x) continue;
        if (l > pr) seg.emplace_back(array { pr - c, l - c - 1, c });
        r = min(r, x), pr = r + 1, c += (r - l + 1);
    }
    if (pr <= x) seg.emplace_back(array { pr - c, x - c, c });
    ranges::reverse(seg);
    if (!seg.size()) {
        cout << "0\n";
        return 0;
    }
    for (ll k = 1, p = 0, q = 0, l = seg[0][1], r = seg[0][1], s = -1;;) {
        while (p < seg.size() && seg[p][0] >= l) ++p;
        while (q < seg.size() && seg[q][0] > r) ++q;
        if (s == -1) s = seg[0][2] + l;
        if (s > x) {
            if (l == 1) break;
            ll d = seg[q][2] - seg[p][2] + k, t = (s - x + d - 1) / d;
            t = min({ t, l - seg[p][0], r - seg[q][0] + 1 }), l -= t;
            r -= t, s -= t * d;
        } else {
            if (s == x) ++ans;
            if (l == 1) break;
            --l, ++k, s += seg[p][2] + l;
        }
    }
    cout << ans << '\n';
}
```

## [H. 哈密瓜回路问题](https://qoj.ac/contest/4928/problem/25318/statement/zh_cn)

**题意：** 交互题。交互库内有一个点数为 $n$ 的完全图，边权为零或一。你可以询问不超过 $2n$ 条边的边权，构造一个哈密顿回路使得回路中的零权边与一权边分别相邻。

比较可惜没能仔细想这个题。妙妙构造。

注意到 $n=3$ 时任意三角形均满足题意，于是我们先用三次询问得知三角形的边权。设 $a$ 为两侧边权不相等的位置（如果没有就任意选一个点）。

考虑插入一个新的点，先查询新的点和 $a$ 之间的边权，然后将新的点与 $a$ 和 $a$ 边权相反的一侧相连，不难证明这样一定是可行的。然后使用链表维护 $a$ 的位置即可。如图：

![](img/pasted-20261205161814-75307f2f.svg)

此处新加入 $4$ 点，它和 $a$ 的边权与 $a$ 右侧互异，于是连向右边。

代码是容易的，但要注意链表维护的细节和移动 $a$。

```cpp
#include <bits/stdc++.h>

using namespace std;

int main() {
    int n;
    cin >> n;
    if (n == 3) return cout << "! 1 2 3" << endl, 0;
    vector<int> nxt(n + 1), e(n + 1), pre(n + 1);
    int a = 1;
    for (int i = 1; i <= 3; ++i) {
        cout << "? " << i << " " << i % 3 + 1 << endl;
        cin >> e[i], nxt[i] = i % 3 + 1, pre[i % 3 + 1] = i;
    }
    if (e[1] == e[2]) a = 3;
    if (e[1] == e[3]) a = 2;
    for (int i = 4; i <= n; ++i) {
        cout << "? " << i << ' ' << a << endl, cin >> e[i];
        if (e[i] == e[a]) {
            cout << "? " << i << ' ' << pre[a] << endl, cin >> e[pre[a]];
            nxt[i] = a, pre[i] = pre[a], nxt[pre[a]] = i, pre[a] = i;
            if (e[pre[i]] == e[i]) a = pre[i];
            else a = i;
        } else {
            cout << "? " << i << ' ' << nxt[a] << endl;
            cin >> e[a], swap(e[a], e[i]);
            pre[nxt[a]] = i, nxt[i] = nxt[a], nxt[a] = i, pre[i] = a;
            if (e[i] == e[a]) a = nxt[i];
            else a = i;
        }
    }
    cout << "! 1";
    for (int u = nxt[1]; u != 1; u = nxt[u]) cout << ' ' << u;
    cout << endl;
    return 0;
}
```

## [I. 看行李（困难版）](https://qoj.ac/contest/4928/problem/25323/statement/zh_cn)

**题意：** 有 $n$ 个人去购物，每个人需要的时间为 $a_i$，任意时刻均要有至少 $k$ 人在超市外面看行李，求最短购物完成时间。

比较神奇的二分题。

考虑将问题转化，至少 $k$ 人看行李意味着最多同时 $n-k$ 人购物，也就是说将 $n$ 个人分为不超过 $n-k$ 组使得每组的和的最大值最小。

“最大值最小”，考虑二分答案，但这里将 $n$ 个人分组难以简单计算，考虑优化。注意到 $k\le 10$，我们尝试利用范围缩小问题。

设 $n>2k$。将用时从小到大排序，然后考虑先设每个人自己占一组，于是若两组合并，组数减去 $1$。最优情况就是合并时不重复，每次均两个人合并，此时组内人数最多，有 $2k$ 个人，而剩余 $n-2k$ 个人单独一组，显然这些人取最大的 $n-2k$ 个人肯定不会更劣。于是我们成功将问题转化为将用时较短的 $2k$ 个人分为 $k$ 组，使得每组的和不超过 $mid$。

考虑状压 dp，设当前已经选了 $s$ 中二进制位对应的人，当前状态下保存已经用的组数和最后一组的当前和。显然只需要保存最优的情况即可，然后根据当前和与 $mid$ 的大小关系进行转移即可。

注意此题卡常，需要稍微优化实现，使用循环而非递归实现状压 dp，每个位置更新源于比自己 $1$ 数量多的位置，于是可以倒序枚举 $s$ 就能实现。

```cpp
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
using ui = unsigned int;

const int N = 2e5 + 5;
const pair<int, ll> I = { 1e9, 1e18 };
ll n, k, a[N], mx;

bool check(ll mid) {
    if (mx > mid) return false;
    vector<pair<int, ll>> f(1 << n, I);
    const ui F = (1 << n) - 1;
    f[F] = { 1, 0 };
    for (int s = F - 1; s >= 0; --s) {
        for (ui t = s ^ F; t; t &= t - 1) {
            auto i = countr_zero(t);
            auto [c, w] = f[s | (1 << i)];
            if (w + a[i] <= mid) f[s] = min(f[s], { c, w + a[i] });
            else f[s] = min(f[s], { c + 1, a[i] });
        }
    }
    return f[0].first <= k;
}

int main() {
    cin.tie(0)->sync_with_stdio(0);
    cin >> n >> k;
    for (int i = 0; i < n; ++i) cin >> a[i];
    mx = a[n - 1], n = min(n, k << 1), k = n - k;
    ll l = 1, r = 2e10 + 5;
    while (l < r) {
        ll mid = (l + r) >> 1;
        if (check(mid)) r = mid;
        else l = mid + 1;
    }
    cout << l << '\n';
    return 0;
}
```

## [J. 微宝的新手试炼](https://qoj.ac/contest/4928/problem/25324/statement/zh_cn)

**题意：** 维护一个进程池，你可以创建或删除线程，并给特定线程增加或减少一个任务，可以查询任务最少的任意一个线程，可以对所有任务最少的线程都指派一个任务。

平衡树？略显麻烦。考虑按照任务数从小到大将线程用双向链表串起来。每个任务数就对应链表上的一段区间。

创建或删除线程是容易的，查询任务最少的线程就是整个链表的头。给特定线程增加或减少任务时就将其移动到当前区间的端点外侧即可。

考虑给所有任务最少的线程指派任务。如果不存在该任务数的区间，就直接修改当前任务数即可。否则需要将两段区间合并，考虑启发式合并，选取元素较小的合并到较大的即可。

实现细节略多。

```cpp
#include <bits/stdc++.h>

using namespace std;
unsigned seed;
unsigned rnd() {
    seed ^= seed << 13;
    seed ^= seed >> 17;
    return seed ^= seed << 5;
}
struct Op {
    int type, i, d;
};
Op next_op(int n, const std::string& s) {
    int type = s[rnd() % s.size()] - '0';
    int i = 1 + int(rnd() % n);
    int d = (rnd() & 1) ? 1 : -1;
    return { type, i, d };
}

const int N = 5e6 + 5;
int n, bb, bt, fr, rt[N << 1];

struct Thr {
    int p, n, b;
} t[N];
struct Buc {
    int l, r, v, s;
} b[N];

inline int insb(int v, int i) {
    int x;
    if (fr) x = fr, fr = b[fr].r;
    else x = ++bt;
    return b[x] = { i, i, v, 1 }, rt[v] = x;
}
inline void popb(int x) { rt[b[x].v] = 0, b[x].r = fr, fr = x; }
inline void inst(int i, int p, int q) {
    t[i].p = p, t[i].n = q, t[p].n = t[q].p = i;
}
inline void popt(int i) { t[t[i].p].n = t[i].n, t[t[i].n].p = t[i].p; }
inline void trem(int x, int i) {
    if (!(--b[x].s)) return popb(x);
    if (i == b[x].r) b[x].r = t[i].p;
    if (i == b[x].l) b[x].l = t[i].n;
}
inline void addt(int i) {
    if (t[i].b) return;
    int x = rt[0];
    if (!x) x = insb(0, i);
    else b[x].l = i, ++b[x].s;
    inst(i, 0, t[0].n), t[i].b = x;
}
inline void remt(int i) {
    if (t[i].b) trem(t[i].b, i), popt(i), t[i].b = 0;
}
inline void modt(int i, int d) {
    if (!t[i].b || (b[t[i].b].v + d) < 0) return;
    int x = t[i].b, v = b[x].v, y = rt[v + d];
    if (!y && b[x].s == 1) return b[x].v += d, swap(rt[v + d], rt[v]);
    int z = d > 0 ? b[x].r : b[x].l;
    trem(x, i);
    if (i != z) popt(i), d > 0 ? inst(i, z, t[z].n) : inst(i, t[z].p, z);
    if (!y) y = insb(v + d, i);
    else ++b[y].s, d > 0 ? b[y].l = i : b[y].r = i;
    t[i].b = y;
}
inline void upd() {
    int l = t[0].n, x = t[l].b, v = b[x].v, y = rt[v + 1], r = b[y].r;
    if (!l) return;
    if (!y) return ++b[x].v, swap(rt[v], rt[v + 1]);
    if (b[x].s > b[y].s) swap(x, y);
    for (int u = b[x].l; u != b[x].r; u = t[u].n) t[u].b = y;
    t[b[x].r].b = y, b[y].s += b[x].s, rt[v] = 0, b[x].r = fr, fr = x;
    b[y].l = l, b[y].r = r, b[y].v = v + 1, rt[v + 1] = y;
}
inline int fd() { return t[0].n; }

int main() {
    cin.tie(0)->sync_with_stdio(0);
    cin >> n >> bb >> seed;
    for (int q; bb--;) {
        string s;
        cin >> q >> s;
        while (q--) {
            auto [op, i, d] = next_op(n, s);
            if (op == 1) addt(i);
            else if (op == 2) remt(i);
            else if (op == 3) modt(i, d);
            else if (op == 4) upd();
            else cout << fd() << '\n';
        }
    }
    return 0;
}
```