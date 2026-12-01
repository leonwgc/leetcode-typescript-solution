# 2589. 完成所有任务的最少时间

贪心 · 困难　|　[力扣原题](https://leetcode.cn/problems/minimum-time-to-complete-all-tasks/)　|　[返回本类目录](../README.md)

## 题目

<p>你有一台电脑，它可以 <strong>同时</strong>&nbsp;运行无数个任务。给你一个二维整数数组&nbsp;<code>tasks</code>&nbsp;，其中&nbsp;<code>tasks[i] = [start<sub>i</sub>, end<sub>i</sub>, duration<sub>i</sub>]</code>&nbsp;表示第&nbsp;<code>i</code>&nbsp;个任务需要在 <strong>闭区间</strong>&nbsp;时间段&nbsp;<code>[start<sub>i</sub>, end<sub>i</sub>]</code>&nbsp;内运行&nbsp;<code>duration<sub>i</sub></code>&nbsp;个整数时间点（但不需要连续）。</p>

<p>当电脑需要运行任务时，你可以打开电脑，如果空闲时，你可以将电脑关闭。</p>

<p>请你返回完成所有任务的情况下，电脑最少需要运行多少秒。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>tasks = [[2,3,1],[4,5,1],[1,5,2]]
<b>输出：</b>2
<b>解释：</b>
- 第一个任务在闭区间 [2, 2] 运行。
- 第二个任务在闭区间 [5, 5] 运行。
- 第三个任务在闭区间 [2, 2] 和 [5, 5] 运行。
电脑总共运行 2 个整数时间点。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>tasks = [[1,3,2],[2,5,3],[5,6,2]]
<b>输出：</b>4
<b>解释：</b>
- 第一个任务在闭区间 [2, 3] 运行
- 第二个任务在闭区间 [2, 3] 和 [5, 5] 运行。
- 第三个任务在闭区间 [5, 6] 运行。
电脑总共运行 4 个整数时间点。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= tasks.length &lt;= 2000</code></li>
    <li><code>tasks[i].length == 3</code></li>
    <li><code>1 &lt;= start<sub>i</sub>, end<sub>i</sub> &lt;= 2000</code></li>
    <li><code>1 &lt;= duration<sub>i</sub> &lt;= end<sub>i</sub> - start<sub>i</sub> + 1 </code></li>
</ul>

## 解题思路

**贪心 + 排序**

每个任务须在闭区间内占用 $\textit{duration}$ 个整点，电脑同时只跑一个任务，求最少开机时长。时间轴只有 $2000$，但任务组合很多。

按结束时间排序后，尽量占用区间最右端尚未使用的时刻，这些点更可能被后续更晚结束的任务共享。先扣除区间内已占用的点，再从右往左补足差额。

## 解题过程

我们观察发现，题目相当于在每一个区间 $[\textit{start},..,\textit{end}]$ 中，选择 $\textit{duration}$ 个整数时间点，使得总共选择的整数时间点最少。

因此，我们可以先对 $\textit{tasks}$ 按照结束时间 $\textit{end}$ 从小到大排序。然后贪心地进行选择，对于每一个任务，我们从结束时间 $\textit{end}$ 开始，从后往前选择尽可能靠后的点，这样这些点更有可能被后面的任务重复利用。

我们在实现上，可以用一个长度为 $2010$ 的数组 $\textit{vis}$ 记录每个时间点是否被选择过。然后对于每一个任务，我们先统计 $[\textit{start},..,\textit{end}]$ 区间内已经被选择过的点的个数 $\textit{cnt}$，然后从后往前选择 $\textit{duration} - \textit{cnt}$ 个点，同时记录选择的点的个数 $\textit{ans}$ 以及更新 $\textit{vis}$ 数组。

最后，我们返回 $\textit{ans}$ 即可。

时间复杂度 $O(n \log n + nm)$，空间复杂度 $O(m)$。其中 $n$ 和 $m$ 分别为 $\textit{tasks}$ 的长度和 $\textit{vis}$ 数组的长度。本题中 $m = 2010$。

## TypeScript 答案

```ts
function findMinimumTime(tasks: number[][]): number {
    tasks.sort((a, b) => a[1] - b[1]);
    const vis: number[] = Array(2010).fill(0);
    let ans = 0;
    for (let [start, end, duration] of tasks) {
        for (let i = start; i <= end; ++i) {
            duration -= vis[i];
        }
        for (let i = end; i >= start && duration > 0; --i) {
            if (vis[i] === 0) {
                --duration;
                ans += vis[i] = 1;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2500-2599/2589.Minimum%20Time%20to%20Complete%20All%20Tasks/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
