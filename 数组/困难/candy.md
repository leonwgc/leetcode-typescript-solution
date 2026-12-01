# 135. 分发糖果

数组 · 困难　|　[力扣原题](https://leetcode.cn/problems/candy/)　|　[返回本类目录](../README.md)

## 题目

<p><code>n</code> 个孩子站成一排。</p>

<p>给你一个整数数组 <code>ratings</code> 表示每个孩子的评分。</p>

<p>你需要按照以下要求，给这些孩子分发糖果：</p>

<ul>
    <li>每个孩子 <strong>至少</strong> 分配到 <code>1</code> 个糖果。</li>
    <li>相邻两个孩子中，评分 <strong>更高</strong> 的那个会获得更多的糖果。</li>
</ul>

<p>请你给每个孩子分发糖果，计算并返回需要准备的 <strong>最少&nbsp;</strong>糖果数目。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1：</strong></p>

<pre>
<strong>输入：</strong>ratings = [1,0,2]
<strong>输出：</strong>5
<strong>解释：</strong>你可以分别给第一个、第二个、第三个孩子分发 2、1、2 颗糖果。
</pre>

<p><strong>示例&nbsp;2：</strong></p>

<pre>
<strong>输入：</strong>ratings = [1,2,2]
<strong>输出：</strong>4
<strong>解释：</strong>你可以分别给第一个、第二个、第三个孩子分发 1、2、1 颗糖果。
     第三个孩子只得到 1 颗糖果，这满足题面中的两个条件。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n == ratings.length &lt;= 5 * 10<sup>4</sup></code></li>
    <li><code>0 &lt;= ratings[i] &lt;= 5 * 10<sup>4</sup></code></li>
</ul>

## 解题思路

**两次遍历**

相邻评分更高的人必须拿更多糖，求最少总数。 $n\le 5\times 10^4$，按评分排序再分配可以，但要小心相等评分。左右约束互相独立：从左扫一遍满足「比左边高则多一颗」，从右再扫一遍满足右边，每人取两侧要求的较大值，两边的递增链都不会被破坏。

## 解题过程

我们初始化两个数组 $\textit{left}$ 和 $\textit{right}$，其中 $\textit{left}[i]$ 表示当前孩子比左边孩子评分高时，当前孩子至少应该获得的糖果数，而 $\textit{right}[i]$ 表示当前孩子比右边孩子评分高时，当前孩子至少应该获得的糖果数。初始时 $\textit{left}[i]=1$, $\textit{right}[i]=1$。

我们从左到右遍历一遍，如果当前孩子比左边孩子评分高，则 $\textit{left}[i]=\textit{left}[i-1]+1$；同理，我们从右到左遍历一遍，如果当前孩子比右边孩子评分高，则 $\textit{right}[i]=\textit{right}[i+1]+1$。

最后，我们遍历一遍评分数组，每个孩子至少应该获得的糖果数为 $\textit{left}[i]$ 和 $\textit{right}[i]$ 中的最大值，将它们累加起来即为答案。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是评分数组的长度。

## TypeScript 答案

```ts
function candy(ratings: number[]): number {
    const n = ratings.length;
    const left = new Array(n).fill(1);
    const right = new Array(n).fill(1);
    for (let i = 1; i < n; ++i) {
        if (ratings[i] > ratings[i - 1]) {
            left[i] = left[i - 1] + 1;
        }
    }
    for (let i = n - 2; i >= 0; --i) {
        if (ratings[i] > ratings[i + 1]) {
            right[i] = right[i + 1] + 1;
        }
    }
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        ans += Math.max(left[i], right[i]);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0135.Candy/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
