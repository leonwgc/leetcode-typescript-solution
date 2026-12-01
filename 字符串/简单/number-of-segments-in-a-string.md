# 434. 字符串中的单词数

字符串 · 简单　|　[力扣原题](https://leetcode.cn/problems/number-of-segments-in-a-string/)　|　[返回本类目录](../README.md)

## 题目

<p>统计字符串中的单词个数，这里的单词指的是连续的不是空格的字符。</p>

<p>请注意，你可以假定字符串里不包括任何不可打印的字符。</p>

<p><strong>示例:</strong></p>

<pre><strong>输入:</strong> &quot;Hello, my name is John&quot;
<strong>输出:</strong> 5
<strong>解释: </strong>这里的单词是指连续的不是空格的字符，所以 &quot;Hello,&quot; 算作 1 个单词。
</pre>

## 解题思路

**字符串分割**

段由空格分隔。手写扫描要处理首尾与连续空格； $\texttt{split}$ 默认按空白切开并丢掉空段，直接得到段数。

语言库一次遍历即可，适合作为第一解。

## 解题过程

我们将字符串 $s$ 按照空格进行分割，然后统计不为空的单词个数。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为字符串 $s$ 的长度。

## TypeScript 答案

```ts
function countSegments(s: string): number {
    return s.split(/\s+/).filter(Boolean).length;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0434.Number%20of%20Segments%20in%20a%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
