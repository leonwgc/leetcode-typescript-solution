# 3154. 到达第 K 级台阶的方案数

记忆化 · 困难　|　[力扣原题](https://leetcode.cn/problems/find-number-of-ways-to-reach-the-k-th-stair/)　|　[返回本类目录](../README.md)

## 题目

<p>给你有一个 <strong>非负</strong>&nbsp;整数&nbsp;<code>k</code>&nbsp;。有一个无限长度的台阶，<strong>最低</strong>&nbsp;一层编号为 0 。</p>

<p>Alice&nbsp;有一个整数&nbsp;<code>jump</code>&nbsp;，一开始值为 0 。Alice 从台阶 1 开始，可以使用 <strong>任意</strong>&nbsp;次操作，目标是到达第&nbsp;<code>k</code> 级台阶。假设 Alice 位于台阶 <code>i</code> ，一次 <strong>操作</strong> 中，Alice 可以：</p>

<ul>
    <li>向下走一级到&nbsp;<code>i - 1</code>&nbsp;，但该操作&nbsp;<strong>不能</strong>&nbsp;连续使用，如果在台阶第 0 级也不能使用。</li>
    <li>向上走到台阶&nbsp;<code>i + 2<sup>jump</sup></code>&nbsp;处，然后&nbsp;<code>jump</code>&nbsp;变为&nbsp;<code>jump + 1</code>&nbsp;。</li>
</ul>

<p>请你返回 Alice 到达台阶 <code>k</code>&nbsp;处的总方案数。</p>

<p><b>注意</b>，Alice 可能到达台阶 <code>k</code>&nbsp;处后，通过一些操作重新回到台阶 <code>k</code>&nbsp;处，这视为不同的方案。</p>

<p>&nbsp;</p>

<p><b>示例 1：</b></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>k = 0</span></p>

<p><span class="example-io"><b>输出：</b>2</span></p>

<p><strong>解释：</strong></p>

<p>2 种到达台阶 0 的方案为：</p>

<ul>
    <li>Alice&nbsp;从台阶&nbsp;1 开始。
    <ul>
        <li>执行第一种操作，从台阶 1 向下走到台阶 0 。</li>
    </ul>
    </li>
    <li>Alice&nbsp;从台阶 1 开始。
    <ul>
        <li>执行第一种操作，从台阶 1 向下走到台阶 0 。</li>
        <li>执行第二种操作，向上走 2<sup>0</sup>&nbsp;级台阶到台阶 1 。</li>
        <li>执行第一种操作，从台阶 1 向下走到台阶 0 。</li>
    </ul>
    </li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>k = 1</span></p>

<p><span class="example-io"><b>输出：</b>4</span></p>

<p><strong>解释：</strong></p>

<p>4 种到达台阶 1 的方案为：</p>

<ul>
    <li>Alice&nbsp;从台阶 1 开始，已经到达台阶 1 。</li>
    <li>Alice&nbsp;从台阶 1 开始。
    <ul>
        <li>执行第一种操作，从台阶 1 向下走到台阶 0 。</li>
        <li>执行第二种操作，向上走 2<sup>0</sup>&nbsp;级台阶到台阶 1 。</li>
    </ul>
    </li>
    <li>Alice&nbsp;从台阶 1 开始。
    <ul>
        <li>执行第二种操作，向上走 2<sup>0</sup>&nbsp;级台阶到台阶 2 。</li>
        <li>执行第一种操作，向下走 1 级台阶到台阶 1 。</li>
    </ul>
    </li>
    <li>Alice&nbsp;从台阶 1 开始。
    <ul>
        <li>执行第一种操作，从台阶 1 向下走到台阶 0 。</li>
        <li>执行第二种操作，向上走&nbsp;2<sup>0</sup>&nbsp;级台阶到台阶 1 。</li>
        <li>执行第一种操作，向下走 1 级台阶到台阶 0 。</li>
        <li>执行第二种操作，向上走 2<sup>1</sup>&nbsp;级台阶到台阶 2 。</li>
        <li>执行第一种操作，向下走&nbsp;1 级台阶到台阶 1 。</li>
    </ul>
    </li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= k &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**记忆化搜索**

两种操作：向下走一格（不能连续），或向上跳 $2^{\textit{jump}}$ 并令 $\textit{jump}$ 加一。从 $1$ 出发到达 $k$ 的方案数。盲目搜索分支随跳次指数增长。

位置一旦超过 $k+1$ 便无法再下来回到 $k$。跳的次数约为 $O(\log k)$，状态 $(i,j,\textit{jump})$ 很少，其中 $j$ 标记上次是否刚向下。

记忆化 $\textit{dfs}(i,j,\textit{jump})$：到达 $k$ 先计 $1$，允许时向下，并始终尝试上跳。越界返回 $0$。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, j, \textit{jump})$，表示当前位于第 $i$ 级台阶，且进行了 $j$ 次操作 $1$ 和 $\textit{jump}$ 次操作 $2$，到达第 $k$ 级台阶的方案数。那么答案就是 $\textit{dfs}(1, 0, 0)$。

函数 $\textit{dfs}(i, j, \textit{jump})$ 的计算过程如下：

- 如果 $i > k + 1$，由于无法连续两次向下走，所以无法再到达第 $k$ 级台阶，返回 $0$；
- 如果 $i = k$，表示已经到达第 $k$ 级台阶，答案初始化为 $1$，然后继续计算；
- 如果 $i > 0$ 且 $j = 0$，表示可以向下走，递归计算 $\textit{dfs}(i - 1, 1, \textit{jump})$；
- 递归计算 $\textit{dfs}(i + 2^{\textit{jump}}, 0, \textit{jump} + 1)$，累加到答案中。

为了避免重复计算，我们使用记忆化搜索，将已经计算过的状态保存起来。

时间复杂度 $O(\log ^2 k)$，空间复杂度 $O(\log ^2 k)$。

## TypeScript 答案

```ts
function waysToReachStair(k: number): number {
    const f: Map<bigint, number> = new Map();

    const dfs = (i: number, j: number, jump: number): number => {
        if (i > k + 1) {
            return 0;
        }

        const key: bigint = (BigInt(i) << BigInt(32)) | BigInt(jump << 1) | BigInt(j);
        if (f.has(key)) {
            return f.get(key)!;
        }

        let ans: number = 0;
        if (i === k) {
            ans++;
        }

        if (i > 0 && j === 0) {
            ans += dfs(i - 1, 1, jump);
        }

        ans += dfs(i + (1 << jump), 0, jump + 1);
        f.set(key, ans);
        return ans;
    };

    return dfs(1, 0, 0);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3100-3199/3154.Find%20Number%20of%20Ways%20to%20Reach%20the%20K-th%20Stair/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
