# 845. 数组中的最长山脉

枚举 · 中等　|　[力扣原题](https://leetcode.cn/problems/longest-mountain-in-array/)　|　[返回本类目录](../README.md)

## 题目

<p>把符合下列属性的数组 <code>arr</code> 称为 <strong>山脉数组</strong> ：</p>

<ul>
    <li><code>arr.length &gt;= 3</code></li>
    <li>存在下标 <code>i</code>（<code>0 &lt; i &lt; arr.length - 1</code>），满足
    <ul>
        <li><code>arr[0] &lt; arr[1] &lt; ... &lt; arr[i - 1] &lt; arr[i]</code></li>
        <li><code>arr[i] &gt; arr[i + 1] &gt; ... &gt; arr[arr.length - 1]</code></li>
    </ul>
    </li>
</ul>

<p>给出一个整数数组 <code>arr</code>，返回最长山脉子数组的长度。如果不存在山脉子数组，返回 <code>0</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr = [2,1,4,7,3,2,5]
<strong>输出：</strong>5
<strong>解释：</strong>最长的山脉子数组是 [1,4,7,3,2]，长度为 5。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>arr = [2,2,2]
<strong>输出：</strong>0
<strong>解释：</strong>不存在山脉子数组。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= arr.length &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= arr[i] &lt;= 10<sup>4</sup></code></li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong></p>

<ul>
    <li>你可以仅用一趟扫描解决此问题吗？</li>
    <li>你可以用 <code>O(1)</code> 空间解决此问题吗？</li>
</ul>

## 解题思路

**预处理 + 枚举**

山形子数组先严格上升再严格下降，长度至少为 $3$。 $n\le 10^4$，枚举峰并分别向两侧扩展可行，但会重复走同一段坡。

预处理 $f[i]$ 为以 $i$ 结尾的最长上升长度， $g[i]$ 为以 $i$ 开头的最长下降长度。仅当两侧都大于 $1$ 时， $f[i]+g[i]-1$ 才是一座山。

## 解题过程

我们定义两个数组 $f$ 和 $g$，其中 $f[i]$ 表示以 $\textit{arr}[i]$ 结尾的最长上升子序列的长度，而 $g[i]$ 表示以 $\textit{arr}[i]$ 开头的最长下降子序列的长度。那么对于每个下标 $i$，如果 $f[i] \gt 1$ 且 $g[i] \gt 1$，那么以 $\textit{arr}[i]$ 为山顶的山脉的长度为 $f[i] + g[i] - 1$，我们只需要枚举所有的 $i$，找出最大的那个值即可。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{arr}$ 的长度。

## TypeScript 答案

```ts
function longestMountain(arr: number[]): number {
    const n = arr.length;
    const f: number[] = Array(n).fill(1);
    const g: number[] = Array(n).fill(1);
    for (let i = 1; i < n; ++i) {
        if (arr[i] > arr[i - 1]) {
            f[i] = f[i - 1] + 1;
        }
    }
    let ans = 0;
    for (let i = n - 2; i >= 0; --i) {
        if (arr[i] > arr[i + 1]) {
            g[i] = g[i + 1] + 1;
            if (f[i] > 1) {
                ans = Math.max(ans, f[i] + g[i] - 1);
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0845.Longest%20Mountain%20in%20Array/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
