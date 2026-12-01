# 673. 最长递增子序列的个数

线段树 · 中等　|　[力扣原题](https://leetcode.cn/problems/number-of-longest-increasing-subsequence/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个未排序的整数数组<meta charset="UTF-8" />&nbsp;<code>nums</code>&nbsp;，&nbsp;<em>返回最长递增子序列的个数</em>&nbsp;。</p>

<p><strong>注意</strong>&nbsp;这个数列必须是 <strong>严格</strong> 递增的。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入:</strong> [1,3,5,4,7]
<strong>输出:</strong> 2
<strong>解释:</strong> 有两个最长递增子序列，分别是 [1, 3, 4, 7] 和[1, 3, 5, 7]。
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> [2,2,2,2,2]
<strong>输出:</strong> 5
<strong>解释:</strong> 最长递增子序列的长度是1，并且存在5个子序列的长度为1，因此输出5。
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong>&nbsp;</p>

<p><meta charset="UTF-8" /></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 2000</code></li>
    <li><code>-10<sup>6</sup>&nbsp;&lt;= nums[i] &lt;= 10<sup>6</sup></code></li>
</ul>

## 解题思路

**动态规划**

既要 LIS 长度也要条数。只记长度会漏掉并列最长的组合。 $n\le 2000$，平方 DP 可过。

$f[i]$、 $\textit{cnt}[i]$ 分别为以 $i$ 结尾的最长长度与条数。 $\textit{nums}[j]<\textit{nums}[i]$ 时按 $f[j]+1$ 更新或累加。最后把长度为全局最大的 $\textit{cnt}$ 相加。

## 解题过程

我们定义 $f[i]$ 表示以 $\textit{nums}[i]$ 结尾的最长递增子序列的长度，定义 $\textit{cnt}[i]$ 表示以 $\textit{nums}[i]$ 结尾的最长递增子序列的个数。初始时 $f[i]=1$, $\textit{cnt}[i]=1$。另外，定义 $mx$ 表示最长递增子序列的长度，定义 $\textit{ans}$ 表示最长递增子序列的个数。

对于每一个 $\textit{nums}[i]$，我们枚举 $\textit{nums}[0:i-1]$ 中的所有元素 $\textit{nums}[j]$，如果 $\textit{nums}[j] \lt \textit{nums}[i]$，则 $\textit{nums}[i]$ 可以接在 $\textit{nums}[j]$ 后面，形成一个更长的递增子序列。如果 $f[i] \lt f[j] + 1$，说明以 $\textit{nums}[i]$ 结尾的最长递增子序列的长度增加了，那么我们需要更新 $f[i]=f[j]+1$，并且 $\textit{cnt}[i]=\textit{cnt}[j]$。如果 $f[i]=f[j]+1$，说明我们找到了一条长度与之前相同的最长递增子序列，那么我们需要将 $\textit{cnt}[i]$ 增加 $\textit{cnt}[j]$。然后，如果 $mx \lt f[i]$，说明最长递增子序列的长度增加了，那么我们需要更新 $mx=f[i]$，并且 $\textit{ans}=\textit{cnt}[i]$。如果 $mx=f[i]$，说明我们找到了一条长度与之前相同的最长递增子序列，那么我们需要将 $\textit{ans}$ 增加 $\textit{cnt}[i]$。

最后，我们返回 $\textit{ans}$ 即可。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function findNumberOfLIS(nums: number[]): number {
    const n = nums.length;
    let [ans, mx] = [0, 0];
    const f: number[] = Array(n).fill(1);
    const cnt: number[] = Array(n).fill(1);
    for (let i = 0; i < n; ++i) {
        for (let j = 0; j < i; ++j) {
            if (nums[j] < nums[i]) {
                if (f[i] < f[j] + 1) {
                    f[i] = f[j] + 1;
                    cnt[i] = cnt[j];
                } else if (f[i] === f[j] + 1) {
                    cnt[i] += cnt[j];
                }
            }
        }
        if (mx < f[i]) {
            mx = f[i];
            ans = cnt[i];
        } else if (mx === f[i]) {
            ans += cnt[i];
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0673.Number%20of%20Longest%20Increasing%20Subsequence/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
