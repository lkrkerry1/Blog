---
title: "P4555 [国家集训队] 最长双回文串"
published: 2026-12-01
description: 马拉车算法计算双回文
tags: [洛谷, Manacher]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P4555](https://www.luogu.com.cn/problem/P4555)

**题意：** 给一个字符串，求最长双回文子串的长度。双回文串由两个相邻的非空回文串拼接而成。

## 思路

插入分隔符 `#` 后跑 Manacher。最长回文的边界位于分隔符上，扩展串中的半径 $p_i$ 恰好等于这段回文在原串中的长度。用 $i-p_i+1$ 和 $i+p_i-1$ 找到首尾字符，更新以这两个位置为端点的最长回文长度。于是答案就是分割点两侧的答案（吗？）

不难发现这样还不对，因为上面求出的是当回文半径最长的情况，我们还需要考虑中间的情况。以作为左端点为例，那么每个位置作为左端点还可能由它左侧两格处开始的回文删去首尾各一个字符得到，长度减二，即 $l_i\leftarrow \max(l_{i-2}-2,l_i)$。最后再枚举分界点即可。

## 代码

```cpp
void solve() {
    string s, t = " #";
    fr(s);
    for (auto c : s) t += c, t += '#';
    int n = t.size() - 1;
    vector<int> p(n + 1), l(n + 1), r(n + 1);
    for (int i = 1, m = 0; i <= n; ++i) {
        if (i < m + p[m]) p[i] = min(p[(m << 1) - i], m + p[m] - i);
        while (i - p[i] - 1 && i + p[i] + 1 <= n
            && t[i - p[i] - 1] == t[i + p[i] + 1])
            ++p[i];
        if (i + p[i] > m + p[m]) m = i;
        l[i - p[i] + 1] = max(l[i - p[i] + 1], p[i]);
        r[i + p[i] - 1] = max(r[i + p[i] - 1], p[i]);
    }
    for (int i = 3; i <= n; ++i) l[i] = max(l[i], l[i - 2] - 2);
    for (int i = n - 2; i >= 1; --i) r[i] = max(r[i], r[i + 2] - 2);
    int ans = 0;
    for (int i = 2; i < n; ++i)
        if (t[i] == '#' && l[i + 1] && r[i - 1])
            ans = max(ans, l[i + 1] + r[i - 1]);
    fwn(ans);
}
```
