# 78. 子集

回溯 · 中等　|　[力扣原题](https://leetcode.cn/problems/subsets/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组&nbsp;<code>nums</code> ，数组中的元素 <strong>互不相同</strong> 。返回该数组所有可能的<span data-keyword="subset">子集</span>（幂集）。</p>

<p>解集 <strong>不能</strong> 包含重复的子集。你可以按 <strong>任意顺序</strong> 返回解集。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3]
<strong>输出：</strong>[[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [0]
<strong>输出：</strong>[[],[0]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10</code></li>
    <li><code>-10 &lt;= nums[i] &lt;= 10</code></li>
    <li><code>nums</code> 中的所有元素 <strong>互不相同</strong></li>
</ul>

## 解题思路

**DFS(回溯)**

每个元素只有选与不选两种可能，子集共 $2^n$ 个。 $n \le 10$，全部列出即可。

递归可以按元素下标展开这棵决策树：从下标 $i$ 出发，先不选 $\textit{nums}[i]$，再选中并回溯弹出。当 $i = n$ 时将当前路径拷入答案。题目保证元素互不相同，因此不会产生重复子集。

## 解题过程

我们设计一个函数 $\textit{dfs}(i)$，表示从数组的第 $i$ 个元素开始搜索所有子集。函数 $\textit{dfs}(i)$ 的执行逻辑如下：

- 如果 $i=n$，表示当前已经搜索结束，将当前得到的子集 $t$ 加入答案数组 $\textit{ans}$ 中，然后返回；
- 否则，我们可以选择不选择当前元素，直接执行 $\textit{dfs}(i+1)$；也可以选择当前元素，即把当前元素 $\textit{nums}[i]$ 加入子集 $t$，然后执行 $\textit{dfs}(i+1)$，注意要在执行 $\textit{dfs}(i+1)$ 以后再将 $\textit{nums}[i]$ 从子集 $t$ 中移除（回溯）。

在主函数中，我们调用 $\textit{dfs}(0)$，即从数组的第一个元素开始搜索所有子集。最后返回答案数组 $\textit{ans}$ 即可。

时间复杂度 $O(n 2^n)$，空间复杂度 $O(n)$。其中 $n$ 为数组的长度。一共有 $2^n$ 个子集，每个子集需要 $O(n)$ 的时间来构造。

## TypeScript 答案

```ts
function subsets(nums: number[]): number[][] {
    const ans: number[][] = [];
    const t: number[] = [];
    const dfs = (i: number) => {
        if (i === nums.length) {
            ans.push(t.slice());
            return;
        }
        dfs(i + 1);
        t.push(nums[i]);
        dfs(i + 1);
        t.pop();
    };
    dfs(0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0078.Subsets/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
