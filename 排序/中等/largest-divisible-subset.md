# 368. 最大整除子集

排序 · 中等　|　[力扣原题](https://leetcode.cn/problems/largest-divisible-subset/)　|　[返回本类目录](../README.md)

## 题目

给你一个由 <strong>无重复</strong> 正整数组成的集合 <code>nums</code> ，请你找出并返回其中最大的整除子集 <code>answer</code> ，子集中每一元素对 <code>(answer[i], answer[j])</code> 都应当满足：
<ul>
    <li><code>answer[i] % answer[j] == 0</code> ，或</li>
    <li><code>answer[j] % answer[i] == 0</code></li>
</ul>

<p>如果存在多个有效解子集，返回其中任何一个均可。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3]
<strong>输出：</strong>[1,2]
<strong>解释：</strong>[1,3] 也会被视为正确答案。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,4,8]
<strong>输出：</strong>[1,2,4,8]
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= nums.length <= 1000</code></li>
    <li><code>1 <= nums[i] <= 2 * 10<sup>9</sup></code></li>
    <li><code>nums</code> 中的所有整数 <strong>互不相同</strong></li>
</ul>

## 解题思路

**排序 + 动态规划**

最大子集须任意两数互相整除。无序时整除关系不构成链。排序后只需看较大数是否整除较小数，转移与 LIS 相同。

$f[i]$ 为以 $\textit{nums}[i]$ 为最大元的最长整除子集。 $\textit{nums}[i]\% \textit{nums}[j]=0$ 则可接 $f[j]+1$。记下最大 $f$ 的下标，再倒序按长度递减还原元素。

## 解题过程

我们先对数组进行排序，这样可以保证对于任意的 $i \lt j$，如果 $\textit{nums}[i]$ 可以整除 $\textit{nums}[j]$，那么 $\textit{nums}[i]$ 一定在 $\textit{nums}[j]$ 的左边。

接下来，我们定义 $f[i]$ 表示以 $\textit{nums}[i]$ 为最大元素的最大整除子集的大小，初始时 $f[i]=1$。

对于每一个 $i$，我们从左往右枚举 $j$，如果 $\textit{nums}[i]$ 可以被 $\textit{nums}[j]$ 整除，那么 $f[i]$ 可以从 $f[j]$ 转移而来，我们更新 $f[i]=\max(f[i], f[j]+1)$。过程中，我们记录 $f[i]$ 的最大值的下标 $k$ 以及对应的子集大小 $m$。

最后，我们从 $k$ 开始倒序遍历，如果 $\textit{nums}[k]$ 可以被 $\textit{nums}[i]$ 整除，且 $f[i]=m$，那么 $\textit{nums}[i]$ 就是一个整除子集的元素，我们将 $\textit{nums}[i]$ 加入答案，并将 $m$ 减 $1$，同时更新 $k=i$。继续倒序遍历，直到 $m=0$。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 是数组的长度。

## TypeScript 答案

```ts
function largestDivisibleSubset(nums: number[]): number[] {
    nums.sort((a, b) => a - b);
    const n = nums.length;
    const f: number[] = Array(n).fill(1);
    let k = 0;

    for (let i = 0; i < n; ++i) {
        for (let j = 0; j < i; ++j) {
            if (nums[i] % nums[j] === 0) {
                f[i] = Math.max(f[i], f[j] + 1);
            }
        }
        if (f[k] < f[i]) {
            k = i;
        }
    }

    let m = f[k];
    const ans: number[] = [];
    for (let i = k; m > 0; --i) {
        if (nums[k] % nums[i] === 0 && f[i] === m) {
            ans.push(nums[i]);
            k = i;
            --m;
        }
    }

    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0368.Largest%20Divisible%20Subset/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
