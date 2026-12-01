# LCR 006. 两数之和 II - 输入有序数组

二分查找 · 简单　|　[力扣原题](https://leetcode.cn/problems/kLl5u1/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个已按照<strong><em> </em>升序排列&nbsp; </strong>的整数数组&nbsp;<code>numbers</code> ，请你从数组中找出两个数满足相加之和等于目标数&nbsp;<code>target</code> 。</p>

<p>函数应该以长度为 <code>2</code> 的整数数组的形式返回这两个数的下标值<em>。</em><code>numbers</code> 的下标 <strong>从 0&nbsp;开始计数</strong> ，所以答案数组应当满足 <code>0&nbsp;&lt;= answer[0] &lt; answer[1] &lt;&nbsp;numbers.length</code>&nbsp;。</p>

<p>假设数组中存在且只存在一对符合条件的数字，同时一个数字不能使用两次。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>numbers = [1,2,4,6,10], target = 8
<strong>输出：</strong>[1,3]
<strong>解释：</strong>2 与 6 之和等于目标数 8 。因此 index1 = 1, index2 = 3 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>numbers = [2,3,4], target = 6
<strong>输出：</strong>[0,2]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>numbers = [-1,0], target = -1
<strong>输出：</strong>[0,1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= numbers.length &lt;= 3 * 10<sup>4</sup></code></li>
    <li><code>-1000 &lt;= numbers[i] &lt;= 1000</code></li>
    <li><code>numbers</code> 按 <strong>非递减顺序</strong> 排列</li>
    <li><code>-1000 &lt;= target &lt;= 1000</code></li>
    <li>仅存在一个有效答案</li>
</ul>

<p>&nbsp;</p>

<p>注意：本题与主站 167 题相似（下标起点不同）：<a href="https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/">https://leetcode.cn/problems/two-sum-ii-input-array-is-sorted/</a></p>

## 解题思路

**二分查找**

数组已按非递减排列，且恰好存在一对答案。对每个 $\textit{numbers}[i]$ 在其右侧二分查找 $\textit{target}-\textit{numbers}[i]$，复杂度 $O(n \log n)$，在 $n\le 3\times 10^4$ 时可以通过。

有序保证了查找区间可以收窄到 $[i+1,n)$，从而既避免使用自身，也保证返回的下标递增。

## 解题过程

我们注意到数组按照非递减顺序排列，因此对于每个 $\textit{numbers}[i]$，可以通过二分查找的方式找到 $\textit{target} - \textit{numbers}[i]$ 的位置，如果存在，那么返回 $[i, j]$ 即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(1)$。其中 $n$ 为数组 $\textit{numbers}$ 的长度。

## TypeScript 答案

```ts
function twoSum(numbers: number[], target: number): number[] {
    const n = numbers.length;
    for (let i = 0; ; ++i) {
        const x = target - numbers[i];
        let l = i + 1;
        let r = n - 1;
        while (l < r) {
            const mid = (l + r) >> 1;
            if (numbers[mid] >= x) {
                r = mid;
            } else {
                l = mid + 1;
            }
        }
        if (numbers[l] === x) {
            return [i, l];
        }
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof2/%E5%89%91%E6%8C%87%20Offer%20II%20006.%20%E6%8E%92%E5%BA%8F%E6%95%B0%E7%BB%84%E4%B8%AD%E4%B8%A4%E4%B8%AA%E6%95%B0%E5%AD%97%E4%B9%8B%E5%92%8C/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
