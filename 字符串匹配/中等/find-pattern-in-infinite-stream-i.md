# 3023. 在无限流中寻找模式 I

字符串匹配 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/find-pattern-in-infinite-stream-i/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个二进制数组&nbsp;<code>pattern</code>&nbsp;和一个类 <code>InfiniteStream</code>&nbsp;的对象&nbsp;<code>stream</code>&nbsp;表示一个下标从 <strong>0</strong>&nbsp;开始的二进制位无限流。</p>

<p>类&nbsp;<code>InfiniteStream</code>&nbsp;包含下列函数：</p>

<ul>
    <li><code>int next()</code>：从流中读取 <strong>一个</strong>&nbsp;二进制位&nbsp;（是&nbsp;<code>0</code>&nbsp;或&nbsp;<code>1</code>）并返回。</li>
</ul>

<p>返回<em>&nbsp;<strong>第一个使得模式匹配流中读取的二进制位的 </strong>开始下标</em>。例如，如果模式是&nbsp;<code>[1, 0]</code>，第一个匹配是流中的高亮部分&nbsp;<code>[0, <strong><u>1, 0</u></strong>, 1, ...]</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入:</strong> stream = [1,1,1,0,1,1,1,...], pattern = [0,1]
<strong>输出:</strong> 3
<strong>解释:</strong> 模式 [0,1] 的第一次出现在流中高亮 [1,1,1,<strong><u>0,1</u></strong>,...]，从下标 3 开始。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入:</strong> stream = [0,0,0,0,...], pattern = [0]
<strong>输出:</strong> 0
<strong>解释:</strong> 模式 [0] 的第一次出现在流中高亮 [<strong><u>0</u></strong>,...]，从下标 0 开始。
</pre>

<p><strong class="example">示例 3：</strong></p>

<pre>
<strong>输入:</strong> stream = [1,0,1,1,0,1,1,0,1,...], pattern = [1,1,0,1]
<strong>输出:</strong> 2
<strong>解释:</strong> 模式 [1,1,0,1] 的第一次出现在流中高亮 [1,0,<strong><u>1,1,0,1</u></strong>,...]，从下标 2 开始。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= pattern.length &lt;= 100</code></li>
    <li><code>pattern</code>&nbsp;只包含&nbsp;<code>0</code>&nbsp;或&nbsp;<code>1</code>。</li>
    <li><code>stream</code> 只包含&nbsp;<code>0</code>&nbsp;或&nbsp;<code>1</code>。</li>
    <li>生成的输入使模式的开始下标在流的前&nbsp;<code>10<sup>5</sup></code>&nbsp;个二进制位中。</li>
</ul>

## 解题思路

**流式 KMP**

流只能向前读取，因此失配时应回退模式下标，保留已经读取的数据。前缀函数给出可以接续的最长前缀长度。

## 解题过程

先计算模式的前缀表，再逐位调用 next。每读一位更新已匹配长度，首次完整匹配时用当前位置减模式长度加一。

## TypeScript 答案

```ts
function findPattern(stream: { next(): number }, pattern: number[]): number {
    const pi = prefixTable(pattern);
    for (let i = 0, j = 0; ; i++) {
        const bit = stream.next();
        while (j > 0 && bit !== pattern[j]) j = pi[j - 1];
        if (bit === pattern[j]) j++;
        if (j === pattern.length) return i - j + 1;
    }
}
function prefixTable<T>(pattern: ArrayLike<T>): number[] {
    const pi = Array<number>(pattern.length).fill(0);
    for (let i = 1, j = 0; i < pattern.length; i++) {
        while (j > 0 && pattern[i] !== pattern[j]) j = pi[j - 1];
        if (pattern[i] === pattern[j]) j++;
        pi[i] = j;
    }
    return pi;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3000-3099/3023.Find%20Pattern%20in%20Infinite%20Stream%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
