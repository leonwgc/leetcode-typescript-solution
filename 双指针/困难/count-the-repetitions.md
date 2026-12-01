# 466. 统计重复个数

双指针 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-the-repetitions/)　|　[返回本类目录](../README.md)

## 题目

<p>定义 <code>str = [s, n]</code> 表示 <code>str</code> 由 <code>n</code> 个字符串 <code>s</code> 连接构成。</p>

<ul>
    <li>例如，<code>str == ["abc", 3] =="abcabcabc"</code> 。</li>
</ul>

<p>如果可以从 <code>s2</code><sub> </sub>中删除某些字符使其变为 <code>s1</code>，则称字符串 <code>s1</code><sub> </sub>可以从字符串 <code>s2</code> 获得。</p>

<ul>
    <li>例如，根据定义，<code>s1 = "abc"</code> 可以从 <code>s2 = "ab<em><strong>dbe</strong></em>c"</code> 获得，仅需要删除加粗且用斜体标识的字符。</li>
</ul>

<p>现在给你两个字符串 <code>s1</code> 和 <code>s2</code> 和两个整数 <code>n1</code> 和 <code>n2</code> 。由此构造得到两个字符串，其中 <code>str1 = [s1, n1]</code>、<code>str2 = [s2, n2]</code> 。</p>

<p>请你找出一个最大整数 <code>m</code> ，以满足 <code>str = [str2, m]</code> 可以从 <code>str1</code> 获得。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>s1 = "acb", n1 = 4, s2 = "ab", n2 = 2
<strong>输出：</strong>2
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>s1 = "acb", n1 = 1, s2 = "acb", n2 = 1
<strong>输出：</strong>1
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= s1.length, s2.length <= 100</code></li>
    <li><code>s1</code> 和 <code>s2</code> 由小写英文字母组成</li>
    <li><code>1 <= n1, n2 <= 10<sup>6</sup></code></li>
</ul>

## 解题思路

**预处理 + 递推**

$n_1$ 个 $s_1$ 里能抽出多少个 $n_2$ 个 $s_2$。直接模拟拼接， $n_1$ 很大时重复扫 $s_2$ 的同一起点。

预处理：从 $s_2$ 的每个位置 $i$ 出发，扫完一个 $s_1$ 后得到「匹配了几个 $s_2$」以及下一个下标。然后循环 $n_1$ 次按表递推，答案除以 $n_2$。

$s_2$ 长度有限，状态只有起点下标，一次 $s_1$ 的匹配被做成 $O(1)$ 转移。

## 解题过程

我们预处理出以字符串 $s_2$ 的每个位置 $i$ 开始匹配一个完整的 $s_1$ 后，下一个位置 $j$ 以及经过了多少个 $s_2$，即 $d[i] = (\textit{cnt}, j)$，其中 $\textit{cnt}$ 表示匹配了多少个 $s_2$，而 $j$ 表示字符串 $s_2$ 的下一个位置。

接下来，我们初始化 $j=0$，然后循环 $\textit{n1}$ 次，每一次将 $d[j][0]$ 加到答案中，然后更新 $j=d[j][1]$。

最后得到的答案就是 $\textit{n1}$ 个 $s_1$ 所能匹配的 $s_2$ 的个数，除以 $\textit{n2}$ 即可得到答案。

时间复杂度 $O(mn + n_1)$，空间复杂度 $O(n)$。其中 $m$ 和 $n$ 分别是 $s_1$ 和 $s_2$ 的长度。

## TypeScript 答案

```ts
function getMaxRepetitions(s1: string, n1: number, s2: string, n2: number): number {
    const n = s2.length;
    const d: number[][] = new Array(n).fill(0).map(() => new Array(2).fill(0));
    for (let i = 0; i < n; ++i) {
        let j = i;
        let cnt = 0;
        for (const c of s1) {
            if (c === s2[j]) {
                if (++j === n) {
                    j = 0;
                    ++cnt;
                }
            }
        }
        d[i] = [cnt, j];
    }
    let ans = 0;
    for (let j = 0; n1 > 0; --n1) {
        ans += d[j][0];
        j = d[j][1];
    }
    return Math.floor(ans / n2);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0466.Count%20The%20Repetitions/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
