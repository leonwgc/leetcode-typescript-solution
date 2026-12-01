# 3090. 每个字符最多出现两次的最长子字符串

滑动窗口 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-length-substring-with-two-occurrences/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串 <code>s</code> ，请找出满足每个字符最多出现两次的最长子字符串，并返回该<span data-keyword="substring">子字符串</span>的<strong> 最大 </strong>长度。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "bcbbbcba"</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>以下子字符串长度为 4，并且每个字符最多出现两次：<code>"bcbb<u>bcba</u>"</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "aaaa"</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>以下子字符串长度为 2，并且每个字符最多出现两次：<code>"<u>aa</u>aa"</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul><!-- 字符串 s 的长度在 2 到 100 之间 -->
    <li><code>2 &lt;= s.length &lt;= 100</code></li>
    <!-- 字符串 s 仅包含小写英文字母 -->
    <li><code>s</code> 仅由小写英文字母组成。</li>
</ul>

## 解题思路

**双指针**

子串中每个字符至多出现两次。 $n \le 100$，枚举子串可行，但约束是典型的滑动窗口。

右端纳入字符后，若某计数超过 $2$，左端必须右移直到该计数回到 $2$。窗口合法时更新最大长度。

哈希计数配合双指针一遍扫描。

## 解题过程

我们用两个指针 $l$ 和 $r$ 来维护一个滑动窗口，用一个数组 $\textit{cnt}$ 来记录窗口中每个字符的出现次数。

每一次，我们将指针 $r$ 对应的字符 $c$ 加入窗口，然后判断 $\textit{cnt}[c]$ 是否大于 $2$，如果大于 $2$，则将指针 $l$ 循环右移，直到 $\textit{cnt}[c]$ 小于等于 $2$。此时，我们更新答案 $\textit{ans} = \max(\textit{ans}, r - l + 1)$。

最终，我们返回答案 $\textit{ans}$。

时间复杂度 $O(n)$，空间复杂度 $O(|\Sigma|)$。其中 $n$ 为字符串 $s$ 的长度，而 $\Sigma$ 为字符集，本题中 $\Sigma = 26$。

## TypeScript 答案

```ts
function maximumLengthSubstring(s: string): number {
    let ans = 0;
    const cnt: number[] = Array(26).fill(0);
    for (let l = 0, r = 0; r < s.length; ++r) {
        const idx = s[r].charCodeAt(0) - 97;
        ++cnt[idx];
        while (cnt[idx] > 2) {
            --cnt[s[l++].charCodeAt(0) - 97];
        }
        ans = Math.max(ans, r - l + 1);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3000-3099/3090.Maximum%20Length%20Substring%20With%20Two%20Occurrences/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
