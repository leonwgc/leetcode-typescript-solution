# 1925. 统计平方和三元组的数目

枚举 · 简单　|　[力扣原题](https://leetcode.cn/problems/count-square-sum-triples/)　|　[返回本类目录](../README.md)

## 题目

<p>一个 <strong>平方和三元组</strong> <code>(a,b,c)</code> 指的是满足 <code>a<sup>2</sup> + b<sup>2</sup> = c<sup>2</sup></code> 的 <strong>整数 </strong>三元组 <code>a</code>，<code>b</code> 和 <code>c</code> 。</p>

<p>给你一个整数 <code>n</code> ，请你返回满足<em> </em><code>1 &lt;= a, b, c &lt;= n</code> 的 <strong>平方和三元组</strong> 的数目。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>n = 5
<b>输出：</b>2
<b>解释：</b>平方和三元组为 (3,4,5) 和 (4,3,5) 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>n = 10
<b>输出：</b>4
<b>解释：</b>平方和三元组为 (3,4,5)，(4,3,5)，(6,8,10) 和 (8,6,10) 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 250</code></li>
</ul>

## 解题思路

**枚举**

$n$ 通常不超过 $250$，枚举 $a,b$ 再检验 $a^2+b^2$ 是否为不超过 $n$ 的完全平方，次数为 $O(n^2)$，可以接受。

对每个数对取整数平方根 $c$，若 $c\cdot c$ 还原且 $c\le n$ 则计入。 $a$、 $b$ 独立枚举，故 $(a,b,c)$ 与 $(b,a,c)$ 均统计。

## 解题过程

我们在 $[1, n)$ 的范围内枚举 $a$ 和 $b$，然后计算 $c = \sqrt{a^2 + b^2}$，如果 $c$ 是整数且 $c \leq n$，那么就找到了一个平方和三元组，答案加一。

枚举结束后，返回答案即可。

时间复杂度 $O(n^2)$，空间复杂度 $O(1)$。其中 $n$ 是给定的整数。

## TypeScript 答案

```ts
function countTriples(n: number): number {
    let ans = 0;
    for (let a = 1; a < n; a++) {
        for (let b = 1; b < n; b++) {
            const x = a * a + b * b;
            const c = Math.floor(Math.sqrt(x));
            if (c <= n && c * c === x) {
                ans++;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1900-1999/1925.Count%20Square%20Sum%20Triples/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
