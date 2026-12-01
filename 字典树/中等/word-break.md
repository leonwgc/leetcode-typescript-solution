# 139. 单词拆分

字典树 · 中等　|　[力扣原题](https://leetcode.cn/problems/word-break/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串 <code>s</code> 和一个字符串列表 <code>wordDict</code> 作为字典。如果可以利用字典中出现的一个或多个单词拼接出 <code>s</code>&nbsp;则返回 <code>true</code>。</p>

<p><strong>注意：</strong>不要求字典中出现的单词全部都使用，并且字典中的单词可以重复使用。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:</strong> s = "leetcode", wordDict = ["leet", "code"]
<strong>输出:</strong> true
<strong>解释:</strong> 返回 true 因为 "leetcode" 可以由 "leet" 和 "code" 拼接成。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入:</strong> s = "applepenapple", wordDict = ["apple", "pen"]
<strong>输出:</strong> true
<strong>解释:</strong> 返回 true 因为 "applepenapple" 可以由 "apple" "pen" "apple" 拼接成。
&nbsp;    注意，你可以重复使用字典中的单词。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入:</strong> s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]
<strong>输出:</strong> false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 300</code></li>
    <li><code>1 &lt;= wordDict.length &lt;= 1000</code></li>
    <li><code>1 &lt;= wordDict[i].length &lt;= 20</code></li>
    <li><code>s</code> 和 <code>wordDict[i]</code> 仅由小写英文字母组成</li>
    <li><code>wordDict</code> 中的所有字符串 <strong>互不相同</strong></li>
</ul>

## 解题思路

**哈希表 + 动态规划**

判断 $s$ 能否拆成词典中的词。 $|s|\le 300$，回溯所有切分会重复计算同一后缀。 $f[i]$ 表示前缀 $s[0..i)$ 能否拆分：枚举切点 $j$，若 $f[j]$ 为真且 $s[j..i)$ 在词典中则成功。词典放进哈希集合，判断子串是否成词为期望 $O(1)$。

## 解题过程

我们定义 $f[i]$ 表示字符串 $s$ 的前 $i$ 个字符能否拆分成 $\textit{wordDict}$ 中的单词，初始时 $f[0]=\textit{true}$，其余为 $\textit{false}$。答案为 $f[n]$。

考虑 $f[i]$，如果存在 $j \in [0, i)$ 使得 $f[j] \land s[j:i] \in \textit{wordDict}$，则 $f[i]=\textit{true}$。为了优化效率，我们可以使用哈希表存储 $\textit{wordDict}$ 中的单词，这样可以快速判断 $s[j:i]$ 是否在 $\textit{wordDict}$ 中。

时间复杂度 $O(n^3)$，空间复杂度 $O(n)$。其中 $n$ 为字符串 $s$ 的长度。

## TypeScript 答案

```ts
function wordBreak(s: string, wordDict: string[]): boolean {
    const words = new Set(wordDict);
    const n = s.length;
    const f: boolean[] = new Array(n + 1).fill(false);
    f[0] = true;
    for (let i = 1; i <= n; ++i) {
        for (let j = 0; j < i; ++j) {
            if (f[j] && words.has(s.substring(j, i))) {
                f[i] = true;
                break;
            }
        }
    }
    return f[n];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0139.Word%20Break/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
