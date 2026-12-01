# 2259. 移除指定数字得到的最大结果

枚举 · 简单　|　[力扣原题](https://leetcode.cn/problems/remove-digit-from-number-to-maximize-result/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个表示某个正整数的字符串 <code>number</code> 和一个字符 <code>digit</code> 。</p>

<p>从 <code>number</code> 中 <strong>恰好</strong> 移除 <strong>一个</strong> 等于&nbsp;<code>digit</code> 的字符后，找出并返回按 <strong>十进制</strong> 表示 <strong>最大</strong> 的结果字符串。生成的测试用例满足 <code>digit</code> 在 <code>number</code> 中出现至少一次。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>number = "123", digit = '3'
<strong>输出：</strong>"12"
<strong>解释：</strong>"123" 中只有一个 '3' ，在移除 '3' 之后，结果为 "12" 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>number = "1231", digit = '1'
<strong>输出：</strong>"231"
<strong>解释：</strong>可以移除第一个 '1' 得到 "231" 或者移除第二个 '1' 得到 "123" 。
由于 231 &gt; 123 ，返回 "231" 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>number = "551", digit = '5'
<strong>输出：</strong>"51"
<strong>解释：</strong>可以从 "551" 中移除第一个或者第二个 '5' 。
两种方案的结果都是 "51" 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= number.length &lt;= 100</code></li>
    <li><code>number</code> 由数字 <code>'1'</code> 到 <code>'9'</code> 组成</li>
    <li><code>digit</code> 是 <code>'1'</code> 到 <code>'9'</code> 中的一个数字</li>
    <li><code>digit</code> 在 <code>number</code> 中出现至少一次</li>
</ul>

## 解题思路

**暴力枚举**

必须删去恰好一个给定数字，使剩下的十进制串最大。长度不超过 $100$，每种删除位置拼出新串再取最大即可。

枚举所有等于 $\textit{digit}$ 的下标 $i$，比较 $\textit{number}[:i]+\textit{number}[i+1:]$。字符串比较与数值比较一致。

## 解题过程

我们可以枚举字符串 $\textit{number}$ 的所有位置 $i$，如果 $\textit{number}[i] = \textit{digit}$，那么我们取 $\textit{number}$ 的前缀 $\textit{number}[0:i]$ 和后缀 $\textit{number}[i+1:]$ 拼接起来，即为移除 $\textit{number}[i]$ 后的结果。我们取所有可能的结果中最大的即可。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 为字符串 $\textit{number}$ 的长度。

## TypeScript 答案

```ts
function removeDigit(number: string, digit: string): string {
    const n = number.length;
    let last = -1;
    for (let i = 0; i < n; ++i) {
        if (number[i] === digit) {
            last = i;
            if (i + 1 < n && number[i] < number[i + 1]) {
                break;
            }
        }
    }
    return number.substring(0, last) + number.substring(last + 1);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2200-2299/2259.Remove%20Digit%20From%20Number%20to%20Maximize%20Result/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
