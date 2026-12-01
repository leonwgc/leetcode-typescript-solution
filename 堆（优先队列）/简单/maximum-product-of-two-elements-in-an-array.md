# 1464. 数组中两元素的最大乘积

堆（优先队列） · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-product-of-two-elements-in-an-array/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>。</p>

<p>请你选择数组的两个 <strong>不同</strong> 下标 <code>i</code> 和 <code>j</code><em>，</em></p>

<p>返回&nbsp;<code>(nums[i] - 1) * (nums[j] - 1)</code> 的 <strong>最大值</strong>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,4,5,2]
<strong>输出：</strong>12
<strong>解释：</strong>如果选择下标 i=1 和 j=2（下标从 0 开始），则可以获得最大值，(nums[1]-1)*(nums[2]-1) = (4-1)*(5-1) = 3*4 = 12 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,5,4,5]
<strong>输出：</strong>16
<strong>解释：</strong>选择下标 i=1 和 j=3（下标从 0 开始），则可以获得最大值 (5-1)*(5-1) = 16 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,7]
<strong>输出：</strong>12
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= nums.length &lt;= 500</code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10^3</code></li>
</ul>

## 解题思路

**暴力枚举**

$n\le 500$，枚举所有无序对计算 $(a-1)(b-1)$ 的最大值即可。

## 解题过程

双重循环，枚举所有的下标对，求出 $(\textit{nums}[i]-1) \times (\textit{nums}[j]-1)$ 的最大值。其中 $i \neq j$。

时间复杂度 $O(n^2)$。

## TypeScript 答案

```ts
function maxProduct(nums: number[]): number {
    const n = nums.length;
    for (let i = 0; i < 2; i++) {
        let maxIdx = i;
        for (let j = i + 1; j < n; j++) {
            if (nums[j] > nums[maxIdx]) {
                maxIdx = j;
            }
        }
        [nums[i], nums[maxIdx]] = [nums[maxIdx], nums[i]];
    }
    return (nums[0] - 1) * (nums[1] - 1);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1400-1499/1464.Maximum%20Product%20of%20Two%20Elements%20in%20an%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
