# 164. 最大间距

基数排序 · 中等　|　[力扣原题](https://leetcode.cn/problems/maximum-gap/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个无序的数组&nbsp;<code>nums</code>，返回 <em>数组在排序之后，相邻元素之间最大的差值</em> 。如果数组元素个数小于 2，则返回 <code>0</code> 。</p>

<p>您必须编写一个在「线性时间」内运行并使用「线性额外空间」的算法。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1:</strong></p>

<pre>
<strong>输入:</strong> nums = [3,6,9,1]
<strong>输出:</strong> 3
<strong>解释:</strong> 排序后的数组是 [1,3,6,9]<strong><em>, </em></strong>其中相邻元素 (3,6) 和 (6,9) 之间都存在最大差值 3。</pre>

<p><strong>示例&nbsp;2:</strong></p>

<pre>
<strong>输入:</strong> nums = [10]
<strong>输出:</strong> 0
<strong>解释:</strong> 数组元素个数小于 2，因此返回 0。</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**基数排序**

非负整数可以从最低字节起做稳定计数排序。每轮按一个字节分桶，低位形成的次序会在高位相同的组内保留。

## 解题过程

进行四轮 256 桶分配，每轮先数频次，再按前缀起点稳定写入。排序完扫描相邻数的差，长度不足二时返回零。

## TypeScript 答案

```ts
function maximumGap(nums: number[]): number {
    let a = nums.slice();
    for (let shift = 0; shift < 32; shift += 8) {
        const offsets = Array<number>(256).fill(0);
        for (const x of a) offsets[(x >>> shift) & 255]++;
        let sum = 0;
        for (let i = 0; i < 256; i++) {
            const n = offsets[i];
            offsets[i] = sum;
            sum += n;
        }
        const b = Array<number>(a.length);
        for (const x of a) b[offsets[(x >>> shift) & 255]++] = x;
        a = b;
    }
    let gap = 0;
    for (let i = 1; i < a.length; i++) gap = Math.max(gap, a[i] - a[i - 1]);
    return gap;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0164.Maximum%20Gap/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
