# 47. 全排列 II

排序 · 中等　|　[力扣原题](https://leetcode.cn/problems/permutations-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个可包含重复数字的序列 <code>nums</code> ，<em><strong>按任意顺序</strong></em> 返回所有不重复的全排列。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,1,2]
<strong>输出：</strong>
[[1,1,2],
 [1,2,1],
 [2,1,1]]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3]
<strong>输出：</strong>[[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 8</code></li>
    <li><code>-10 &lt;= nums[i] &lt;= 10</code></li>
</ul>

## 解题思路

**排序 + 回溯**

若直接套上一题的回溯，再用集合去除重复结果，当 $n \le 8$ 且数组含相同数字时，搜索树会被复制多份，事后去重既慢又费空间。

两个相同的数在同一层交换顺序，得到的仍是同一个排列。因此相同值在同一层只应被选择一次。

为此先让相等的数相邻，并在同一层跳过「前一个相同值尚未使用」的情况。每个位置上每种值只展开一次，生成的都是不重复排列。

## 解题过程

我们可以先对数组进行排序，这样就可以将重复的数字放在一起，方便我们进行去重。

然后，我们设计一个函数 $\textit{dfs}(i)$，表示当前需要填写第 $i$ 个位置的数。函数的具体实现如下：

- 如果 $i = n$，说明我们已经填写完毕，将当前排列加入答案数组中，然后返回。
- 否则，我们枚举第 $i$ 个位置的数 $\textit{nums}[j]$，其中 $j$ 的范围是 $[0, n - 1]$。我们需要保证 $\textit{nums}[j]$ 没有被使用过，并且与前面枚举的数不同，这样才能保证当前排列不重复。如果满足条件，我们就可以填写 $\textit{nums}[j]$，并继续递归地填写下一个位置，即调用 $\textit{dfs}(i + 1)$。在递归调用结束后，我们需要将 $\textit{nums}[j]$ 标记为未使用，以便于进行后面的枚举。

在主函数中，我们首先对数组进行排序，然后调用 $\textit{dfs}(0)$，即从第 0 个位置开始填写，最终返回答案数组即可。

时间复杂度 $O(nn!)$，空间复杂度 $O(n)$。其中 $n$ 是数组的长度。需要进行 $n!$ 次枚举，每次枚举需要 $O(n)$ 的时间来判断是否重复。另外，我们需要一个标记数组来标记每个位置是否被使用过，因此空间复杂度为 $O(n)$。

相似题目：

- [46. 全排列](https://github.com/doocs/leetcode/blob/main/solution/0000-0099/0046.Permutations/README.md)

## TypeScript 答案

```ts
function permuteUnique(nums: number[]): number[][] {
    nums.sort((a, b) => a - b);
    const n = nums.length;
    const ans: number[][] = [];
    const t: number[] = Array(n);
    const vis: boolean[] = Array(n).fill(false);
    const dfs = (i: number) => {
        if (i === n) {
            ans.push(t.slice());
            return;
        }
        for (let j = 0; j < n; ++j) {
            if (vis[j] || (j > 0 && nums[j] === nums[j - 1] && !vis[j - 1])) {
                continue;
            }
            t[i] = nums[j];
            vis[j] = true;
            dfs(i + 1);
            vis[j] = false;
        }
    };
    dfs(0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0047.Permutations%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
