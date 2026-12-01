# 3337. 字符串转换后的长度 II

计数 · 困难　|　[力扣原题](https://leetcode.cn/problems/total-characters-in-string-after-transformations-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由小写英文字母组成的字符串 <code>s</code>，一个整数 <code>t</code> 表示要执行的 <strong>转换</strong> 次数，以及一个长度为 26 的数组 <code>nums</code>。每次 <strong>转换</strong> 需要根据以下规则替换字符串 <code>s</code> 中的每个字符：</p>

<ul>
    <li>将 <code>s[i]</code> 替换为字母表中后续的 <code>nums[s[i] - 'a']</code> 个连续字符。例如，如果 <code>s[i] = 'a'</code> 且 <code>nums[0] = 3</code>，则字符 <code>'a'</code> 转换为它后面的 3 个连续字符，结果为 <code>"bcd"</code>。</li>
    <li>如果转换超过了 <code>'z'</code>，则<strong> 回绕 </strong>到字母表的开头。例如，如果 <code>s[i] = 'y'</code> 且 <code>nums[24] = 3</code>，则字符 <code>'y'</code> 转换为它后面的 3 个连续字符，结果为 <code>"zab"</code>。</li>
</ul>

<p>返回<strong> 恰好 </strong>执行 <code>t</code> 次转换后得到的字符串的 <strong>长度</strong>。</p>

<p>由于答案可能非常大，返回其对 <code>10<sup>9</sup> + 7</code> 取余的结果。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "abcyy", t = 2, nums = [1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,2]</span></p>

<p><strong>输出：</strong> <span class="example-io">7</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>
    <p><strong>第一次转换 (t = 1)</strong></p>
    <ul>
        <li><code>'a'</code> 变为 <code>'b'</code> 因为 <code>nums[0] == 1</code></li>
        <li><code>'b'</code> 变为 <code>'c'</code> 因为 <code>nums[1] == 1</code></li>
        <li><code>'c'</code> 变为 <code>'d'</code> 因为 <code>nums[2] == 1</code></li>
        <li><code>'y'</code> 变为 <code>'z'</code> 因为 <code>nums[24] == 1</code></li>
        <li><code>'y'</code> 变为 <code>'z'</code> 因为 <code>nums[24] == 1</code></li>
        <li>第一次转换后的字符串为: <code>"bcdzz"</code></li>
    </ul>
    </li>
    <li>
    <p><strong>第二次转换 (t = 2)</strong></p>
    <ul>
        <li><code>'b'</code> 变为 <code>'c'</code> 因为 <code>nums[1] == 1</code></li>
        <li><code>'c'</code> 变为 <code>'d'</code> 因为 <code>nums[2] == 1</code></li>
        <li><code>'d'</code> 变为 <code>'e'</code> 因为 <code>nums[3] == 1</code></li>
        <li><code>'z'</code> 变为 <code>'ab'</code> 因为 <code>nums[25] == 2</code></li>
        <li><code>'z'</code> 变为 <code>'ab'</code> 因为 <code>nums[25] == 2</code></li>
        <li>第二次转换后的字符串为: <code>"cdeabab"</code></li>
    </ul>
    </li>
    <li>
    <p><strong>字符串最终长度：</strong> 字符串为 <code>"cdeabab"</code>，长度为 7 个字符。</p>
    </li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "azbk", t = 1, nums = [2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2]</span></p>

<p><strong>输出：</strong> <span class="example-io">8</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>
    <p><strong>第一次转换 (t = 1)</strong></p>
    <ul>
        <li><code>'a'</code> 变为 <code>'bc'</code> 因为 <code>nums[0] == 2</code></li>
        <li><code>'z'</code> 变为 <code>'ab'</code> 因为 <code>nums[25] == 2</code></li>
        <li><code>'b'</code> 变为 <code>'cd'</code> 因为 <code>nums[1] == 2</code></li>
        <li><code>'k'</code> 变为 <code>'lm'</code> 因为 <code>nums[10] == 2</code></li>
        <li>第一次转换后的字符串为: <code>"bcabcdlm"</code></li>
    </ul>
    </li>
    <li>
    <p><strong>字符串最终长度：</strong> 字符串为 <code>"bcabcdlm"</code>，长度为 8 个字符。</p>
    </li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 10<sup>5</sup></code></li>
    <li><code>s</code> 仅由小写英文字母组成。</li>
    <li><code>1 &lt;= t &lt;= 10<sup>9</sup></code></li>
    <li><code><font face="monospace">nums.length == 26</font></code></li>
    <li><code><font face="monospace">1 &lt;= nums[i] &lt;= 25</font></code></li>
</ul>

## 解题思路

**矩阵快速幂加速递推**

与 I 不同， $t \le 10^9$，且每个字母变成其后连续 $\textit{nums}[i]$ 个字母。线性递推无法再逐步走 $t$ 步。

计数向量的一步转移是 $26 \times 26$ 的常矩阵：第 $i$ 行在 $[i+1, i+\textit{nums}[i]]$（模 $26$）处置 $1$。

对该矩阵做快速幂后左乘初始计数，各维之和即为长度。

## 解题过程

我们定义 $f[i][j]$ 表示经过 $i$ 次转换后，字母表中第 $j$ 个字母的个数。初始时 $f[0][j]$ 为字符串 $s$ 中字母表中第 $j$ 个字母的个数。

由于每一次转换后第 $j$ 个字母的个数，都跟下一次转换有关，转换的次数 $t$ 较大，我们可以使用矩阵快速幂，来加速整个递推过程。

注意，答案可能非常大，我们需要对 $10^9 + 7$ 取模。

时间复杂度 $O(n + |\Sigma|^3 \log t)$，空间复杂度 $O(|\Sigma|^2)$。其中 $|\Sigma|$ 为字母表的大小。

## TypeScript 答案

```ts
function lengthAfterTransformations(s: string, t: number, nums: number[]): number {
    const MOD = BigInt(1e9 + 7);
    const M = 26;

    const cnt: number[] = Array(M).fill(0);
    for (const c of s) {
        cnt[c.charCodeAt(0) - 'a'.charCodeAt(0)]++;
    }

    const matrix: number[][] = Array.from({ length: M }, () => Array(M).fill(0));
    for (let i = 0; i < M; i++) {
        for (let j = 1; j <= nums[i]; j++) {
            matrix[i][(i + j) % M] = 1;
        }
    }

    const matmul = (a: number[][], b: number[][]): number[][] => {
        const n = a.length,
            p = b.length,
            q = b[0].length;
        const res: number[][] = Array.from({ length: n }, () => Array(q).fill(0));
        for (let i = 0; i < n; i++) {
            for (let k = 0; k < p; k++) {
                const aik = BigInt(a[i][k]);
                if (aik !== BigInt(0)) {
                    for (let j = 0; j < q; j++) {
                        const product = aik * BigInt(b[k][j]);
                        const sum = BigInt(res[i][j]) + product;
                        res[i][j] = Number(sum % MOD);
                    }
                }
            }
        }
        return res;
    };

    const matpow = (mat: number[][], power: number): number[][] => {
        let res: number[][] = Array.from({ length: M }, (_, i) =>
            Array.from({ length: M }, (_, j) => (i === j ? 1 : 0)),
        );
        while (power > 0) {
            if (power % 2 === 1) res = matmul(res, mat);
            mat = matmul(mat, mat);
            power = Math.floor(power / 2);
        }
        return res;
    };

    const cntMat: number[][] = [cnt.slice()];
    const factor = matpow(matrix, t);
    const result = matmul(cntMat, factor);

    let ans = 0n;
    for (const v of result[0]) {
        ans = (ans + BigInt(v)) % MOD;
    }
    return Number(ans);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3300-3399/3337.Total%20Characters%20in%20String%20After%20Transformations%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
