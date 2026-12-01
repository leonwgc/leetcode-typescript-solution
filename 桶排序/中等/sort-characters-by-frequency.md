# 451. 根据字符出现频率排序

桶排序 · 中等　|　[力扣原题](https://leetcode.cn/problems/sort-characters-by-frequency/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个字符串 <code>s</code> ，根据字符出现的 <strong>频率</strong> 对其进行 <strong>降序排序</strong> 。一个字符出现的 <strong>频率</strong> 是它出现在字符串中的次数。</p>

<p>返回 <em>已排序的字符串&nbsp;</em>。如果有多个答案，返回其中任何一个。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<pre>
<strong>输入: </strong>s = "tree"
<strong>输出: </strong>"eert"
<strong>解释: </strong>'e'出现两次，'r'和't'都只出现一次。
因此'e'必须出现在'r'和't'之前。此外，"eetr"也是一个有效的答案。
</pre>

<p><strong class="example">示例 2:</strong></p>

<pre>
<strong>输入: </strong>s = "cccaaa"
<strong>输出: </strong>"cccaaa"
<strong>解释: </strong>'c'和'a'都出现三次。此外，"aaaccc"也是有效的答案。
注意"cacaca"是不正确的，因为相同的字母必须放在一起。
</pre>

<p><strong class="example">示例 3:</strong></p>

<pre>
<strong>输入: </strong>s = "Aabb"
<strong>输出: </strong>"bbAa"
<strong>解释: </strong>此外，"bbaA"也是一个有效的答案，但"Aabb"是不正确的。
注意'A'和'a'被认为是两种不同的字符。
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 5 * 10<sup>5</sup></code></li>
    <li><code>s</code>&nbsp;由大小写英文字母和数字组成</li>
</ul>

## 解题思路

**哈希表 + 排序**

按出现次数降序重排字符，相同次数的相对次序任意。计数后若用桶按次数收集，需要次数上界；字符种类很少，直接排序键值对即可。

哈希表统计频次，按次数降序排序，再把字符重复 $v$ 次拼接。

排序对象是不同字符而不是整个串，复杂度随字符集而非 $n\log n$ 的全串排序。

## 解题过程

我们用哈希表 $\textit{cnt}$ 统计字符串 $s$ 中每个字符出现的次数，然后将 $\textit{cnt}$ 中的键值对按照出现次数降序排序，最后按照排序后的顺序拼接字符串即可。

时间复杂度 $O(n + k \log k)$，空间复杂度 $O(n + k)$。其中 $n$ 为字符串 $s$ 的长度，而 $k$ 为不同字符的个数。

## TypeScript 答案

```ts
function frequencySort(s: string): string {
    const cnt: Map<string, number> = new Map();
    for (const c of s) {
        cnt.set(c, (cnt.get(c) || 0) + 1);
    }
    const cs = Array.from(cnt.keys()).sort((a, b) => cnt.get(b)! - cnt.get(a)!);
    const ans: string[] = [];
    for (const c of cs) {
        ans.push(c.repeat(cnt.get(c)!));
    }
    return ans.join('');
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0451.Sort%20Characters%20By%20Frequency/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
