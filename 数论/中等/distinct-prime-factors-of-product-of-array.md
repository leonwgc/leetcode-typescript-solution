# 2521. 数组乘积中的不同质因数数目

数论 · 中等　|　[力扣原题](https://leetcode.cn/problems/distinct-prime-factors-of-product-of-array/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个正整数数组 <code>nums</code> ，对 <code>nums</code> 所有元素求积之后，找出并返回乘积中 <strong>不同质因数</strong> 的数目。</p>

<p><strong>注意：</strong></p>

<ul>
    <li><strong>质数</strong> 是指大于 <code>1</code> 且仅能被 <code>1</code> 及自身整除的数字。</li>
    <li>如果 <code>val2 / val1</code> 是一个整数，则整数 <code>val1</code> 是另一个整数 <code>val2</code> 的一个因数。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>nums = [2,4,3,7,10,6]
<strong>输出：</strong>4
<strong>解释：</strong>
nums 中所有元素的乘积是：2 * 4 * 3 * 7 * 10 * 6 = 10080 = 2<sup>5</sup> * 3<sup>2</sup> * 5 * 7 。
共有 4 个不同的质因数，所以返回 4 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>nums = [2,4,8,16]
<strong>输出：</strong>1
<strong>解释：</strong>
nums 中所有元素的乘积是：2 * 4 * 8 * 16 = 1024 = 2<sup>10</sup> 。
共有 1 个不同的质因数，所以返回 1 。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>2 &lt;= nums[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**哈希表 + 质因数分解**

所求是 $\prod \textit{nums}[i]$ 的不同质因数个数。先算出乘积再分解， $m_i\le 10^3$、 $n\le 10^4$ 时乘积会溢出且无必要：乘积的质因数就是各元素质因数的并。

对每个 $n$ 试除分解，把因子放入集合，最后返回集合大小。单次分解 $O(\sqrt{m})$。

## 解题过程

对于数组中的每个元素，先对其进行质因数分解，然后将分解出的质因数加入哈希表中。最后返回哈希表的大小即可。

时间复杂度 $O(n \sqrt{m})$，空间复杂度 $O(\frac{m}{\log m})$。其中 $n$ 和 $m$ 分别为数组的长度和数组中元素的最大值。

## TypeScript 答案

```ts
function distinctPrimeFactors(nums: number[]): number {
    const s: Set<number> = new Set();
    for (let n of nums) {
        let i = 2;
        while (i <= n / i) {
            if (n % i === 0) {
                s.add(i);
                while (n % i === 0) {
                    n = Math.floor(n / i);
                }
            }
            ++i;
        }
        if (n > 1) {
            s.add(n);
        }
    }
    return s.size;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2500-2599/2521.Distinct%20Prime%20Factors%20of%20Product%20of%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
