# 3411. 最长乘积等价子数组

数论 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-subarray-with-equal-products/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由&nbsp;<strong>正整数&nbsp;</strong>组成的数组 <code>nums</code>。</p>

<p>如果一个数组 <code>arr</code> 满足 <code>prod(arr) == lcm(arr) * gcd(arr)</code>，则称其为&nbsp;<strong>乘积等价数组&nbsp;</strong>，其中：</p>

<ul>
    <li><code>prod(arr)</code> 表示 <code>arr</code> 中所有元素的乘积。</li>
    <li><code>gcd(arr)</code> 表示 <code>arr</code> 中所有元素的最大公因数 (<span data-keyword="gcd-function">GCD</span>)。</li>
    <li><code>lcm(arr)</code> 表示 <code>arr</code> 中所有元素的最小公倍数 (<span data-keyword="lcm-function">LCM</span>)。</li>
</ul>

<p>返回数组 <code>nums</code> 的&nbsp;<strong>最长</strong> <strong>乘积等价 <span data-keyword="subarray-nonempty">子数组</span>&nbsp;</strong>的长度。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,1,2,1,1,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">5</span></p>

<p><strong>解释：</strong>&nbsp;</p>

<p>最长的乘积等价子数组是 <code>[1, 2, 1, 1, 1]</code>，其中&nbsp;<code>prod([1, 2, 1, 1, 1]) = 2</code>，&nbsp;<code>gcd([1, 2, 1, 1, 1]) = 1</code>，以及&nbsp;<code>lcm([1, 2, 1, 1, 1]) = 2</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [2,3,4,5,6]</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong>&nbsp;</p>

<p>最长的乘积等价子数组是 <code>[3, 4, 5]</code>。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,3,1,4,5,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">5</span></p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= nums.length &lt;= 100</code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10</code></li>
</ul>

## 解题思路

乘积等于最大公约数与最小公倍数之积，是对子数组的一个代数条件。 $n\le 100$ 且元素 $\le 10$，枚举全体子数组并维护乘积、GCD、LCM 即可。

## 解题过程

乘积增长很快，超过「全体 LCM 再乘最大值」这一上界后，再向右延伸不可能再满足等式，应当截断。

因此固定左端 $i$，向右累乘并更新 $g$、 $l$，当 $p=g\cdot l$ 时用长度更新答案；当 $p$ 过大时跳出内层循环。

## TypeScript 答案

```ts
function maxLength(nums: number[]): number {
    const gcd = (a: number, b: number): number => (b ? gcd(b, a % b) : a);
    const lcm = (a: number, b: number): number => (a / gcd(a, b)) * b;
    let mx = 0,
        ml = 1;
    for (const x of nums) {
        mx = Math.max(mx, x);
        ml = lcm(ml, x);
    }
    const maxP = ml * mx;
    const n = nums.length;
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        let p = 1,
            g = 0,
            l = 1;
        for (let j = i; j < n; ++j) {
            p *= nums[j];
            g = gcd(g, nums[j]);
            l = lcm(l, nums[j]);
            if (p === g * l) {
                ans = Math.max(ans, j - i + 1);
            }
            if (p > maxP) {
                break;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3400-3499/3411.Maximum%20Subarray%20With%20Equal%20Products/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
