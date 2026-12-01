# 1122. 数组的相对排序

排序 · 简单　|　[力扣原题](https://leetcode.cn/problems/relative-sort-array/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个数组，<code>arr1</code> 和&nbsp;<code>arr2</code>，<code>arr2</code>&nbsp;中的元素各不相同，<code>arr2</code> 中的每个元素都出现在&nbsp;<code>arr1</code>&nbsp;中。</p>

<p>对 <code>arr1</code>&nbsp;中的元素进行排序，使 <code>arr1</code> 中项的相对顺序和&nbsp;<code>arr2</code>&nbsp;中的相对顺序相同。未在&nbsp;<code>arr2</code>&nbsp;中出现过的元素需要按照升序放在&nbsp;<code>arr1</code>&nbsp;的末尾。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr1 = [2,3,1,3,2,4,6,7,9,2,19], arr2 = [2,1,4,3,9,6]
<strong>输出：</strong>[2,2,2,1,4,3,3,9,6,7,19]
</pre>

<p><strong>示例 &nbsp;2:</strong></p>

<pre>
<strong>输入：</strong>arr1 = [28,6,22,8,44,17], arr2 = [22,28,8,6]
<strong>输出：</strong>[22,28,8,6,17,44]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= arr1.length, arr2.length &lt;= 1000</code></li>
    <li><code>0 &lt;= arr1[i], arr2[i] &lt;= 1000</code></li>
    <li><code>arr2</code>&nbsp;中的元素&nbsp;<code>arr2[i]</code>&nbsp;&nbsp;<strong>各不相同</strong>&nbsp;</li>
    <li><code>arr2</code> 中的每个元素&nbsp;<code>arr2[i]</code>&nbsp;都出现在&nbsp;<code>arr1</code>&nbsp;中</li>
</ul>

## 解题思路

**自定义排序**

排序关键字由 $\textit{arr2}$ 中的相对次序决定，未出现的元素再按自身大小排在后面。哈希表记下 $\textit{arr2}$ 的下标，自定义比较键为「在表中则用下标，否则用 $1000+x$」，一次排序即可同时处理两类元素。 $\textit{arr2}$ 中的值互不相同，下标作为次序是稳定的。

## 解题过程

我们先用哈希表 $\textit{pos}$ 记录数组 $\textit{arr2}$ 中每个元素的位置。然后，我们将数组 $\textit{arr1}$ 中的每个元素映射成一个二元组 $(\textit{pos}.\textit{get}(x, 1000 + x), x)$，并对二元组进行排序。最后我们取出所有二元组的第二个元素并返回即可。

时间复杂度 $O(n \log n + m)$，空间复杂度 $O(n + m)$。其中 $n$ 和 $m$ 分别是数组 $\textit{arr1}$ 和 $\textit{arr2}$ 的长度。

## TypeScript 答案

```ts
function relativeSortArray(arr1: number[], arr2: number[]): number[] {
    const pos: Map<number, number> = new Map();
    for (let i = 0; i < arr2.length; ++i) {
        pos.set(arr2[i], i);
    }
    const arr: number[][] = [];
    for (const x of arr1) {
        const j = pos.get(x) ?? arr2.length;
        arr.push([j, x]);
    }
    arr.sort((a, b) => a[0] - b[0] || a[1] - b[1]);
    return arr.map(a => a[1]);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1100-1199/1122.Relative%20Sort%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
