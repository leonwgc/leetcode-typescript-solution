# 2597. 美丽子集的数目

组合数学 · 中等　|　[力扣原题](https://leetcode.cn/problems/the-number-of-beautiful-subsets/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由正整数组成的数组 <code>nums</code> 和一个 <strong>正</strong> 整数 <code>k</code> 。</p>

<p>如果 <code>nums</code> 的子集中，任意两个整数的绝对差均不等于 <code>k</code> ，则认为该子数组是一个 <strong>美丽</strong> 子集。</p>

<p>返回数组 <code>nums</code> 中 <strong>非空</strong> 且 <strong>美丽</strong> 的子集数目。</p>

<p><code>nums</code> 的子集定义为：可以经由 <code>nums</code> 删除某些元素（也可能不删除）得到的一个数组。只有在删除元素时选择的索引不同的情况下，两个子集才会被视作是不同的子集。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [2,4,6], k = 2
<strong>输出：</strong>4
<strong>解释：</strong>数组 nums 中的美丽子集有：[2], [4], [6], [2, 6] 。
可以证明数组 [2,4,6] 中只存在 4 个美丽子集。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1], k = 1
<strong>输出：</strong>1
<strong>解释：</strong>数组 nums 中的美丽数组有：[1] 。
可以证明数组 [1] 中只存在 1 个美丽子集。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 18</code></li>
    <li><code>1 &lt;= nums[i], k &lt;= 1000</code></li>
</ul>

## 解题思路

**计数 + 回溯**

子集美丽当且仅当其中任意两数之差的绝对值不为 $k$，空集不计。 $n\le 20$，枚举 $2^n$ 个子集可行。

回溯时对每个数选择或不选；选 $x$ 当且仅当 $x-k$ 与 $x+k$ 都尚未出现。用计数器维护已选频次，初始答案为 $-1$ 以扣除空集。

## 解题过程

我们用哈希表或数组 $\textit{cnt}$ 记录当前已经选择的数字以及它们的个数，用 $\textit{ans}$ 记录美丽子集的数目，初始时 $\textit{ans} = -1$，表示排除空集。

对于数组 $\textit{nums}$ 中的每个数字 $x$，我们有两种选择：

- 不选择 $x$，此时直接递归到下一个数字；
- 选择 $x$，此时需要判断 $x + k$ 和 $x - k$ 是否已经在 $\textit{cnt}$ 中出现过，如果都没有出现过，那么我们就可以选择 $x$，此时我们将 $x$ 的个数加一，然后递归到下一个数字，最后将 $x$ 的个数减一。

最后，我们返回 $\textit{ans}$ 即可。

时间复杂度 $O(2^n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function beautifulSubsets(nums: number[], k: number): number {
    let ans: number = -1;
    const cnt: number[] = new Array(1010).fill(0);
    const n: number = nums.length;
    const dfs = (i: number) => {
        if (i >= n) {
            ++ans;
            return;
        }
        dfs(i + 1);
        const ok1: boolean = nums[i] + k >= 1010 || cnt[nums[i] + k] === 0;
        const ok2: boolean = nums[i] - k < 0 || cnt[nums[i] - k] === 0;
        if (ok1 && ok2) {
            ++cnt[nums[i]];
            dfs(i + 1);
            --cnt[nums[i]];
        }
    };
    dfs(0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2500-2599/2597.The%20Number%20of%20Beautiful%20Subsets/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
