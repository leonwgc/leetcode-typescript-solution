# 3008. 找出数组中的美丽下标 II

字符串匹配 · 困难　|　[力扣原题](https://leetcode.cn/problems/find-beautiful-indices-in-the-given-array-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个下标从 <strong>0</strong>&nbsp;开始的字符串&nbsp;<code>s</code>&nbsp;、字符串&nbsp;<code>a</code>&nbsp;、字符串&nbsp;<code>b</code>&nbsp;和一个整数&nbsp;<code>k</code>&nbsp;。</p>

<p>如果下标 <code>i</code>&nbsp;满足以下条件，则认为它是一个 <strong>美丽下标</strong>&nbsp;：</p>

<ul>
    <li><code>0 &lt;= i &lt;= s.length - a.length</code></li>
    <li><code>s[i..(i + a.length - 1)] == a</code></li>
    <li>存在下标&nbsp;<code>j</code>&nbsp;使得：
    <ul>
        <li><code>0 &lt;= j &lt;= s.length - b.length</code></li>
        <li><code>s[j..(j + b.length - 1)] == b</code></li>
        <li><code>|j - i| &lt;= k</code></li>
    </ul>
    </li>
</ul>

<p>以数组形式按<strong>&nbsp;从小到大排序&nbsp;</strong>返回美丽下标。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "isawsquirrelnearmysquirrelhouseohmy", a = "my", b = "squirrel", k = 15
<strong>输出：</strong>[16,33]
<strong>解释：</strong>存在 2 个美丽下标：[16,33]。
- 下标 16 是美丽下标，因为 s[16..17] == "my" ，且存在下标 4 ，满足 s[4..11] == "squirrel" 且 |16 - 4| &lt;= 15 。
- 下标 33 是美丽下标，因为 s[33..34] == "my" ，且存在下标 18 ，满足 s[18..25] == "squirrel" 且 |33 - 18| &lt;= 15 。
因此返回 [16,33] 作为结果。</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<b>输入：</b>s = "abcd", a = "a", b = "a", k = 4
<b>输出：</b>[0]
<strong>解释：</strong>存在 1 个美丽下标：[0]。
- 下标 0 是美丽下标，因为 s[0..0] == "a" ，且存在下标 0 ，满足 s[0..0] == "a" 且 |0 - 0| &lt;= 4 。
因此返回 [0] 作为结果。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= s.length &lt;= 5 * 10<sup>5</sup></code></li>
    <li><code>1 &lt;= a.length, b.length &lt;= 5 * 10<sup>5</sup></code></li>
    <li><code>s</code>、<code>a</code>、和&nbsp;<code>b</code>&nbsp;只包含小写英文字母。</li>
</ul>

## 解题思路

**KMP 与双指针**

先找出模式 a 和 b 的全部出现位置。两个有序位置列表可以用单调前进的指针检查距离条件。

## 解题过程

对每个 a 的起点 i，跳过所有小于 i−k 的 b 起点。如果第一个剩余位置不大于 i+k，就保留 i。

## TypeScript 答案

```ts
function beautifulIndices(s: string, a: string, b: string, k: number): number[] {
    const left = occurrences(s, a),
        right = occurrences(s, b),
        answer: number[] = [];
    let j = 0;
    for (const i of left) {
        while (j < right.length && right[j] < i - k) j++;
        if (j < right.length && right[j] <= i + k) answer.push(i);
    }
    return answer;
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
function occurrences(s: string, pattern: string): number[] {
    const pi = prefixTable(pattern),
        found: number[] = [];
    for (let i = 0, j = 0; i < s.length; i++) {
        while (j > 0 && s[i] !== pattern[j]) j = pi[j - 1];
        if (s[i] === pattern[j]) j++;
        if (j === pattern.length) {
            found.push(i - j + 1);
            j = pi[j - 1];
        }
    }
    return found;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3000-3099/3008.Find%20Beautiful%20Indices%20in%20the%20Given%20Array%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
