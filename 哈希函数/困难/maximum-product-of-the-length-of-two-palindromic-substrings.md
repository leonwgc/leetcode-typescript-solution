# 1960. 两个回文子字符串长度的最大乘积

哈希函数 · 困难　|　[力扣原题](https://leetcode.cn/problems/maximum-product-of-the-length-of-two-palindromic-substrings/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个下标从 <strong>0</strong>&nbsp;开始的字符串&nbsp;<code>s</code>&nbsp;，你需要找到两个 <strong>不重叠</strong><strong>的回文&nbsp;</strong>子字符串，它们的长度都必须为 <strong>奇数</strong>&nbsp;，使得它们长度的乘积最大。</p>

<p>更正式地，你想要选择四个整数&nbsp;<code>i</code>&nbsp;，<code>j</code>&nbsp;，<code>k</code>&nbsp;，<code>l</code>&nbsp;，使得&nbsp;<code>0 &lt;= i &lt;= j &lt; k &lt;= l &lt; s.length</code>&nbsp;，且子字符串&nbsp;<code>s[i...j]</code> 和&nbsp;<code>s[k...l]</code>&nbsp;都是回文串且长度为奇数。<code>s[i...j]</code>&nbsp;表示下标从 <code>i</code>&nbsp;到 <code>j</code>&nbsp;且 <strong>包含</strong>&nbsp;两端下标的子字符串。</p>

<p>请你返回两个不重叠回文子字符串长度的 <strong>最大</strong>&nbsp;乘积。</p>

<p><strong>回文字符串</strong>&nbsp;指的是一个从前往后读和从后往前读一模一样的字符串。<strong>子字符串</strong>&nbsp;指的是一个字符串中一段连续字符。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<b>输入：</b>s = "ababbb"
<b>输出：</b>9
<b>解释：</b>子字符串 "aba" 和 "bbb" 为奇数长度的回文串。乘积为 3 * 3 = 9 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<b>输入：</b>s = "zaaaxbbby"
<b>输出：</b>9
<b>解释：</b>子字符串 "aaa" 和 "bbb" 为奇数长度的回文串。乘积为 3 * 3 = 9 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= s.length &lt;= 10<sup>5</sup></code></li>
    <li><code>s</code>&nbsp;只包含小写英文字母。</li>
</ul>

## 解题思路

两个不相交的奇回文子串长度乘积最大。枚举分割点后再对两侧跑马拉车以外的平方算法会超时。

## 解题过程

先用马拉车得到每个中心的最长奇回文半径，再推到「以 $i$ 为右端／左端的最长回文」。前缀取最大得到分割点左侧最长，后缀同理。

分割点枚举时左右最大值相乘即可。

## TypeScript 答案

```ts
function maxProduct(s: string): number {
    const n = s.length;
    const hlen = Array(n).fill(0);
    let center = 0;
    let right = 0;
    for (let i = 0; i < n; ++i) {
        if (i < right) {
            hlen[i] = Math.min(right - i, hlen[2 * center - i]);
        }
        while (
            i - 1 - hlen[i] >= 0 &&
            i + 1 + hlen[i] < n &&
            s[i - 1 - hlen[i]] === s[i + 1 + hlen[i]]
        ) {
            ++hlen[i];
        }
        if (right < i + hlen[i]) {
            center = i;
            right = i + hlen[i];
        }
    }
    const prefix = Array(n).fill(0);
    const suffix = Array(n).fill(0);
    for (let i = 0; i < n; ++i) {
        prefix[i + hlen[i]] = Math.max(prefix[i + hlen[i]], 2 * hlen[i] + 1);
        suffix[i - hlen[i]] = Math.max(suffix[i - hlen[i]], 2 * hlen[i] + 1);
    }
    for (let i = 1; i < n; ++i) {
        prefix[n - i - 1] = Math.max(prefix[n - i - 1], prefix[n - i] - 2);
        suffix[i] = Math.max(suffix[i], suffix[i - 1] - 2);
    }
    for (let i = 1; i < n; ++i) {
        prefix[i] = Math.max(prefix[i - 1], prefix[i]);
        suffix[n - i - 1] = Math.max(suffix[n - i - 1], suffix[n - i]);
    }
    let ans = 0;
    for (let i = 1; i < n; ++i) {
        ans = Math.max(ans, prefix[i - 1] * suffix[i]);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1900-1999/1960.Maximum%20Product%20of%20the%20Length%20of%20Two%20Palindromic%20Substrings/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
