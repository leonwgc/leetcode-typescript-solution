# 887. 鸡蛋掉落

二分查找 · 困难　|　[力扣原题](https://leetcode.cn/problems/super-egg-drop/)　|　[返回本类目录](../README.md)

## 题目

<p>给你 <code>k</code> 枚相同的鸡蛋，并可以使用一栋从第 <code>1</code> 层到第 <code>n</code> 层共有 <code>n</code> 层楼的建筑。</p>

<p>已知存在楼层 <code>f</code> ，满足&nbsp;<code>0 &lt;= f &lt;= n</code> ，任何从<strong> 高于</strong> <code>f</code> 的楼层落下的鸡蛋都会碎，从 <code>f</code> 楼层或比它低的楼层落下的鸡蛋都不会破。</p>

<p>每次操作，你可以取一枚没有碎的鸡蛋并把它从任一楼层 <code>x</code> 扔下（满足&nbsp;<code>1 &lt;= x &lt;= n</code>）。如果鸡蛋碎了，你就不能再次使用它。如果某枚鸡蛋扔下后没有摔碎，则可以在之后的操作中 <strong>重复使用</strong> 这枚鸡蛋。</p>

<p>请你计算并返回要确定 <code>f</code> <strong>确切的值</strong> 的 <strong>最小操作次数</strong> 是多少？</p>
&nbsp;

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>k = 1, n = 2
<strong>输出：</strong>2
<strong>解释：</strong>
鸡蛋从 1 楼掉落。如果它碎了，肯定能得出 f = 0 。
否则，鸡蛋从 2 楼掉落。如果它碎了，肯定能得出 f = 1 。
如果它没碎，那么肯定能得出 f = 2 。
因此，在最坏的情况下我们需要操作 2 次以确定 f 是多少。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>k = 2, n = 6
<strong>输出：</strong>3
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>k = 3, n = 14
<strong>输出：</strong>4
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= 100</code></li>
    <li><code>1 &lt;= n &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**记忆化搜索 + 二分查找**

有 $k$ 个鸡蛋、 $n$ 层楼，求最坏情况下最少扔几次。朴素枚举扔的楼层是 $O(kn^2)$，在约束下偏慢。对固定鸡蛋数，最坏次数关于楼层单调，存在使「碎 / 不碎」两次子问题尽量均衡的楼层。

记忆化 $\textit{dfs}(i,j)$ 表示 $i$ 层 $j$ 个蛋。对扔的楼层二分，比较碎与不碎的代价，取平衡点后再加一次。一层或一蛋有闭式。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, j)$，表示有 $i$ 层楼以及 $j$ 个鸡蛋时，确定 $f$ 值的最小操作次数，那么答案就是 $\textit{dfs}(n, k)$。

函数 $\textit{dfs}(i, j)$ 的执行逻辑如下：

如果 $i \lt 1$，说明楼层已经小于等于 $0$，此时返回 $0$；

如果 $j = 1$，说明只有一个鸡蛋，那么只能从第一层开始一层一层试，最坏情况下需要试 $i$ 次，此时返回 $i$；

否则，我们考虑枚举第一个鸡蛋从第 $x$ 层扔下的情况，其中 $1 \le x \le i$。如果鸡蛋在第 $x$ 层扔下时碎了，说明 $f \lt x$，此时我们接下来需要在 $x - 1$ 层下方以及剩下的 $j - 1$ 个鸡蛋确定 $f$ 值，总共需要的最小操作次数为 $\textit{dfs}(x - 1, j - 1) + 1$ 次；如果鸡蛋在第 $x$ 层扔下时没碎，说明 $f \gt x$，此时我们需要在第 $x + 1$ 层及以上以及剩下的 $j$ 个鸡蛋确定 $f$ 值，总共需要的最小操作次数为 $\textit{dfs}(i - x, j) + 1$ 次。由于我们要保证最坏情况下操作次数最少，因此 $\textit{dfs}(i, j) = \min_{1 \le x \le i} \max(\textit{dfs}(x - 1, j - 1), \textit{dfs}(i - x, j)) + 1$。

如果按照这样的方式枚举，由于状态数有 $n \times k$，每个状态需要枚举 $n$ 次，那么总时间复杂度达到 $O(n^2k)$，这会超出时间限制，我们考虑如何进行优化。

我们注意到函数 $\textit{dfs}(x - 1, j - 1)$ 随着 $x$ 的增大而单调递增，而函数 $\textit{dfs}(i - x, j)$ 随着 $x$ 的增大而单调递减，因此存在一个最优的 $x$ 值使得 $\max(\textit{dfs}(x - 1, j - 1), \textit{dfs}(i - x, j))$ 达到最小值。我们可以对 $x$ 进行二分查找，找出这个最优的 $x$ 值。其中 $x$ 是满足 $\textit{dfs}(x - 1, j - 1) \le \textit{dfs}(i - x, j)$ 的最大整数。这样我们可以将时间复杂度降低到 $O(nk \log n)$。

时间复杂度 $O(nk \log n)$，空间复杂度 $O(nk)$。其中 $n$ 和 $k$ 分别是楼层数和鸡蛋数。

## TypeScript 答案

```ts
function superEggDrop(k: number, n: number): number {
    const f: number[][] = new Array(n + 1).fill(0).map(() => new Array(k + 1).fill(0));
    const dfs = (i: number, j: number): number => {
        if (i < 1) {
            return 0;
        }
        if (j === 1) {
            return i;
        }
        if (f[i][j]) {
            return f[i][j];
        }
        let l = 1;
        let r = i;
        while (l < r) {
            const mid = (l + r + 1) >> 1;
            const a = dfs(mid - 1, j - 1);
            const b = dfs(i - mid, j);
            if (a <= b) {
                l = mid;
            } else {
                r = mid - 1;
            }
        }
        return (f[i][j] = Math.max(dfs(l - 1, j - 1), dfs(i - l, j)) + 1);
    };
    return dfs(n, k);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0887.Super%20Egg%20Drop/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
