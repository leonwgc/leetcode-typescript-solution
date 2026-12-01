# 40. 组合总和 II

回溯 · 中等　|　[力扣原题](https://leetcode.cn/problems/combination-sum-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个候选人编号的集合&nbsp;<code>candidates</code>&nbsp;和一个目标数&nbsp;<code>target</code>&nbsp;，找出&nbsp;<code>candidates</code>&nbsp;中所有可以使数字和为&nbsp;<code>target</code>&nbsp;的组合。</p>

<p><code>candidates</code>&nbsp;中的每个数字在每个组合中只能使用&nbsp;<strong>一次</strong>&nbsp;。</p>

<p><strong>注意：</strong>解集不能包含重复的组合。&nbsp;</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1:</strong></p>

<pre>
<strong>输入:</strong> candidates =&nbsp;<code>[10,1,2,7,6,1,5]</code>, target =&nbsp;<code>8</code>,
<strong>输出:</strong>
[
[1,1,6],
[1,2,5],
[1,7],
[2,6]
]</pre>

<p><strong>示例&nbsp;2:</strong></p>

<pre>
<strong>输入:</strong> candidates =&nbsp;[2,5,2,1,2], target =&nbsp;5,
<strong>输出:</strong>
[
[1,2,2],
[5]
]</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;=&nbsp;candidates.length &lt;= 100</code></li>
    <li><code>1 &lt;=&nbsp;candidates[i] &lt;= 50</code></li>
    <li><code>1 &lt;= target &lt;= 30</code></li>
</ul>

## 解题思路

**排序 + 剪枝 + 回溯**

与上一题不同，每个数只能使用一次，且 $\textit{candidates}$ 中含有重复值。若不处理重复，同一组数会按不同下标组合被搜索多次。 $n \le 100$、 $\textit{target} \le 30$，更需要剪枝。

因此先排序，使相同数字相邻。同一层中若 $j \gt i$ 且值与前一个相同，说明该值已经作为本层选择搜索过，可以直接跳过。递归改为 $\textit{dfs}(j+1, \ldots)$，表示该下标用过就不能再用；若剩余 $s$ 小于当前值，则整支停止。

## 解题过程

我们可以先对数组进行排序，方便剪枝以及跳过重复的数字。

接下来，我们设计一个函数 $\textit{dfs}(i, s)$，表示从下标 $i$ 开始搜索，且剩余目标值为 $s$，其中 $i$ 和 $s$ 都是非负整数，当前搜索路径为 $t$，答案为 $\textit{ans}$。

在函数 $\textit{dfs}(i, s)$ 中，我们先判断 $s$ 是否为 $0$，如果是，则将当前搜索路径 $t$ 加入答案 $\textit{ans}$ 中，然后返回。如果 $i \geq n$，或者 $s \lt \textit{candidates}[i]$，说明当前路径不合法，直接返回。否则，我们从下标 $i$ 开始搜索，搜索的下标范围是 $j \in [i, n)$，其中 $n$ 为数组 $\textit{candidates}$ 的长度。在搜索的过程中，如果 $j \gt i$ 并且 $\textit{candidates}[j] = \textit{candidates}[j - 1]$，说明当前数字与上一个数字相同，我们可以跳过当前数字，因为上一个数字已经搜索过了。否则，我们将当前数字加入搜索路径 $t$ 中，然后递归调用函数 $\textit{dfs}(j + 1, s - \textit{candidates}[j])$，然后将当前数字从搜索路径 $t$ 中移除。

在主函数中，我们只要调用函数 $\textit{dfs}(0, \textit{target})$，即可得到答案。

时间复杂度 $O(2^n n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{candidates}$ 的长度。由于剪枝，实际的时间复杂度要远小于 $O(2^n n)$。

相似题目：

- [39. 组合总和](https://github.com/doocs/leetcode/blob/main/solution/0000-0099/0039.Combination%20Sum/README.md)
- [77. 组合](https://github.com/doocs/leetcode/blob/main/solution/0000-0099/0077.Combinations/README.md)
- [216. 组合总和 III](https://github.com/doocs/leetcode/blob/main/solution/0200-0299/0216.Combination%20Sum%20III/README.md)

## TypeScript 答案

```ts
function combinationSum2(candidates: number[], target: number): number[][] {
    candidates.sort((a, b) => a - b);
    const ans: number[][] = [];
    const t: number[] = [];
    const dfs = (i: number, s: number) => {
        if (s === 0) {
            ans.push(t.slice());
            return;
        }
        if (i >= candidates.length || s < candidates[i]) {
            return;
        }
        for (let j = i; j < candidates.length; j++) {
            if (j > i && candidates[j] === candidates[j - 1]) {
                continue;
            }
            t.push(candidates[j]);
            dfs(j + 1, s - candidates[j]);
            t.pop();
        }
    };
    dfs(0, target);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0040.Combination%20Sum%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
