---
title: "P1185 绘制二叉树"
published: 2026-12-01
description: 递归模拟绘制二叉树
tags: [洛谷, 递归, 模拟]
category: 题解
lang: zh_CN
draft: false
---
> 来源：[洛谷 P1185](https://www.luogu.com.cn/problem/P1185)

**题意：** 给定一棵 $n$ 层二叉树和 $m$ 个待删除的节点，在终端中画出删除后的树，其中用 `o` 表示节点，`/` 连接左子树，`\` 连接右子树，相邻节点至少隔一个空格。

## 思路

先按照二叉树编码给节点编号，然后标记已经被删掉的节点。然后进行递归绘制，递归时传入当前节点的编号和坐标，层数由节点编号得到。

为了方便书写，先预处理每一层的边长度，从底部往上预处理，底部两项分别为 $1$ 和 $2$，其余各项按 $d_i=2d_{i+1}+1$ 递推。

## 代码

```cpp
void solve() {
    int n, m;
    fr(n, m);
    vector<bool> vis(1 << n, 1);
    vector<int> a(n + 1);
    a[n - 1] = 1, a[n - 2] = 2;
    for (int i = n - 3; i >= 0; --i) a[i] = a[i + 1] << 1 | 1;
    for (int x, y; m--;) fr(x, y), vis[(1 << (x - 1)) + y - 1] = 0;
    vector<string> ans(3 * (1 << (n - 2)), string(1 + 3 * (1 << (n - 1)), ' '));
    auto dfs = [&](this auto&& self, int c, int x, int y) -> void {
        ans[x][y] = 'o';
        if (__lg(c) + 1 >= n) return;
        int d = a[__lg(c) + 1];
        if (vis[c << 1]) {
            for (int i = 1; i <= d; ++i) { ans[x + i][y - i] = '/'; }
            self(c << 1, x + d + 1, y - d - 1);
        }
        if (vis[c << 1 | 1]) {
            for (int i = 1; i <= d; ++i) ans[x + i][y + i] = '\\';
            self(c << 1 | 1, x + d + 1, y + d + 1);
        }
    };
    dfs(1, 0, a[0]);
    for (auto& x : ans) fwn(x);
}
```
