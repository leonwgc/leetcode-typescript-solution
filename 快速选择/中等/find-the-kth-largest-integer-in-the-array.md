# 1985. 找出数组中的第 K 大整数

快速选择 · 中等　|　[力扣原题](https://leetcode.cn/problems/find-the-kth-largest-integer-in-the-array/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串数组 <code>nums</code> 和一个整数 <code>k</code> 。<code>nums</code> 中的每个字符串都表示一个不含前导零的整数。</p>

<p>返回 <code>nums</code> 中表示第 <code>k</code> 大整数的字符串。</p>

<p><strong>注意：</strong>重复的数字在统计时会视为不同元素考虑。例如，如果 <code>nums</code> 是 <code>["1","2","2"]</code>，那么 <code>"2"</code> 是最大的整数，<code>"2"</code> 是第二大的整数，<code>"1"</code> 是第三大的整数。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = ["3","6","7","10"], k = 4
<strong>输出：</strong>"3"
<strong>解释：</strong>
nums 中的数字按非递减顺序排列为 ["3","6","7","10"]
其中第 4 大整数是 "3"
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = ["2","21","12","1"], k = 3
<strong>输出：</strong>"2"
<strong>解释：</strong>
nums 中的数字按非递减顺序排列为 ["1","2","12","21"]
其中第 3 大整数是 "2"
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = ["0","0"], k = 2
<strong>输出：</strong>"0"
<strong>解释：</strong>
nums 中的数字按非递减顺序排列为 ["0","0"]
其中第 2 大整数是 "0"
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>1 &lt;= nums[i].length &lt;= 100</code></li>
    <li><code>nums[i]</code> 仅由数字组成</li>
    <li><code>nums[i]</code> 不含任何前导零</li>
</ul>

## 解题思路

**十进制字符串排序**

无前导零的非负整数字符串先比较长度，长度相同再按字典序比较，就能避免精度损失。

## 解题过程

根据这一规则按降序排序，重复元素各占一个名次，读取第 k 个字符串。

## TypeScript 答案

```ts
function kthLargestNumber(nums: string[], k: number): string {
    return nums.sort((a, b) => b.length - a.length || (a > b ? -1 : a < b ? 1 : 0))[k - 1];
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1900-1999/1985.Find%20the%20Kth%20Largest%20Integer%20in%20the%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
