# 2929. 给小朋友们分糖果 II

组合数学 · 中等　|　[力扣原题](https://leetcode.cn/problems/distribute-candies-among-children-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个正整数&nbsp;<code>n</code> 和&nbsp;<code>limit</code>&nbsp;。</p>

<p>请你将 <code>n</code>&nbsp;颗糖果分给 <code>3</code>&nbsp;位小朋友，确保没有任何小朋友得到超过 <code>limit</code>&nbsp;颗糖果，请你返回满足此条件下的&nbsp;<strong>总方案数</strong>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<b>输入：</b>n = 5, limit = 2
<b>输出：</b>3
<b>解释：</b>总共有 3 种方法分配 5 颗糖果，且每位小朋友的糖果数不超过 2 ：(1, 2, 2) ，(2, 1, 2) 和 (2, 2, 1) 。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<b>输入：</b>n = 3, limit = 3
<b>输出：</b>10
<b>解释：</b>总共有 10 种方法分配 3 颗糖果，且每位小朋友的糖果数不超过 3 ：(0, 0, 3) ，(0, 1, 2) ，(0, 2, 1) ，(0, 3, 0) ，(1, 0, 2) ，(1, 1, 1) ，(1, 2, 0) ，(2, 0, 1) ，(2, 1, 0) 和 (3, 0, 0) 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 10<sup>6</sup></code></li>
    <li><code>1 &lt;= limit &lt;= 10<sup>6</sup></code></li>
</ul>

## 解题思路

**组合数学 + 容斥原理**

约束升至 $n,\textit{limit} \le 10^6$，枚举两个变量已达 $O(n)$，在部分语言中偏紧。容斥公式与 I、III 相同，组合数 $C_{m}^{2}=m(m-1)/2$ 可 $O(1)$ 计算。

因此仍先判 $n>3\cdot \textit{limit}$，再对无约束、单人越界、双人越界三项做加减。无需循环。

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

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2900-2999/2929.Distribute%20Candies%20Among%20Children%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
