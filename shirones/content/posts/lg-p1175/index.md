---
title: "P1175 表达式的转换"
published: 2026-12-01
description: 中序转后序表达式，随后分步计算
tags: [洛谷, 模拟]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P1175](https://www.luogu.com.cn/problem/P1175)

**题意：** 给一个中序表达式，将其转换为后序表达式，随后分步进行计算并每次输出当前后序表达式。

## 思路

首先乘方优先级大于乘除。

先考虑中序转后序，用一个栈存运算符，用一个序列存后序表达式。如果是数字就直接放入表达式，如果是符号，就弹出符号栈直到栈顶运算优先级小于自己。

这里需要考虑两个特例，左括号无论何时都直接入栈，然后右括号一直出栈直到把左括号出栈了。乘方优先级最高且右结合，读到 `^` 时直接入栈，栈顶同优先级的 `^` 留在栈里。

随后考虑计算部分，每轮从左到右扫描后序表达式，遇到第一个运算符时，用运算结果替换它和前面的两个操作数。其余元素原样保留，然后输出这一轮得到的表达式。

注意判断数值时不能只判断第一位，可能有负数！

## 代码

```cpp
void solve() {
    string s;
    fr(s);
    stack<char> op;
    vector<string> t;
    auto lv = [](char c) {
        if (c == '(') return 0;
        if (c == '+' || c == '-') return 1;
        if (c == '*' || c == '/') return 2;
        return 3;
    };
    for (auto c : s) {
        if (isdigit(c)) t.emplace_back(1, c);
        else if (c == ')') {
            while (op.size() && op.top() != '(')
                t.emplace_back(1, op.top()), op.pop();
            if (op.size()) op.pop();
        } else if (c == '^' || c == '(') op.emplace(c);
        else {
            while (op.size() && lv(op.top()) >= lv(c))
                t.emplace_back(1, op.top()), op.pop();
            op.emplace(c);
        }
    }
    while (op.size()) t.emplace_back(1, op.top()), op.pop();
    fwn(t);
    while (t.size() > 1) {
        vector<string> cur;
        bool f = 0;
        for (auto& x : t) {
            if (f || isdigit(x[0]) || (x.size() > 1 && isdigit(x[1])))
                cur.emplace_back(x);
            else {
                int b = stoi(cur.back()), a;
                f = 1, cur.pop_back(), a = stoi(cur.back()), cur.pop_back();
                if (x[0] == '+') cur.emplace_back(to_string(a + b));
                if (x[0] == '-') cur.emplace_back(to_string(a - b));
                if (x[0] == '*') cur.emplace_back(to_string(a * b));
                if (x[0] == '/') cur.emplace_back(to_string(a / b));
                if (x[0] == '^') cur.emplace_back(to_string((int)pow(a, b)));
            }
        }
        fwn(cur), swap(cur, t);
        if (!f) break;
    }
}
```
