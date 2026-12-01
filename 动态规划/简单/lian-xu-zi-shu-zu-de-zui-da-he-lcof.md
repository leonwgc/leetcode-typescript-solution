# LCR 161. 连续天数的最高销售额

动态规划 · 简单　|　[力扣原题](https://leetcode.cn/problems/lian-xu-zi-shu-zu-de-zui-da-he-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>某公司每日销售额记于整数数组 <code>sales</code>，请返回所有 <strong>连续</strong> 一或多天销售额总和的最大值。</p>

<p>要求实现时间复杂度为 <code>O(n)</code> 的算法。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>sales = [-2,1,-3,4,-1,2,1,-5,4]
<strong>输出：</strong>6
<strong>解释：</strong>[4,-1,2,1] 此连续四天的销售总额最高，为 6。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>sales = [5,4,-1,7,8]
<strong>输出：</strong>23
<strong>解释：</strong>[5,4,-1,7,8] 此连续五天的销售总额最高，为 23。&nbsp;</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;=&nbsp;arr.length &lt;= 10^5</code></li>
    <li><code>-100 &lt;= arr[i] &lt;= 100</code></li>
</ul>

<p>注意：本题与主站 53 题相同：<a href="https://leetcode.cn/problems/maximum-subarray/">https://leetcode.cn/problems/maximum-subarray/</a></p>

## 解题思路

**动态规划**

枚举所有子数组是平方级。以 $i$ 结尾的最大和只取决于“接上一段”还是“从 $i$ 重开”，即 $f=\max(f,0)+x$。

滚动该值并维护全局最大即可，无需数组。

## 解题过程

我们定义 $f[i]$ 表示以第 $i$ 个数结尾的「连续子数组的最大和」，那么很显然我们要求的答案就是：

$$
\max_{0 \leq i \leq n-1} f[i]
$$

那么我们如何求 $f[i]$ 呢？我们可以考虑 $\textit{nums}[i]$ 单独成为一段还是加入 $f[i-1]$ 对应的那一段，这取决于 $\textit{nums}[i]$ 和 $f[i-1] + \textit{nums}[i]$ 哪个大，我们希望获得一个比较大的，于是可以写出这样的状态转移方程：

$$
f[i] = \max(f[i-1] + \textit{nums}[i], \textit{nums}[i])
$$

或者可以写成这样：

$$
f[i] = \max(f[i-1], 0) + \textit{nums}[i]
$$

我们可以不用开一个数组来存储所有的计算结果，而是只用两个变量 $f$ 和 $\textit{ans}$ 来维护对于每一个位置 $i$ 我们的最大值，这样我们可以省去空间复杂度的开销。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为数组长度。

## TypeScript 答案

```ts
function maxSales(nums: number[]): number {
    let res = nums[0];
    for (let i = 1; i < nums.length; i++) {
        nums[i] = Math.max(nums[i], nums[i - 1] + nums[i]);
        res = Math.max(res, nums[i]);
    }
    return res;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9842.%20%E8%BF%9E%E7%BB%AD%E5%AD%90%E6%95%B0%E7%BB%84%E7%9A%84%E6%9C%80%E5%A4%A7%E5%92%8C/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
