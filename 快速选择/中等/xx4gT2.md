# LCR 076. 数组中的第 K 个最大元素

快速选择 · 中等　|　[力扣原题](https://leetcode.cn/problems/xx4gT2/)　|　[返回本类目录](../README.md)

## 题目

<p>给定整数数组 <code>nums</code> 和整数 <code>k</code>，请返回数组中第 <code><strong>k</strong></code> 个最大的元素。</p>

<p>请注意，你需要找的是数组排序后的第 <code>k</code> 个最大的元素，而不是第 <code>k</code> 个不同的元素。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,2,1,5,6,4], k = 2
<strong>输出：</strong>5
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,2,3,1,2,4,5,5,6], k = 4
<strong>输出：</strong>4</pre>

<p>&nbsp;</p>

<p><strong>提示： </strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>-10<sup>4</sup>&nbsp;&lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
</ul>

<p>&nbsp;</p>

<p><meta charset="UTF-8" />注意：本题与主站 215&nbsp;题相同：&nbsp;<a href="https://leetcode.cn/problems/kth-largest-element-in-an-array/">https://leetcode.cn/problems/kth-largest-element-in-an-array/</a></p>

## 解题思路

**选择排序位置**

第 k 大对应升序下标 n−k。用随机划分将小于、等于、大于枢轴的元素分开。

## 解题过程

如果目标下标落在等值区间便直接返回，否则缩小左右边界，仅处理含该下标的那一边。

## TypeScript 答案

```ts
function findKthLargest(nums: number[], k: number): number {
    const target = nums.length - k;
    let l = 0,
        r = nums.length - 1;
    while (l <= r) {
        const pivot = nums[l + Math.floor(Math.random() * (r - l + 1))];
        let a = l,
            i = l,
            b = r;
        while (i <= b) {
            if (nums[i] < pivot) {
                [nums[a], nums[i]] = [nums[i], nums[a]];
                a++;
                i++;
            } else if (nums[i] > pivot) {
                [nums[i], nums[b]] = [nums[b], nums[i]];
                b--;
            } else i++;
        }
        if (target < a) r = a - 1;
        else if (target > b) l = b + 1;
        else return pivot;
    }
    throw new Error('无效的 k');
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof2/%E5%89%91%E6%8C%87%20Offer%20II%20076.%20%E6%95%B0%E7%BB%84%E4%B8%AD%E7%9A%84%E7%AC%AC%20k%20%E5%A4%A7%E7%9A%84%E6%95%B0%E5%AD%97/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
