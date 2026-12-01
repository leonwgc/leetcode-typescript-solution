# 805. 数组的均值分割

中途相遇 · 困难　|　[力扣原题](https://leetcode.cn/problems/split-array-with-same-average/)　|　[返回本类目录](../README.md)

## 题目

<p>给定你一个整数数组<meta charset="UTF-8" />&nbsp;<code>nums</code></p>

<p>我们要将<meta charset="UTF-8" />&nbsp;<code>nums</code>&nbsp;数组中的每个元素移动到&nbsp;<code>A</code>&nbsp;数组 或者&nbsp;<code>B</code>&nbsp;数组中，使得&nbsp;<code>A</code>&nbsp;数组和<meta charset="UTF-8" />&nbsp;<code>B</code>&nbsp;数组不为空，并且<meta charset="UTF-8" />&nbsp;<code>average(A) == average(B)</code>&nbsp;。</p>

<p>如果可以完成则返回<code>true</code>&nbsp;， 否则返回 <code>false</code>&nbsp;&nbsp;。</p>

<p><strong>注意：</strong>对于数组<meta charset="UTF-8" />&nbsp;<code>arr</code>&nbsp;, <meta charset="UTF-8" />&nbsp;<code>average(arr)</code>&nbsp;是<meta charset="UTF-8" />&nbsp;<code>arr</code>&nbsp;的所有元素的和除以<meta charset="UTF-8" />&nbsp;<code>arr</code>&nbsp;长度。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入:</strong> nums = [1,2,3,4,5,6,7,8]
<strong>输出:</strong> true
<strong>解释: </strong>我们可以将数组分割为 [1,4,5,8] 和 [2,3,6,7], 他们的平均值都是4.5。
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> nums = [3,1]
<strong>输出:</strong> false
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 30</code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**折半枚举**

子集与全体平均数相同，等价于子集和乘总长度等于总和乘子集大小。按左右半区枚举可将指数规模减半。

## 解题过程

按选取个数收集左右子集和。枚举所有非空真子集的大小，仅处理目标和为整数的情况，再查找左右两边能否拼出目标和。

## TypeScript 答案

```ts
function splitArraySameAverage(nums: number[]): boolean {
    const n = nums.length,
        total = nums.reduce((a, b) => a + b, 0),
        mid = n >> 1,
        left = subsetGroups(nums.slice(0, mid)),
        right = subsetGroups(nums.slice(mid)).map((a) => new Set(a));
    for (let size = 1; size <= n / 2; size++) {
        if ((total * size) % n) continue;
        const target = (total * size) / n;
        for (let k = 0; k < left.length && k <= size; k++) {
            const group = right[size - k];
            if (group && left[k].some((x) => group.has(target - x))) return true;
        }
    }
    return false;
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0805.Split%20Array%20With%20Same%20Average/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
