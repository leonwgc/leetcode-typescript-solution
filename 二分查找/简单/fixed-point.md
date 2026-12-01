# 1064. 不动点

二分查找 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/fixed-point/)　|　[返回本类目录](../README.md)

## 题目

<p>给定已经按 <strong>升序</strong> 排列、由不同整数组成的数组 <code>arr</code>，返回满足 <code>arr[i] == i</code> 的最小索引 <code>i</code>。如果不存在这样的 <code>i</code>，返回 <code>-1</code>。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr = [-10,-5,0,3,7]
<strong>输出：</strong>3
<strong>解释：</strong>对于给定的数组，<code>arr[0] = -10，arr[1] = -5，arr[2] = 0，arr[3] = 3</code>，因此输出为 3 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>arr = [0,2,5,8,17]
<strong>输出：</strong>0
<strong>解释：</strong><code>arr[0] = 0</code>，因此输出为 0 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>arr = [-10,-5,3,4,7,9]
<strong>输出：</strong>-1
<strong>解释：</strong>不存在这样的 i 满足 <code>arr[i] = i</code>，因此输出为 -1 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= arr.length < 10<sup>4</sup></code></li>
    <li><code>-10<sup>9</sup> <= arr[i] <= 10<sup>9</sup></code></li>
</ul>

<p> </p>

<p><strong>进阶：</strong>时间复杂度为 <code>O(n)</code> 的解决方案很直观也很简单。你可以设计更优的解决方案吗？</p>

## 解题思路

**二分查找**

线性扫描找 $\textit{arr}[i]=i$ 的最小下标即可，进阶希望 $O(\log n)$。数组严格递增，故 $\textit{arr}[i]-i$ 单调不降，第一个非负处即最小不动点候选。

若 $\textit{arr}[\textit{mid}]\ge \textit{mid}$，答案不会在右侧；否则只可能在 $\textit{mid}$ 之后。

二分到左端后检查是否真的相等，否则返回 $-1$。

## 解题过程

题目给定的数组是按升序排列的，因此我们可以使用二分查找的方法找出最小的满足 $\textit{arr}[i]$ 等于 $i$ 的下标 $i$。

我们定义二分查找的左边界 $\textit{left}=0$，右边界 $\textit{right}=n-1$。每一次，我们找到当前的中间位置 $\textit{mid}$，如果中间位置满足 $\textit{arr}[\textit{mid}] \geq \textit{mid}$，那么我们就确定了最小的不动点 🔒 的位置一定不会出现在下标大于 $\textit{mid}$ 的位置，因此我们令 $\textit{right}=\textit{mid}$；如果中间位置满足 $\textit{arr}[\textit{mid}] \lt \textit{mid}$，那么最小的不动点 🔒 一定出现在下标大于 $\textit{mid}$ 的位置，因此我们令 $\textit{left}=\textit{mid}+1$。

最后，如果我们没有找到最小的不动点 🔒，那么我们返回 $-1$。

时间复杂度 $O(\log n)$，空间复杂度 $O(1)$。其中 $n$ 是数组的长度。

## TypeScript 答案

```ts
function fixedPoint(arr: number[]): number {
    let left = 0;
    let right = arr.length - 1;
    while (left < right) {
        const mid = (left + right) >> 1;
        if (arr[mid] >= mid) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return arr[left] === left ? left : -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1064.Fixed%20Point/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
