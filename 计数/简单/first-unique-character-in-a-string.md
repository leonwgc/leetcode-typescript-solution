# 387. 字符串中的第一个唯一字符

计数 · 简单　|　[力扣原题](https://leetcode.cn/problems/first-unique-character-in-a-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个字符串&nbsp;<code>s</code>&nbsp;，找到 <em>它的第一个不重复的字符，并返回它的索引</em> 。如果不存在，则返回 <code>-1</code>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:</strong> s = "leetcode"
<strong>输出:</strong> 0
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> s = "loveleetcode"
<strong>输出:</strong> 2
</pre>

<p><strong>示例 3:</strong></p>

<pre>
<strong>输入:</strong> s = "aabb"
<strong>输出:</strong> -1
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 10<sup>5</sup></code></li>
    <li><code>s</code>&nbsp;只包含小写字母</li>
</ul>

## 解题思路

**计数**

第一个只出现一次的字符下标。一次扫描无法同时知道后面是否还会出现。

先计数，再从左找频次为 $1$ 的位置；没有则 $-1$。两遍线性，空间为字母表大小。

## 解题过程

我们用一个哈希表或者一个长度为 $26$ 的数组 $\textit{cnt}$ 来存储每个字符出现的次数，然后从头开始遍历每个字符 $s[i]$，如果 $\textit{cnt}[s[i]]$ 为 $1$，则返回 $i$。

遍历结束后，如果没有找到符合条件的字符，返回 $-1$。

时间复杂度 $O(n)$，空间复杂度 $O(|\Sigma|)$。其中 $n$ 是字符串的长度，而 $\Sigma$ 是字符集，本题中字符集为小写字母，所以 $|\Sigma|=26$。

## TypeScript 答案

```ts
function firstUniqChar(s: string): number {
    const cnt = new Map<string, number>();
    for (const c of s) {
        cnt.set(c, (cnt.get(c) || 0) + 1);
    }
    for (let i = 0; i < s.length; ++i) {
        if (cnt.get(s[i]) === 1) {
            return i;
        }
    }
    return -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0387.First%20Unique%20Character%20in%20a%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
