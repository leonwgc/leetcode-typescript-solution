# 633. 平方数之和

双指针 · 中等　|　[力扣原题](https://leetcode.cn/problems/sum-of-square-numbers/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个非负整数&nbsp;<code>c</code>&nbsp;，你要判断是否存在两个整数 <code>a</code> 和 <code>b</code>，使得&nbsp;<code>a<sup>2</sup> + b<sup>2</sup> = c</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>c = 5
<strong>输出：</strong>true
<strong>解释：</strong>1 * 1 + 2 * 2 = 5
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>c = 3
<strong>输出：</strong>false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= c &lt;= 2<sup>31</sup> - 1</code></li>
</ul>

## 解题思路

**数学 + 双指针**

判断是否存在 $a^2+b^2=c$。对每个 $a$ 再开方检查 $c-a^2$ 需要多次开方。 $c$ 可达 $2^{31}-1$，从 $0$ 与 $\sqrt{c}$ 两端相向移动即可。

和偏小则增大 $a$，偏大则减小 $b$。平方关于指针单调，不会漏解。

## 解题过程

我们可以使用双指针的方法来解决这个问题，定义两个指针 $a$ 和 $b$，分别指向 $0$ 和 $\sqrt{c}$。在每一步中，我们会计算 $s = a^2 + b^2$ 的值，然后比较 $s$ 与 $c$ 的大小。如果 $s = c$，我们就找到了两个整数 $a$ 和 $b$，使得 $a^2 + b^2 = c$。如果 $s < c$，我们将 $a$ 的值增加 $1$，如果 $s > c$，我们将 $b$ 的值减小 $1$。我们不断进行这个过程直到找到答案，或者 $a$ 的值大于 $b$ 的值，返回 `false`。

时间复杂度 $O(\sqrt{c})$，空间复杂度 $O(1)$。其中 $c$ 是给定的非负整数。

## TypeScript 答案

```ts
function judgeSquareSum(c: number): boolean {
    let [a, b] = [0, Math.floor(Math.sqrt(c))];
    while (a <= b) {
        const s = a * a + b * b;
        if (s === c) {
            return true;
        }
        if (s < c) {
            ++a;
        } else {
            --b;
        }
    }
    return false;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0633.Sum%20of%20Square%20Numbers/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
