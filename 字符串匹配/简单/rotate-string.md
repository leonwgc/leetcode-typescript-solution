# 796. 旋转字符串

字符串匹配 · 简单　|　[力扣原题](https://leetcode.cn/problems/rotate-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给定两个字符串, <code>s</code>&nbsp;和&nbsp;<code>goal</code>。如果在若干次旋转操作之后，<code>s</code>&nbsp;能变成&nbsp;<code>goal</code>&nbsp;，那么返回&nbsp;<code>true</code>&nbsp;。</p>

<p><code>s</code>&nbsp;的 <strong>旋转操作</strong> 就是将&nbsp;<code>s</code> 最左边的字符移动到最右边。&nbsp;</p>

<ul>
    <li>例如, 若&nbsp;<code>s = 'abcde'</code>，在旋转一次之后结果就是<code>'bcdea'</code>&nbsp;。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "abcde", goal = "cdeab"</span></p>

<p><strong>输出：</strong> <span class="example-io">true</span></p>

<p><strong>解释：</strong></p>

<p>将 <code>s</code> 向左旋转 2 个位置，即可将 <code>"ab"</code> 移动到字符串末尾，得到 <code>"cdeab"</code>，与 <code>goal</code> 相等。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "abcde", goal = "abced"</span></p>

<p><strong>输出：</strong> <span class="example-io">false</span></p>

<p><strong>解释：</strong></p>

<p>无论对 <code>s</code> 进行多少次旋转，都无法得到 <code>"abced"</code>。由于字符的相对顺序不同，因此 <code>goal</code> 不是 <code>s</code> 的旋转结果。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= s.length, goal.length &lt;= 100</code></li>
    <li><code>s</code>&nbsp;和&nbsp;<code>goal</code>&nbsp;由小写英文字母组成</li>
</ul>

## 解题思路

把一个字符串首尾相接，所有旋转结果都是其中与原串等长的连续片段。

## 解题过程

判断 $\textit{goal}$ 是否为 $s$ 的旋转。长度不同则否；否则 $\textit{goal}$ 必是 $s+s$ 的子串，一次查找即可。

## TypeScript 答案

```ts
function rotateString(s: string, goal: string): boolean {
    return s.length === goal.length && (goal + goal).includes(s);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0796.Rotate%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
