# 2927. 给小朋友们分糖果 III

组合数学 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/distribute-candies-among-children-iii/)　|　[返回本类目录](../README.md)

## 题目

<p>你被给定两个正整数 <code>n</code> 和 <code>limit</code>。</p>

<p>返回 <em>在每个孩子得到不超过&nbsp;</em><code>limit</code><em> 个糖果的情况下，将</em> <code>n</code> <em>个糖果分发给</em>&nbsp;<code>3</code> <em>个孩子的&nbsp;<strong>总方法数</strong>。</em></p>

<p>&nbsp;</p>

<p><b>示例 1:</b></p>

<pre>
<b>输入：</b>n = 5, limit = 2
<b>输出：</b>3
<b>解释：</b>有 3 种方式将 5 个糖果分发给 3 个孩子，使得每个孩子得到不超过 2 个糖果：(1, 2, 2), (2, 1, 2) 和 (2, 2, 1)。
</pre>

<p><b>示例 2:</b></p>

<pre>
<b>输入：</b>n = 3, limit = 3
<b>输出：</b>10
<b>解释：</b>有 10 种方式将 3 个糖果分发给 3 个孩子，使得每个孩子得到不超过 3 个糖果：(0, 0, 3), (0, 1, 2), (0, 2, 1), (0, 3, 0), (1, 0, 2), (1, 1, 1), (1, 2, 0), (2, 0, 1), (2, 1, 0) 和 (3, 0, 0)。
</pre>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>1 &lt;= n &lt;= 10<sup>8</sup></code></li>
    <li><code>1 &lt;= limit &lt;= 10<sup>8</sup></code></li>
</ul>

## 解题思路

**组合数学 + 容斥原理**

非负整数解 $x+y+z=n$ 且 $0 \le x,y,z \le \textit{limit}$。 $n$ 可达 $10^{18}$ 量级，三重循环不可用。无上界时隔板法给出 $C_{n+2}^{2}$；再容斥减去某变量至少 $\textit{limit}+1$ 的方案，并加回两个变量同时越界的方案。

若 $n>3\cdot \textit{limit}$ 则直接为 $0$。实现时对组合数自变量加判断，以免负数阶乘。公式为常数时间。

## 解题过程

根据题目描述，我们需要将 $n$ 个糖果分给 $3$ 个小孩，每个小孩分到的糖果数在 $[0, \textit{limit}]$ 之间。

这实际上等价于把 $n$ 个球放入 $3$ 个盒子中。由于盒子可以为空，我们可以再增加 $3$ 个虚拟球，然后再利用隔板法，即一共有 $n + 3$ 个球，我们在其中 $n + 3 - 1$ 个位置插入 $2$ 个隔板，从而将实际的 $n$ 个球分成 $3$ 组，并且允许盒子为空，因此初始方案数为 $C_{n + 2}^2$。

我们需要在这些方案中，排除掉存在盒子分到的小球数超过 $\textit{limit}$ 的方案。考虑其中有一个盒子分到的小球数超过 $\textit{limit}$，那么剩下的球（包括虚拟球）最多有 $n + 3 - (\textit{limit} + 1) = n - \textit{limit} + 2$ 个，位置数为 $n - \textit{limit} + 1$，因此方案数为 $C_{n - \textit{limit} + 1}^2$。由于存在 $3$ 个盒子，因此这样的方案数为 $3 \times C_{n - \textit{limit} + 1}^2$。这样子算，我们会多排除掉同时存在两个盒子分到的小球数超过 $\textit{limit}$ 的方案，因此我们需要再加上这样的方案数，即 $3 \times C_{n - 2 \times \textit{limit}}^2$。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function distributeCandies(n: number, limit: number): number {
    const comb2 = (n: number) => (n * (n - 1)) / 2;
    if (n > 3 * limit) {
        return 0;
    }
    let ans = comb2(n + 2);
    if (n > limit) {
        ans -= 3 * comb2(n - limit + 1);
    }
    if (n - 2 >= 2 * limit) {
        ans += 3 * comb2(n - 2 * limit);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2900-2999/2927.Distribute%20Candies%20Among%20Children%20III/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
