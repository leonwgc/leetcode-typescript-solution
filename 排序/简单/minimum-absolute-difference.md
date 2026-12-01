# 1200. 最小绝对差

排序 · 简单　|　[力扣原题](https://leetcode.cn/problems/minimum-absolute-difference/)　|　[返回本类目录](../README.md)

## 题目

<p>给你个整数数组&nbsp;<code>arr</code>，其中每个元素都 <strong>不相同</strong>。</p>

<p>请你找到所有具有最小绝对差的元素对，并且按升序的顺序返回。</p>

<p>每对元素对 <code>[a,b</code>] 如下：</p>

<ul>
    <li><code>a ,&nbsp;b</code>&nbsp;均为数组&nbsp;<code>arr</code>&nbsp;中的元素</li>
    <li><code>a &lt; b</code></li>
    <li><code>b - a</code>&nbsp;等于 <code>arr</code> 中任意两个元素的最小绝对差</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr = [4,2,1,3]
<strong>输出：</strong>[[1,2],[2,3],[3,4]]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>arr = [1,3,6,10,15]
<strong>输出：</strong>[[1,3]]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>arr = [3,8,-10,23,19,-4,-14,27]
<strong>输出：</strong>[[-14,-10],[19,23],[23,27]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= arr.length &lt;= 10^5</code></li>
    <li><code>-10^6 &lt;= arr[i] &lt;= 10^6</code></li>
</ul>

## 解题思路

**排序**

若枚举全部数对计算绝对差，时间复杂度为 $O(n^2)$。 $n \le 10^5$ 时不可行。

注意到排序后任意两数之差不小于它们之间相邻对的差，因此全局最小绝对差只可能出现在相邻元素上。

为此先将 $\textit{arr}$ 排序，一遍扫描相邻差得到最小值 $mi$，再收集所有差恰为 $mi$ 的相邻对。排序决定了候选集合，两次线性扫描分别求极值与收集答案。

## 解题过程

根据题目描述，我们需要找出数组 $\textit{arr}$ 中任意两个元素的最小绝对差，因此我们可以先对数组 $\textit{arr}$ 排序，随后遍历相邻元素，得到最小绝对差 $mi$。

最后我们再遍历相邻元素，找出所有最小绝对差等于 $mi$ 的元素对。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 是数组 $\textit{arr}$ 的长度。

## TypeScript 答案

```ts
function minimumAbsDifference(arr: number[]): number[][] {
    arr.sort((a, b) => a - b);
    let mi = 1 << 30;
    const n = arr.length;
    for (let i = 0; i < n - 1; ++i) {
        mi = Math.min(mi, arr[i + 1] - arr[i]);
    }
    const ans: number[][] = [];
    for (let i = 0; i < n - 1; ++i) {
        if (arr[i + 1] - arr[i] === mi) {
            ans.push([arr[i], arr[i + 1]]);
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1200.Minimum%20Absolute%20Difference/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
