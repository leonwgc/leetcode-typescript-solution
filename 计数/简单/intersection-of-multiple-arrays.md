# 2248. 多个数组求交集

计数 · 简单　|　[力扣原题](https://leetcode.cn/problems/intersection-of-multiple-arrays/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个二维整数数组 <code>nums</code> ，其中 <code>nums[i]</code> 是由 <strong>不同</strong> 正整数组成的一个非空数组，按 <strong>升序排列</strong> 返回一个数组，数组中的每个元素在 <code>nums</code>&nbsp;<strong>所有数组</strong> 中都出现过。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [[<em><strong>3</strong></em>,1,2,<em><strong>4</strong></em>,5],[1,2,<em><strong>3</strong></em>,<em><strong>4</strong></em>],[<em><strong>3</strong></em>,<em><strong>4</strong></em>,5,6]]
<strong>输出：</strong>[3,4]
<strong>解释：</strong>
nums[0] = [<em><strong>3</strong></em>,1,2,<em><strong>4</strong></em>,5]，nums[1] = [1,2,<em><strong>3</strong></em>,<em><strong>4</strong></em>]，nums[2] = [<em><strong>3</strong></em>,<em><strong>4</strong></em>,5,6]，在 nums 中每个数组中都出现的数字是 3 和 4 ，所以返回 [3,4] 。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [[1,2,3],[4,5,6]]
<strong>输出：</strong>[]
<strong>解释：</strong>
不存在同时出现在 nums[0] 和 nums[1] 的整数，所以返回一个空列表 [] 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 1000</code></li>
    <li><code>1 &lt;= sum(nums[i].length) &lt;= 1000</code></li>
    <li><code>1 &lt;= nums[i][j] &lt;= 1000</code></li>
    <li><code>nums[i]</code> 中的所有值 <strong>互不相同</strong></li>
</ul>

## 解题思路

**计数**

求同时出现在每一个子数组中的数，并升序输出。各子数组内部元素互异，值域为 $[1,1000]$。逐对做集合交也可以，但多次分配集合没有必要。

开长度为 $1001$ 的计数数组，每在一个子数组中见到 $x$ 就给 $\textit{cnt}[x]$ 加一。最后 $\textit{cnt}[x]$ 等于子数组个数的那些 $x$ 即为交集，按下标输出已有序。

## 解题过程

遍历数组 `nums`，对于每个数组 `arr`，统计数组 `arr` 中每个数字出现的次数，然后遍历计数数组，统计出现次数等于数组 `nums` 的长度的数字，即为答案。

时间复杂度 $O(N)$，空间复杂度 $O(1000)$。其中 $N$ 为数组 $\textit{nums}$ 中数字的总数。

## TypeScript 答案

```ts
function intersection(nums: number[][]): number[] {
    const cnt = new Array(1001).fill(0);
    for (const arr of nums) {
        for (const x of arr) {
            cnt[x]++;
        }
    }
    const ans: number[] = [];
    for (let x = 0; x < 1001; x++) {
        if (cnt[x] === nums.length) {
            ans.push(x);
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2200-2299/2248.Intersection%20of%20Multiple%20Arrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
