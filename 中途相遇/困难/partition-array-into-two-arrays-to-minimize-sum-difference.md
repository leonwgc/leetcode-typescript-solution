# 2035. 将数组分成两个数组并最小化数组和的差

中途相遇 · 困难　|　[力扣原题](https://leetcode.cn/problems/partition-array-into-two-arrays-to-minimize-sum-difference/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个长度为 <code>2 * n</code>&nbsp;的整数数组。你需要将&nbsp;<code>nums</code>&nbsp;分成&nbsp;<strong>两个</strong>&nbsp;长度为&nbsp;<code>n</code>&nbsp;的数组，分别求出两个数组的和，并 <strong>最小化</strong>&nbsp;两个数组和之&nbsp;<b>差的绝对值</b>&nbsp;。<code>nums</code>&nbsp;中每个元素都需要放入两个数组之一。</p>

<p>请你返回&nbsp;<strong>最小</strong>&nbsp;的数组和之差。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="example-1" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2000-2099/2035.Partition%20Array%20Into%20Two%20Arrays%20to%20Minimize%20Sum%20Difference/images/ex1.png" style="width: 240px; height: 106px;"></p>

<pre><b>输入：</b>nums = [3,9,7,3]
<b>输出：</b>2
<strong>解释：</strong>最优分组方案是分成 [3,9] 和 [7,3] 。
数组和之差的绝对值为 abs((3 + 9) - (7 + 3)) = 2 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums = [-36,36]
<b>输出：</b>72
<strong>解释：</strong>最优分组方案是分成 [-36] 和 [36] 。
数组和之差的绝对值为 abs((-36) - (36)) = 72 。
</pre>

<p><strong>示例 3：</strong></p>

<p><img alt="example-3" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2000-2099/2035.Partition%20Array%20Into%20Two%20Arrays%20to%20Minimize%20Sum%20Difference/images/ex3.png" style="width: 316px; height: 106px;"></p>

<pre><b>输入：</b>nums = [2,-1,0,4,-2,-9]
<b>输出：</b>0
<strong>解释：</strong>最优分组方案是分成 [2,4,-9] 和 [-1,0,-2] 。
数组和之差的绝对值为 abs((2 + 4 + -9) - (-1 + 0 + -2)) = 0 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 15</code></li>
    <li><code>nums.length == 2 * n</code></li>
    <li><code>-10<sup>7</sup> &lt;= nums[i] &lt;= 10<sup>7</sup></code></li>
</ul>

## 解题思路

**按数量分组的折半枚举**

选择 n 个元素作为第一组，目标是在数量约束下让其和靠近总和的一半。左边选 k 个时右边必须选 n−k 个。

## 解题过程

独立枚举两半、按选取个数分桶。在配对桶中二分最接近所需值的右和，计算两组差的绝对值并更新最优。

## TypeScript 答案

```ts
function minimumDifference(nums: number[]): number {
    const n = nums.length / 2,
        total = nums.reduce((a, b) => a + b, 0),
        left = subsetGroups(nums.slice(0, n)),
        right = subsetGroups(nums.slice(n));
    let best = Infinity;
    for (let k = 0; k <= n; k++) {
        const group = right[n - k].sort((a, b) => a - b);
        for (const x of left[k]) {
            const j = lowerBound(group, total / 2 - x);
            for (const i of [j - 1, j])
                if (i >= 0 && i < group.length)
                    best = Math.min(best, Math.abs(total - 2 * (x + group[i])));
        }
    }
    return best;
}
function lowerBound(a: number[], value: number): number {
    let l = 0,
        r = a.length;
    while (l < r) {
        const m = (l + r) >>> 1;
        if (a[m] < value) l = m + 1;
        else r = m;
    }
    return l;
}
function subsetGroups(values: number[]): number[][] {
    const groups: number[][] = Array.from({ length: values.length + 1 }, () => []);
    groups[0].push(0);
    for (let i = 0; i < values.length; i++)
        for (let j = i; j >= 0; j--)
            for (const v of groups[j]) groups[j + 1].push(v + values[i]);
    return groups;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2000-2099/2035.Partition%20Array%20Into%20Two%20Arrays%20to%20Minimize%20Sum%20Difference/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
