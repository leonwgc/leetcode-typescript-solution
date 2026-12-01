# 44. 通配符匹配

字符串 · 困难　|　[力扣原题](https://leetcode.cn/problems/wildcard-matching/)　|　[返回本类目录](../README.md)

## 题目

<div class="title__3Vvk">给你一个输入字符串 (<code>s</code>) 和一个字符模式 (<code>p</code>) ，请你实现一个支持 <code>'?'</code> 和 <code>'*'</code> 匹配规则的通配符匹配：</div>

<ul>
    <li class="title__3Vvk"><code>'?'</code> 可以匹配任何单个字符。</li>
    <li class="title__3Vvk"><code>'*'</code> 可以匹配任意字符序列（包括空字符序列）。</li>
</ul>

<div class="original__bRMd">
<div>
<p>判定匹配成功的充要条件是：字符模式必须能够 <strong>完全匹配</strong> 输入字符串（而不是部分匹配）。</p>
</div>
</div>
&nbsp;

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "aa", p = "a"
<strong>输出：</strong>false
<strong>解释：</strong>"a" 无法匹配 "aa" 整个字符串。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>s = "aa", p = "*"
<strong>输出：</strong>true
<strong>解释：</strong>'*' 可以匹配任意字符串。
</pre>

<p><strong class="example">示例 3：</strong></p>

<pre>
<strong>输入：</strong>s = "cb", p = "?a"
<strong>输出：</strong>false
<strong>解释：</strong>'?' 可以匹配 'c', 但第二个 'a' 无法匹配 'b'。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= s.length, p.length &lt;= 2000</code></li>
    <li><code>s</code> 仅由小写英文字母组成</li>
    <li><code>p</code> 仅由小写英文字母、<code>'?'</code> 或 <code>'*'</code> 组成</li>
</ul>

## 解题思路

**记忆化搜索**

按字符递归匹配是自然的：普通字符与 `?` 一对一消耗，`*` 可以对应空串、一个字符或多个字符。若不记忆化，`*` 会在同一位置反复分叉。 $|s|, |p| \le 2000$，朴素递归容易超时。

同一对下标 $(i, j)$ 会被反复询问，而能否匹配只取决于「 $s$ 从 $i$ 起、 $p$ 从 $j$ 起」这一对后缀。子问题大量重叠。

因此用 $\textit{dfs}(i, j)$ 表示该后缀对是否匹配，并将结果记下。`*` 的三种走法（吞一个字符、同时推进、跳过 `*`）以及普通字符的一对一推进，都是这个状态上的转移。记忆化将搜索压成 $O(mn)$。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, j)$，表示从字符串 $s$ 的第 $i$ 个字符开始和字符串 $p$ 的第 $j$ 个字符开始是否匹配。那么答案就是 $\textit{dfs}(0, 0)$。

函数 $\textit{dfs}(i, j)$ 的执行过程如下：

- 如果 $i \geq \textit{len}(s)$，那么只有当 $j \geq \textit{len}(p)$ 或者 $p[j] = '*'$ 且 $\textit{dfs}(i, j + 1)$ 为真时， $\textit{dfs}(i, j)$ 才为真。
- 如果 $j \geq \textit{len}(p)$，那么 $\textit{dfs}(i, j)$ 为假。
- 如果 $p[j] = '*'$，那么 $\textit{dfs}(i, j)$ 为真当且仅当 $\textit{dfs}(i + 1, j)$ 或 $\textit{dfs}(i + 1, j + 1)$ 或 $\textit{dfs}(i, j + 1)$ 中有一个为真。
- 否则 $\textit{dfs}(i, j)$ 为真当且仅当 $p[j] = '?'$ 或 $s[i] = p[j]$ 且 $\textit{dfs}(i + 1, j + 1)$ 为真。

为了避免重复计算，我们使用记忆化搜索的方法，将 $\textit{dfs}(i, j)$ 的结果存储在一个哈希表中。

时间复杂度 $O(mn)$，空间复杂度 $O(mn)$。其中 $m$ 和 $n$ 分别是字符串 $s$ 和 $p$ 的长度。

## TypeScript 答案

```ts
function isMatch(s: string, p: string): boolean {
    const m = s.length;
    const n = p.length;
    const f: number[][] = Array.from({ length: m + 1 }, () =>
        Array.from({ length: n + 1 }, () => -1),
    );
    const dfs = (i: number, j: number): boolean => {
        if (i >= m) {
            return j >= n || (p[j] === '*' && dfs(i, j + 1));
        }
        if (j >= n) {
            return false;
        }
        if (f[i][j] !== -1) {
            return f[i][j] === 1;
        }
        if (p[j] === '*') {
            f[i][j] = dfs(i + 1, j) || dfs(i, j + 1) ? 1 : 0;
        } else {
            f[i][j] = (p[j] === '?' || s[i] === p[j]) && dfs(i + 1, j + 1) ? 1 : 0;
        }
        return f[i][j] === 1;
    };
    return dfs(0, 0);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0044.Wildcard%20Matching/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
