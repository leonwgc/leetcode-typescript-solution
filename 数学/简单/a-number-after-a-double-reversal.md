# 2119. 反转两次的数字

数学 · 简单　|　[力扣原题](https://leetcode.cn/problems/a-number-after-a-double-reversal/)　|　[返回本类目录](../README.md)

## 题目

<p><strong>反转</strong> 一个整数意味着倒置它的所有位。</p>

<ul>
    <li>例如，反转 <code>2021</code> 得到 <code>1202</code> 。反转 <code>12300</code> 得到 <code>321</code> ，<strong>不保留前导零</strong> 。</li>
</ul>

<p>给你一个整数 <code>num</code> ，<strong>反转</strong> <code>num</code> 得到 <code>reversed1</code> ，<strong>接着反转</strong> <code>reversed1</code> 得到 <code>reversed2</code> 。如果 <code>reversed2</code> 等于 <code>num</code> ，返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>num = 526
<strong>输出：</strong>true
<strong>解释：</strong>反转 num 得到 625 ，接着反转 625 得到 526 ，等于 num 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>num = 1800
<strong>输出：</strong>false
<strong>解释：</strong>反转 num 得到 81 ，接着反转 81 得到 18 ，不等于 num 。 </pre>

<p><strong>示例 3：</strong></p>

<pre><strong>输入：</strong>num = 0
<strong>输出：</strong>true
<strong>解释：</strong>反转 num 得到 0 ，接着反转 0 得到 0 ，等于 num 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= num &lt;= 10<sup>6</sup></code></li>
</ul>

## 解题思路

**数学**

反转整数会丢掉前导零，因而第二次反转能否回到原数，取决于第一次是否丢掉了末尾零。对 $\textit{num}$ 做两次真实反转即可验证，但数字范围虽不大，仍可直接看数位性质。

若 $\textit{num}=0$，两次反转仍为 $0$。否则，第一次反转丢掉末尾零当且仅当 $\textit{num}$ 含因子 $10$，即个位为 $0$。

因此当且仅当 $\textit{num}=0$ 或 $\textit{num}\bmod 10\neq 0$ 时答案为真。

## 解题过程

如果数字是 $0$，或者数字的个位不是 $0$，那么反转两次后的数字一定和原数字相等。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function isSameAfterReversals(num: number): boolean {
    return num === 0 || num % 10 !== 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2100-2199/2119.A%20Number%20After%20a%20Double%20Reversal/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
