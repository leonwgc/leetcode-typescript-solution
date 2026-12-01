# 1122. 数组的相对排序

计数排序 · 简单　|　[力扣原题](https://leetcode.cn/problems/relative-sort-array/)　|　[返回本类目录](../README.md)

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

**计数排序**

方法一的比较排序为 $O(n \log n)$。值域不大时，先统计 $\textit{arr1}$ 频次，再按 $\textit{arr2}$ 顺序依次输出，最后按值扫描剩余元素，可在线性时间内完成。

## 解题过程

我们可以使用计数排序的思想，首先统计数组 $\textit{arr1}$ 中每个元素的出现次数，然后按照数组 $\textit{arr2}$ 中的顺序，将 $\textit{arr1}$ 中的元素按照出现次数放入答案数组 $\textit{ans}$ 中。最后，我们遍历 $\textit{arr1}$ 中的所有元素，将未在 $\textit{arr2}$ 中出现的元素按照升序放入答案数组 $\textit{ans}$ 的末尾。

时间复杂度 $O(n + m)$，空间复杂度 $O(n)$。其中 $n$ 和 $m$ 分别是数组 $\textit{arr1}$ 和 $\textit{arr2}$ 的长度。

## TypeScript 答案

```ts
function relativeSortArray(arr1: number[], arr2: number[]): number[] {
    const cnt = Array(1001).fill(0);
    let mi = Number.POSITIVE_INFINITY;
    let mx = Number.NEGATIVE_INFINITY;

    for (const x of arr1) {
        cnt[x]++;
        mi = Math.min(mi, x);
        mx = Math.max(mx, x);
    }

    const ans: number[] = [];
    for (const x of arr2) {
        while (cnt[x]) {
            cnt[x]--;
            ans.push(x);
        }
    }

    for (let i = mi; i <= mx; i++) {
        while (cnt[i]) {
            cnt[i]--;
            ans.push(i);
        }
    }

    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1100-1199/1122.Relative%20Sort%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
