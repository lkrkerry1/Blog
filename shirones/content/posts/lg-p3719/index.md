---
title: "P3719 [AHOI2017初中组] rexp"
published: 2026-12-01
description: 模拟维护仅有括号和或的正则表达式
tags: [洛谷, 模拟, 递归]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P3719](https://www.luogu.com.cn/problem/P3719)

**题意：** 给一段仅有 `a|()` 的正则表达式，求其最长能匹配的 `a` 字符串长度。

## 思路

考虑从左到右扫过去，如果遇到左括号就递归进一层，右括号就递归返回，遇到 `|` 就递归计算同一括号层内右侧分支的最大长度，再与左侧已累计的长度取最大值，这样就行了。

这个想法在这种线性的字符串结构递归题较为常见。

## 代码

```cpp
void solve() {
    string s;
    fr(s);
    auto calc = [&](this auto&& self, int& p) -> int {
        int ans = 0;
        while (p < s.size()) {
            if (s[p] == '(') ans += self(++p);
            else if (s[p] == ')') return ++p, ans;
            else if (s[p] == '|') return max(self(++p), ans);
            else ++ans, ++p;
        }
        return ans;
    };
    int i = 0;
    fwn(calc(i));
}
```
