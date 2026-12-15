---
title: "BCPC 2026 预赛"
published: 2026-12-15
description: 贪心选点、交互构造、树边定向 DP、期望排名
tags: [buaa, 模拟赛]
category: 题解
lang: zh_CN
draft: false
---
四天的超长模拟赛，打得很爽，题目质量也很高。除了 I 的确应该能写出来以外没有挂分。

AB 是签到，跳过。[整赛链接](https://bcpc.net.cn/team/problems/4/statement)。

## C 心动奶龙

**题意：** 有 $n$ 个点每个点有 $a_i$ 的权值，最多被取 $b_i$ 次。你可以总共取 $x$ 次，每次最多取 $y$ 个点，求最大权值和模 $10^9+7$ 的余数。

经典贪心思路。

先按照 $a_i$ 递减排序，考虑将选择类似转置的想法，不一次一次取，而是对所有点考虑分别取几次。于是问题转换为对一个 $x\times y$ 的网格填数，$i$ 填的次数不超过 $b_i$ 次。

动态维护新的一列剩余的格数，每次填的个数为 $\min(b_i,x)$，然后如果不超过当前列就从当前列里取即可。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;
const int mod = 1e9 + 7;

int main() {
    cin.tie(0)->sync_with_stdio(0);
    ll n, x, y, ans = 0;
    cin >> n >> x >> y, --y;
    vector<pair<ll, ll>> nl(n + 1);
    for (int i = 1; i <= n; ++i) cin >> nl[i].first >> nl[i].second;
    sort(nl.begin() + 1, nl.end(), greater { });
    for (ll i = 1, c = x, p = 0; i <= n && (y || c); ++i) {
        if (y && nl[i].second >= x) --y, p = x;
        else if (nl[i].second >= c) {
            if (y) --y, c += x - nl[i].second, p = nl[i].second;
            else p = c, c = 0;
        } else if (c >= nl[i].second) c -= nl[i].second, p = nl[i].second;
        ans = (ans + nl[i].first * p % mod) % mod, p = 0;
    }
    cout << ans << '\n';
    return 0;
}
```

## D Liminal Landscapes

**题意：** 给一个无向图，每个点有一个颜色 $c_i$，求添加边数量的最小值使得相同的颜色的点位于同一个连通块。

并查集简单题。直接用并查集维护连通性，然后开桶维护每个颜色的点并依次判断是否属于同一个连通块。然后如果不在就加边即可。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;
const int N = 2e5 + 5;

int c[N], fa[N];
inline int getf(int x) { return x == fa[x] ? x : fa[x] = getf(fa[x]); }
inline void solve() {
    int n, m, ans = 0;
    cin >> n >> m;
    vector<vector<int>> col(n + 1);
    for (int i = 1; i <= n; ++i)
        fa[i] = i, cin >> c[i], col[c[i]].emplace_back(i);
    for (int u, v; m--;) cin >> u >> v, fa[getf(u)] = getf(v);
    for (int i = 1; i <= n; ++i) {
        if (col[i].size() < 2) continue;
        for (int j = 1; j < col[i].size(); ++j)
            if (getf(col[i][j]) != getf(col[i][j - 1]))
                fa[getf(col[i][j])] = getf(col[i][j - 1]), ++ans;
    }
    cout << ans << '\n';
}

int main() {
    cin.tie(0)->sync_with_stdio(0);
    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

## E Problem 1

**题意：** 交互题。给定隐藏 01 序列长度 $n$，以及连续 $1$ 的段数 $c$。已知首尾元素均为 $1$。可以进行不超过 $n-2$ 次询问，每次询问输出 `L x` 将 $[1,x]$ 倒置后的连续 $1$ 段数或者输出 `R x` 得到将 $[x,n]$ 倒置后连续 $1$ 的段数。每次询问只是暂时倒置，猜出隐藏的序列。

初见端倪。优秀的构造思想。注意倒置仅会产生不超过 1 的变化量，于是可以顺序构造。

假设你已经确定了前 $i$ 个位置，如果 $a_i=0$，考虑将 $[1,i]$ 倒置即可得到 $a_{i+1}$。如果反之，就将 $[i+1,n]$ 倒置就能得到下一个位置。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;

const int N = 2e5 + 5;
int n, c, val[N];

int main() {
    cin >> n >> c;
    val[1] = val[n] = 1;
    for (int i = 2, x; i < n; ++i) {
        if (val[i - 1]) cout << "R " << i << endl, cin >> x, val[i] = (x == c);
        else cout << "L " << i - 1 << endl, cin >> x, val[i] = (x != c);
    }
    cout << "! ";
    for (int i = 1; i <= n; ++i) cout << val[i];
    cout << endl;
    return 0;
}
```

## F Counterflow

**题意：** 给一棵树，对其的边钦定方向，若某个点的入度等于给定值 $a_i$ 就能获得权值 $w_i$。求最大权值。

一眼树形 dp。不过这个状态挺有意思。

设 $f(u,j)$ 为 $u$ 子树内能获得的最大权值，其中 $j$ 表示父边对 $u$ 入度的贡献，取值为 $0$ 或 $1$。先令每条子边都从 $u$ 指向子节点 $v$，此时各子树贡献 $f(v,1)$。若将其中 $i$ 条子边反向，$u$ 的入度就变为 $i+j$，每条反向边带来的收益是 $f(v,0)-f(v,1)$。将这些收益从大到小排序，记前 $i$ 项的和为 $p_i$，即可递推：
$$
f(u,j)=\max_i(\sum_vf(v,1)+p_i+w_u[i+j=a_u])
$$
```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;

const int N = 2e5 + 5;
const ll I = -1e18;

int n;
vector<int> gr[N];
ll a[N], w[N], f[N][2];

inline void dfs(int u, int fa) {
    vector<ll> p(1);
    ll g = 0;
    for (int v : gr[u]) {
        if (v == fa) continue;
        dfs(v, u), g += f[v][1], p.emplace_back(f[v][0] - f[v][1]);
    }
    sort(p.begin() + 1, p.end(), greater { });
    for (int i = 2; i < p.size(); ++i) p[i] += p[i - 1];
    for (int i = 0; i < p.size(); ++i)
        for (int j = 0; j <= 1; ++j)
            f[u][j] = max(f[u][j], g + p[i] + w[u] * (i + j == a[u]));
}
inline void solve() {
    cin >> n;
    for (int i = 1; i <= n; ++i) cin >> a[i];
    for (int i = 1; i <= n; ++i) cin >> w[i];
    for (int i = 1, u, v; i < n; ++i)
        cin >> u >> v, gr[u].emplace_back(v), gr[v].emplace_back(u);
    for (int i = 1; i <= n; ++i) f[i][0] = f[i][1] = I;
    dfs(1, 0), cout << f[1][0] << '\n';
}
inline void clear() {
    for (int i = 1; i <= n; ++i) gr[i].clear();
}

int main() {
    cin.tie(0)->sync_with_stdio(0);
    int t;
    cin >> t;
    while (t--) solve(), clear();
    return 0;
}
```

## G 无用之用

**题意：** 交互题。给定隐藏正整数 $n$ 十进制位数 $c\le 9$，进行不超过 $32$ 次询问猜出该数，每次询问给出不超过 $2^{32}-1$ 的正整数 $x$，返回 $xn$ 的十进制位数。

神秘构造题。

考虑二分答案，于是需要构造出一个 $x$ 使得对于任意 $n\ge mid$ 时有 $nx$ 位数与较小时不同，而且要能够判断。也就是 $(mid-1)x<10^k\le xmid$。

先考虑右边，有 $x\ge\frac{10^k}{mid}$，取尽量小的 $x=\lceil\frac{10^k}{mid}\rceil$。再考虑左边，由前面的取值就有 $x<\frac{10^k}{mid}+1$，左边成立就需要 $10^k>mid(mid-1)$。

再设 $X=2^{32}-1$，$x\le X$，也就有 $mid(mid-1)<10^k\le Xmid$，然后可以自然的取 $k=\lfloor\log_{10}(Xmid)\rfloor$，再证明符合左边。按照 $k=18$ 和 $k<18$ 分类讨论即可。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;

const ll M = (1ll << 32) - 1;

inline bool check(int mid) {
    ll k = log10(M * mid), x = (pow(10, k) - 1) / mid + 1, y;
    cout << "? " << x << endl, cin >> y;
    return y > k;
}

inline void solve() {
    int d, l = 1, r = 1e9;
    cin >> d, l = pow(10, d - 1), r = pow(10, d) - 1;
    while (l < r) {
        int mid = (l + r + 1) >> 1;
        if (check(mid)) l = mid;
        else r = mid - 1;
    }
    cout << "! " << l << endl;
}

int main() {
    int t;
    cin >> t;
    while (t--) solve();
    return 0;
}
```

## H 猎人杀

**题意：** 给定 $n$ 个人的权重 $w_i$，每个人被选中的概率为 $\frac{w_i}{\Sigma}$，然后选中之后就从集合中移除。求第一个人被选中的次序的期望。

考场做法是用指数分布计算的，但其实没必要。

注意到第一个人选中的次序等于每个人在他之前被选中的指示函数之和加一，于是只需要考虑每个人在第一个人之前被选中的概率。

设当前剩余集合为 $S=\{1,i,\dots\}$，其权重和为 $\Sigma$，下一次取到的人记作 $X$。在下一次取到的是 $1$ 或 $i$ 的条件下，取到 $i$ 的概率为
$$
\Pr(X=i\mid X\in\{1,i\})
=\frac{w_i/\Sigma}{w_1/\Sigma+w_i/\Sigma}
=\frac{w_i}{w_1+w_i}.
$$
这个比例与其他剩余人员无关，因此也是 $i$ 先于 $1$ 被取走的概率。

```cpp
#include <bits/stdc++.h>

using namespace std;
typedef long long ll;

const int N = 1e6 + 5, mod = 998244353;

ll bfp(ll a, ll b = mod - 2) {
    ll ans = 1;
    for (a %= mod; b; b >>= 1, a = a * a % mod)
        if (b & 1) ans = ans * a % mod;
    return ans;
}

ll n, w[N], ans = 1;

int main() {
    cin.tie(0)->sync_with_stdio(0);
    cin >> n;
    for (int i = 1; i <= n; ++i) cin >> w[i];
    for (int i = 2; i <= n; ++i)
        ans = (ans + w[i] * bfp(w[i] + w[1]) % mod) % mod;
    cout << ans << '\n';
    return 0;
}
```

## L memex

**题意：** 给定长度为 $n$ 的正整数组，将其分为若干段使每段的 $MEX$ 和最小。

经典 dp 思路，设 $f(i)$ 为处理完前缀时的最小 $MEX$ 和，就有 $f(i)=\min_j(f(j-1)+MEX([j,i])$。首先注意到 $f(i)$ 单调不降（因为 $MEX$ 单调不降），