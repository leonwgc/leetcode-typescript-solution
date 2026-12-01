# 20. 有效的括号

栈 · 简单　|　[力扣原题](https://leetcode.cn/problems/valid-parentheses/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个只包括 <code>'('</code>，<code>')'</code>，<code>'{'</code>，<code>'}'</code>，<code>'['</code>，<code>']'</code>&nbsp;的字符串 <code>s</code> ，判断字符串是否有效。</p>

<p>有效字符串需满足：</p>

<ol>
    <li>左括号必须用相同类型的右括号闭合。</li>
    <li>左括号必须以正确的顺序闭合。</li>
    <li>每个右括号都有一个对应的相同类型的左括号。</li>
</ol>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>s = "()"</span></p>

<p><span class="example-io"><b>输出：</b>true</span></p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>s = "()[]{}"</span></p>

<p><span class="example-io"><b>输出：</b>true</span></p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>s = "(]"</span></p>

<p><span class="example-io"><b>输出：</b>false</span></p>
</div>

<p><strong class="example">示例 4：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>s = "([])"</span></p>

<p><span class="example-io"><b>输出：</b>true</span></p>
</div>

<p><strong class="example">示例 5：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>s = "([)]"</span></p>

<p><span class="example-io"><b>输出：</b>false</span></p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 10<sup>4</sup></code></li>
    <li><code>s</code> 仅由括号 <code>'()[]{}'</code> 组成</li>
</ul>

## 解题思路

**栈**

把已经相邻的 $()$、 $[]$ 和 $\{\}$ 反复从字符串中删去，直到不能再删，结果是正确的。每一轮都要重新扫描， $n \le 10^4$ 时最坏会退化成 $O(n^2)$，括号层层嵌套时也容易超时。

瓶颈在于配对并不只看相邻的两个字符。后出现的左括号必须先被闭合，更早的左括号还要留在原处；像 $([)]$ 这种交错，局部删除已经无法把字符串消成空串。

于是匹配是后进先出的：当前右括号唯一合法的对象，就是最近一个尚未闭合的左括号。栈用来记录这些尚未完成的匹配。读到左括号时，把与之对应的右括号压入栈顶，也就是把下一次允许出现的右括号放在最上面；读到右括号时只和栈顶比较。不相等说明类型或顺序已经错了。扫完之后栈里还有元素，则说明仍有左括号没有闭合。

## 解题过程

用哈希表 $d$ 记录每种左括号对应的右括号，用栈 $\textit{stk}$ 保存尚未匹配的右括号。从左到右扫描字符串 $s$。当前字符是左括号时，将 $d$ 中对应的右括号压入 $\textit{stk}$；当前字符是右括号时，若 $\textit{stk}$ 为空，或弹出的栈顶与该字符不相等，则返回 `false`。

扫描结束后，若 $\textit{stk}$ 为空，说明每一对括号都按正确的类型和顺序闭合，返回 `true`；否则仍有左括号没有闭合，返回 `false`。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为字符串 $s$ 的长度。

## TypeScript 答案

```ts
function isValid(s: string): boolean {
    const d = new Map<string, string>([
        ['(', ')'],
        ['[', ']'],
        ['{', '}'],
    ]);
    const stk: string[] = [];
    for (const c of s) {
        if (d.has(c)) {
            stk.push(d.get(c)!);
        } else if (stk.pop() !== c) {
            return false;
        }
    }
    return stk.length === 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0020.Valid%20Parentheses/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
