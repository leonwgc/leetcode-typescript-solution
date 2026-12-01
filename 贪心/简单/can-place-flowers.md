# 605. 种花问题

贪心 · 简单　|　[力扣原题](https://leetcode.cn/problems/can-place-flowers/)　|　[返回本类目录](../README.md)

## 题目

<p>假设有一个很长的花坛，一部分地块种植了花，另一部分却没有。可是，花不能种植在相邻的地块上，它们会争夺水源，两者都会死去。</p>

<p>给你一个整数数组&nbsp;<code>flowerbed</code> 表示花坛，由若干 <code>0</code> 和 <code>1</code> 组成，其中 <code>0</code> 表示没种植花，<code>1</code> 表示种植了花。另有一个数&nbsp;<code>n</code><strong> </strong>，能否在不打破种植规则的情况下种入&nbsp;<code>n</code><strong>&nbsp;</strong>朵花？能则返回 <code>true</code> ，不能则返回 <code>false</code>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>flowerbed = [1,0,0,0,1], n = 1
<strong>输出：</strong>true
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>flowerbed = [1,0,0,0,1], n = 2
<strong>输出：</strong>false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= flowerbed.length &lt;= 2 * 10<sup>4</sup></code></li>
    <li><code>flowerbed[i]</code> 为 <code>0</code> 或 <code>1</code></li>
    <li><code>flowerbed</code> 中不存在相邻的两朵花</li>
    <li><code>0 &lt;= n &lt;= flowerbed.length</code></li>
</ul>

## 解题思路

**贪心**

花不能与已有花相邻，且需判断能否放下 $n$ 朵。枚举所有放置子集时，花坛长度可达 $2\times 10^4$，不可行。

能放则尽早放不会妨碍后面更多位置。两端补 $0$ 后，连续三位和为 $0$ 即可种下；种完看剩余 $n$ 是否非正。

## 解题过程

我们直接遍历数组 $\textit{flowerbed}$，对于每个位置 $i$，如果 $\textit{flowerbed}[i]=0$，并且其左右相邻位置都为 $0$，则我们可以在该位置种花，否则不能。最后我们统计可以种下的花的数量，如果其不小于 $n$，则返回 $\textit{true}$，否则返回 $\textit{false}$。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 是数组 $\textit{flowerbed}$ 的长度。我们只需要遍历数组一次。

## TypeScript 答案

```ts
function canPlaceFlowers(flowerbed: number[], n: number): boolean {
    const m = flowerbed.length;
    for (let i = 0; i < m; ++i) {
        const l = i === 0 ? 0 : flowerbed[i - 1];
        const r = i === m - 1 ? 0 : flowerbed[i + 1];
        if (l + flowerbed[i] + r === 0) {
            flowerbed[i] = 1;
            --n;
        }
    }
    return n <= 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0605.Can%20Place%20Flowers/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
