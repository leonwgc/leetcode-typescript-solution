# 1533. 找到最大整数的索引

交互 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/find-the-index-of-the-large-integer/)　|　[返回本类目录](../README.md)

## 题目

<p>我们有这样一个整数数组&nbsp;<code>arr</code>&nbsp;，除了一个最大的整数外，其他所有整数都相等。你不能直接访问该数组，你需要通过&nbsp;<strong>API</strong> <code>ArrayReader</code>&nbsp;来间接访问，这个 API&nbsp;有以下成员函数：</p>

<ul>
    <li><code>int compareSub(int l, int r, int x, int y)</code>：其中&nbsp;<code>0 &lt;= l, r, x, y &lt;&nbsp;ArrayReader.length()</code>，&nbsp;<code>l &lt;= r</code>&nbsp;且&nbsp;<code>x &lt;= y</code>。这个函数比较子数组&nbsp;<code>arr[l..r]</code>&nbsp;与子数组&nbsp;<code>arr[x..y]</code>&nbsp;的和。该函数返回：
    <ul>
        <li><strong>1</strong>&nbsp;若&nbsp;<code>arr[l]+arr[l+1]+...+arr[r] &gt; arr[x]+arr[x+1]+...+arr[y]</code>&nbsp;。</li>
        <li><strong>0</strong>&nbsp;若&nbsp;<code>arr[l]+arr[l+1]+...+arr[r] == arr[x]+arr[x+1]+...+arr[y]</code>&nbsp;。</li>
        <li><strong>-1</strong>&nbsp;若&nbsp;<code>arr[l]+arr[l+1]+...+arr[r] &lt; arr[x]+arr[x+1]+...+arr[y]</code>&nbsp;。</li>
    </ul>
    </li>
    <li><code>int length()</code>：返回数组的长度。</li>

</ul>

<p>你最多可以调用函数&nbsp;<code>compareSub()</code>&nbsp;<strong>20 次</strong>。你可以认为这两个函数的时间复杂度都为&nbsp;<code>O(1)</code>&nbsp;。</p>

<p>返回<em>&nbsp;<code>arr</code>&nbsp;中最大整数的索引。</em></p>

<ul>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:</strong> arr = [7,7,7,7,10,7,7,7]
<strong>输出:</strong> 4
<strong>解释:</strong> API 的调用如下：
reader.compareSub(0, 0, 1, 1) // 返回 0。比较子数组 (0, 0) 与子数组 (1, 1) （即比较 arr[0] 和 arr[1]）。
因此我们知道 arr[0] 和 arr[1] 不包含最大元素。
reader.compareSub(2, 2, 3, 3) // 返回 0。我们可以排除 arr[2] 和 arr[3]。
reader.compareSub(4, 4, 5, 5) // 返回 1。因此，可以确定 arr[4] 是数组中最大的元素。
注意，我们只调用了 3 次 compareSub，所以这个答案是有效的。
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> nums = [6,6,12]
<strong>输出:</strong> 2
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>2 &lt;= arr.length&nbsp;&lt;= 5 * 10<sup>5</sup></code></li>
    <li><code>1 &lt;= arr[i] &lt;= 100</code></li>
    <li><code>arr</code>&nbsp;中除一个最大元素外，其余所有元素都相等。</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶</strong></p>

<ul>
    <li>如果&nbsp;<code>arr</code>&nbsp;中有两个整数比其他数大呢？</li>
    <li>如果有一个数比其他数大，另一个数比其他数小呢？</li>
</ul>

## 解题思路

**二分比较区间和**

仅有一个元素较大。比较两个等长区间时，较重的一边必含目标；奇数长度可把中点单独留下。

## 解题过程

每轮取前后两个等长区间交给 compareSub。平局说明中点就是目标，否则继续在较重的一边查找。

## TypeScript 答案

```ts
function getIndex(reader: {
    length(): number;
    compareSub(l: number, r: number, x: number, y: number): number;
}): number {
    let l = 0,
        r = reader.length() - 1;
    while (l < r) {
        const half = Math.floor((r - l + 1) / 2),
            leftEnd = l + half - 1,
            rightStart = r - half + 1;
        const cmp = reader.compareSub(l, leftEnd, rightStart, r);
        if (cmp === 0) return leftEnd + 1;
        if (cmp > 0) r = leftEnd;
        else l = rightStart;
    }
    return l;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1533.Find%20the%20Index%20of%20the%20Large%20Integer/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
