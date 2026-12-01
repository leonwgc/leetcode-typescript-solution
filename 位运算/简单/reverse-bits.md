# 190. 颠倒二进制位

位运算 · 简单　|　[力扣原题](https://leetcode.cn/problems/reverse-bits/)　|　[返回本类目录](../README.md)

## 题目

<p>颠倒给定的 32 位有符号整数的二进制位。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>n = 43261596</span></p>

<p><span class="example-io"><b>输出：</b>964176192</span></p>

<p><strong>解释：</strong></p>

<table>
    <tbody>
        <tr>
            <th>整数</th>
            <th>二进制</th>
        </tr>
        <tr>
            <td>43261596</td>
            <td>00000010100101000001111010011100</td>
        </tr>
        <tr>
            <td>964176192</td>
            <td>00111001011110000010100101000000</td>
        </tr>
    </tbody>
</table>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>n = 2147483644</span></p>

<p><span class="example-io"><b>输出：</b>1073741822</span></p>

<p><strong>解释：</strong></p>

<table>
    <tbody>
        <tr>
            <th>整数</th>
            <th>二进制</th>
        </tr>
        <tr>
            <td>2147483644</td>
            <td>01111111111111111111111111111100</td>
        </tr>
        <tr>
            <td>1073741822</td>
            <td>00111111111111111111111111111110</td>
        </tr>
    </tbody>
</table>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= n &lt;= 2<sup>31</sup>&nbsp;- 2</code></li>
    <li><code>n</code>&nbsp;为偶数</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶</strong>: 如果多次调用这个函数，你将如何优化你的算法？</p>

## 解题思路

**位运算**

把 $32$ 位无符号整数的比特左右对调。可以按位取出再放到对称位置。从低到高扫 $32$ 次：取出 $n$ 的最低位，写入答案的 $31-i$ 位，然后 $n$ 右移。位数固定，时间常数。

## 解题过程

我们可以从低位到高位，逐个取出 $n$ 的每一位，然后将其放到 $\textit{ans}$ 的对应位置上。

比如，对于第 $i$ 位，我们可以通过 $(n \& 1) \ll (31 - i)$ 来取出 $n$ 的第 $i$ 位，并将其放到 $\textit{ans}$ 的第 $31 - i$ 位上，然后将 $n$ 右移一位。

时间复杂度 $O(\log n)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function reverseBits(n: number): number {
    let ans = 0;
    for (let i = 0; i < 32 && n; ++i) {
        ans |= (n & 1) << (31 - i);
        n >>= 1;
    }
    return ans >>> 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0190.Reverse%20Bits/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
