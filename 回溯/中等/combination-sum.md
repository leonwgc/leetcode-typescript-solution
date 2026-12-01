# 39. 组合总和

回溯 · 中等　|　[力扣原题](https://leetcode.cn/problems/combination-sum/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个 <strong>无重复元素</strong> 的整数数组&nbsp;<code>candidates</code> 和一个目标整数&nbsp;<code>target</code>&nbsp;，找出&nbsp;<code>candidates</code>&nbsp;中可以使数字和为目标数&nbsp;<code>target</code> 的 所有<em>&nbsp;</em><strong>不同组合</strong> ，并以列表形式返回。你可以按 <strong>任意顺序</strong> 返回这些组合。</p>

<p><code>candidates</code> 中的 <strong>同一个</strong> 数字可以 <strong>无限制重复被选取</strong> 。如果至少一个数字的被选数量不同，则两种组合是不同的。&nbsp;</p>

<p>对于给定的输入，保证和为&nbsp;<code>target</code> 的不同组合数少于 <code>150</code> 个。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1：</strong></p>

<pre>
<strong>输入：</strong>candidates = [2,3,6,7], target = 7
<strong>输出：</strong>[[2,2,3],[7]]
<strong>解释：</strong>
2 和 3 可以形成一组候选，2 + 2 + 3 = 7 。注意 2 可以使用多次。
7 也是一个候选， 7 = 7 。
仅有这两种组合。</pre>

<p><strong>示例&nbsp;2：</strong></p>

<pre>
<strong>输入: </strong>candidates = [2,3,5], target = 8
<strong>输出: </strong>[[2,2,2,2],[2,3,3],[3,5]]</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入: </strong>candidates = [2], target = 1
<strong>输出: </strong>[]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= candidates.length &lt;= 30</code></li>
    <li><code>2 &lt;= candidates[i] &lt;= 40</code></li>
    <li><code>candidates</code> 的所有元素 <strong>互不相同</strong></li>
    <li><code>1 &lt;= target &lt;= 40</code></li>
</ul>

## 解题思路

**排序 + 剪枝 + 回溯**

对每个数无限次选用或不选，搜完所有和为 $\textit{target}$ 的序列，在 $n \le 30$、 $\textit{target} \le 40$ 时，若不剪枝会搜出大量超过目标和的路径，且不同顺序会被当成不同组合。

组合与顺序无关，同一组数只应出现一次。因此先排序，搜索时只从当前下标向右选取，避免排列重复。排序后若剩余 $s$ 已小于 $\textit{candidates}[i]$，其后元素更大，整支可以停止。 $\textit{dfs}(i, s)$ 从 $i$ 起枚举 $j$，递归仍从 $j$ 开始，表示该数还能再用。

## 解题过程

我们可以先对数组进行排序，方便剪枝。

接下来，我们设计一个函数 $\textit{dfs}(i, s)$，表示从下标 $i$ 开始搜索，且剩余目标值为 $s$，其中 $i$ 和 $s$ 都是非负整数，当前搜索路径为 $t$，答案为 $\textit{ans}$。

在函数 $\textit{dfs}(i, s)$ 中，我们先判断 $s$ 是否为 $0$，如果是，则将当前搜索路径 $t$ 加入答案 $\textit{ans}$ 中，然后返回。如果 $s \lt \textit{candidates}[i]$，说明当前下标及后面的下标的元素都大于剩余目标值 $s$，路径不合法，直接返回。否则，我们从下标 $i$ 开始搜索，搜索的下标范围是 $j \in [i, n)$，其中 $n$ 为数组 $\textit{candidates}$ 的长度。在搜索的过程中，我们将当前下标的元素加入搜索路径 $t$，递归调用函数 $\textit{dfs}(j, s - \textit{candidates}[j])$，递归结束后，将当前下标的元素从搜索路径 $t$ 中移除。

在主函数中，我们只要调用函数 $\textit{dfs}(0, \textit{target})$，即可得到答案。

时间复杂度 $O(2^n n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{candidates}$ 的长度。由于剪枝，实际的时间复杂度要远小于 $O(2^n n)$。

相似题目：

- [40. 组合总和 II](https://github.com/doocs/leetcode/blob/main/solution/0000-0099/0040.Combination%20Sum%20II/README.md)
- [77. 组合](https://github.com/doocs/leetcode/blob/main/solution/0000-0099/0077.Combinations/README.md)
- [216. 组合总和 III](https://github.com/doocs/leetcode/blob/main/solution/0200-0299/0216.Combination%20Sum%20III/README.md)

## TypeScript 答案

```ts
function combinationSum(candidates: number[], target: number): number[][] {
    candidates.sort((a, b) => a - b);
    const ans: number[][] = [];
    const t: number[] = [];
    const dfs = (i: number, s: number) => {
        if (s === 0) {
            ans.push(t.slice());
            return;
        }
        if (s < candidates[i]) {
            return;
        }
        for (let j = i; j < candidates.length; ++j) {
            t.push(candidates[j]);
            dfs(j, s - candidates[j]);
            t.pop();
        }
    };
    dfs(0, target);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0039.Combination%20Sum/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
