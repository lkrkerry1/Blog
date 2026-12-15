---
title: "P1942 词编码"
published: 2026-12-15
description: 模拟还原字符串
tags: [洛谷, 模拟]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P1942](https://www.luogu.com.cn/problem/P1942)

**题意：** 给一个原始字符串长度 $n$，以及给一个修改后的字符串，依次考虑这几个修改操作：不修改、$0$ 被 $1$ 取代、删除一个位置、增加一个位置（位置左优先、插入 $0$ 优先），尝试还原原来的字符串并使 $1$ 的位置和为 $n+1$ 的倍数。

## 思路

依题意反向模拟即可，注意表述是 $0$ 变成 $1$ 而不是互换！

## 代码

```cpp
void solve() {
    cin.tie(0)->sync_with_stdio(0);
    int n;
    cin >> n;
    for (string s; cin >> s;) {
        [&]() {
            if (s.size() == n) {
                int sum = 0;
                for (auto [i, c] : s | views::enumerate)
                    sum += (i + 1) * (c == '1');
                if (sum % (n + 1) == 0) return cout << s << '\n', void();
                for (auto [i, c] : s | views::enumerate) {
                    if (c == '1' && (sum - i - 1) % (n + 1) == 0)
                        return s[i] = '0', cout << s << '\n', void();
                }
                cout << "-1\n";
            } else if (s.size() == n - 1) {
                vector<int> a(n);
                int sum = 0;
                for (auto [i, c] : s | views::enumerate)
                    a[i] += (c == '1'), sum += (i + 1) * (c == '1');
                for (int i = n - 2; i >= 0; --i) a[i] += a[i + 1];
                for (int i = 0; i < n; ++i) {
                    if ((sum + a[i]) % (n + 1) == 0) {
                        for (int j = 0; j < i; ++j) cout << s[j];
                        cout << '0';
                        for (int j = i; j < n - 1; ++j) cout << s[j];
                        return cout << '\n', void();
                    }
                    if ((sum + a[i] + i + 1) % (n + 1) == 0) {
                        for (int j = 0; j < i; ++j) cout << s[j];
                        cout << '1';
                        for (int j = i; j < n - 1; ++j) cout << s[j];
                        return cout << '\n', void();
                    }
                }
                cout << "-1\n";
            } else if (s.size() == n + 1) {
                vector<int> a(n + 1);
                int sum = 0;
                for (auto [i, c] : s | views::enumerate)
                    a[i] += (c == '1'), sum += (i + 1) * (c == '1');
                for (int i = n - 1; i >= 0; --i) a[i] += a[i + 1];
                for (int i = 0; i <= n; ++i) {
                    if ((sum - a[i] - i * (s[i] - '0')) % (n + 1) == 0) {
                        for (int j = 0; j < i; ++j) cout << s[j];
                        for (int j = i + 1; j <= n; ++j) cout << s[j];
                        return cout << '\n', void();
                    }
                }
                cout << "-1\n";
            } else cout << "-1\n";
        }();
    }
}
```
