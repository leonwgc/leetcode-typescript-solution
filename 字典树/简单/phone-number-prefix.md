# 3491. 电话号码前缀

字典树 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/phone-number-prefix/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个字符串数组&nbsp;<code>numbers</code>&nbsp;表示电话号码。如果没有电话号码是任何其他电话号码的前缀，则返回 <code>true</code>；否则，返回 <code>false</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">numbers = ["1","2","4","3"]</span></p>

<p><span class="example-io"><b>输出：</b>true</span></p>

<p><strong>解释：</strong></p>

<p>没有数字是其它数字的前缀，所以输出为&nbsp;<code>true</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>numbers = ["001","007","15","00153"]</span></p>

<p><span class="example-io"><b>输出：</b>false</span></p>

<p><b>解释：</b></p>

<p>字符串&nbsp;<code>"001"</code>&nbsp;是字符串&nbsp;<code>"00153"</code>&nbsp;的前缀。因此，输出是&nbsp;<code>false</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= numbers.length &lt;= 50</code></li>
    <li><code>1 &lt;= numbers[i].length &lt;= 50</code></li>
    <li>所有数字只包含&nbsp;<code>'0'</code> 到&nbsp;<code>'9'</code>&nbsp;的数位。</li>
</ul>

## 解题思路

**排序 + 前缀判断**

判断是否有号码是另一号码的前缀。至多 $50$ 个串，长度 $50$，排序后两两检查即可。

短串才可能成为长串的前缀，先按长度排序，检查时只需看它左边更短的串。

对每个 $s$ 判断 $\textit{numbers}[:i]$ 中是否有 $t$ 使 $s.\textit{startswith}(t)$。有则返回假。

## 解题过程

我们可以先对 $\textit{numbers}$ 数组按照字符串长度进行排序，然后遍历数组中的每一个字符串 $s$，判断此前是否有字符串 $t$ 是 $s$ 的前缀，如果有，说明存在一个字符串是另一个字符串的前缀，返回 $\textit{false}$。如果遍历完所有字符串都没有找到前缀关系，返回 $\textit{true}$。

时间复杂度 $O(n^2m + n \log n)$，空间复杂度 $O(m + \log n)$。其中 $n$ 是 $\textit{numbers}$ 数组的长度，而 $m$ 是 $\textit{numbers}$ 数组中字符串的平均长度。

## TypeScript 答案

```ts
function phonePrefix(numbers: string[]): boolean {
    numbers.sort((a, b) => a.length - b.length);
    for (let i = 0; i < numbers.length; i++) {
        for (let j = 0; j < i; j++) {
            if (numbers[i].startsWith(numbers[j])) {
                return false;
            }
        }
    }
    return true;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3400-3499/3491.Phone%20Number%20Prefix/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
