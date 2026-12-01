# 923. 三数之和的多种可能

计数 · 中等　|　[力扣原题](https://leetcode.cn/problems/3sum-with-multiplicity/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组<meta charset="UTF-8" />&nbsp;<code>arr</code>&nbsp;，以及一个整数&nbsp;<code>target</code>&nbsp;作为目标值，返回满足 <code>i &lt; j &lt; k</code> 且<meta charset="UTF-8" />&nbsp;<code>arr[i] + arr[j] + arr[k] == target</code>&nbsp;的元组&nbsp;<code>i, j, k</code>&nbsp;的数量。</p>

<p>由于结果会非常大，请返回 <code>10<sup>9</sup>&nbsp;+ 7</code>&nbsp;的模。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr = [1,1,2,2,3,3,4,4,5,5], target = 8
<strong>输出：</strong>20
<strong>解释：</strong>
按值枚举(arr[i], arr[j], arr[k])：
(1, 2, 5) 出现 8 次；
(1, 3, 4) 出现 8 次；
(2, 2, 4) 出现 2 次；
(2, 3, 3) 出现 2 次。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>arr = [1,1,2,2,2,2], target = 5
<strong>输出：</strong>12
<strong>解释：</strong>
arr[i] = 1, arr[j] = arr[k] = 2 出现 12 次：
我们从 [1,1] 中选择一个 1，有 2 种情况，
从 [2,2,2,2] 中选出两个 2，有 6 种情况。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= arr.length &lt;= 3000</code></li>
    <li><code>0 &lt;= arr[i] &lt;= 100</code></li>
    <li><code>0 &lt;= target &lt;= 300</code></li>
</ul>

## 解题思路

**计数 + 枚举**

求三元组之和等于 $\textit{target}$ 的方案数，值域 $[0,100]$， $n\le 3000$。枚举三个下标为立方级，偏紧。先计数，再枚举 $i<j$，第三个数 $c=\textit{target}-a-b$ 必须在 $j$ 之后。

枚举 $j$ 时先把当前 $b$ 从计数中减掉，再用表 $O(1)$ 取右侧 $c$ 的个数。

## 解题过程

我们可以用一个哈希表或者一个长度为 $101$ 的数组 $\textit{cnt}$ 统计数组 $\textit{arr}$ 中每个元素的出现次数。

然后，我们枚举数组 $\textit{arr}$ 中的每个元素 $\textit{arr}[j]$，先将 $\textit{cnt}[\textit{arr}[j]]$ 减一，然后再枚举 $\textit{arr}[j]$ 之前的元素 $\textit{arr}[i]$，计算 $c = \textit{target} - \textit{arr}[i] - \textit{arr}[j]$，如果 $c$ 在 $[0, 100]$ 的范围内，那么答案就加上 $\textit{cnt}[c]$，最后返回答案。

注意，这里的答案可能会超过 ${10}^9 + 7$，所以在每次加法操作后都要取模。

时间复杂度 $O(n^2)$，空间复杂度 $O(C)$。其中 $n$ 为数组 $\textit{arr}$ 的长度，而 $C$ 为数组 $\textit{arr}$ 中元素的最大值，本题中 $C = 100$。

## TypeScript 答案

```ts
function threeSumMulti(arr: number[], target: number): number {
    const mod = 10 ** 9 + 7;
    const cnt: number[] = Array(101).fill(0);
    for (const x of arr) {
        ++cnt[x];
    }
    let ans = 0;
    const n = arr.length;
    for (let j = 0; j < n; ++j) {
        --cnt[arr[j]];
        for (let i = 0; i < j; ++i) {
            const c = target - arr[i] - arr[j];
            if (c >= 0 && c < cnt.length) {
                ans = (ans + cnt[c]) % mod;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0900-0999/0923.3Sum%20With%20Multiplicity/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
