---
title: "P1124 [ZJOI2001] 文件压缩"
published: 2026-12-15
description: 利用稳定排序的对应关系，从循环移位后的末列还原字符串
tags: [洛谷, 模拟, 构造]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P1124](https://www.luogu.com.cn/problem/P1124)

**题意：** 给加密后的字符串和原有首位元素位置还原原串。加密过程为依次将第一个元素移到最后，随后按照第一个元素字典序和原本顺序进行排序，最终按顺序所有串的最后一个字符构成加密串。

## 思路

你说这是模拟题？有一定思维难度。

按照题意过程逐步反向模拟，首先将加密串按顺序写好，随后将其排序后按顺序放到第一位就得到了排序后串。由于每次都是将一个元素移到最后，于是末尾元素原来在首位元素前面。

再考虑如何处理排序问题，由于排序在首位元素相同时不改变相对顺序，可以考虑倒序枚举，从原有首位元素对应位置（也就是末位元素）开始，每次找到上一个位置，如果是相同元素必然是该字符最后一次出现的位置。于是可以依次确定每个数。

考虑用栈存每个字符出现的位置，然后按照上述过程枚举即可。

## 代码

```cpp
void solve() {
    int n, p;
    fr(n);
    vector<char> s(n + 1), ans, t;
    frn(s, n), fr(p), t = s, sort(t.begin() + 1, t.end());
    unordered_map<char, stack<int>> sc;
    for (int i = 1; i <= n; ++i) sc[t[i]].emplace(i);
    for (int i = 1; i <= n; ++i)
        if (t[i] == s[p]) {
            p = i;
            break;
        }
    while (ans.size() < n) {
        ans.emplace_back(s[p]);
        if (sc[s[p]].empty()) break;
        p = sc[s[p]].top(), sc[t[p]].pop();
    }
    for (auto c : ans | views::reverse) fw(c);
}
```
