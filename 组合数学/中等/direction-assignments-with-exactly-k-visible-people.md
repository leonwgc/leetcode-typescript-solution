# 3881. 恰好看到 K 个人的方向选择

组合数学 · 中等　|　[力扣原题](https://leetcode.cn/problems/direction-assignments-with-exactly-k-visible-people/)　|　[返回本类目录](../README.md)

## 题目

<p>给你三个整数 <code>n</code>、<code>pos</code> 和 <code>k</code>。</p>

<p>有 <code>n</code> 个人排成一排，下标从 0 到 <code>n - 1</code>。每个人 <strong>独立地</strong> 选择一个方向：</p>

<ul>
    <li><code>'L'</code>：只对他们 <strong>右边</strong> 的人 <strong>可见</strong></li>
    <li><code>'R'</code>：只对他们 <strong>左边</strong> 的人 <strong>可见</strong></li>
</ul>
位于下标 <code>pos</code> 的人看其他人的方式如下：

<ul>
    <li>一个 <code>i &lt; pos</code> 的人可见当且仅当他们选择 <code>'L'</code>。</li>
    <li>一个 <code>i &gt; pos</code> 的人可见当且仅当他们选择 <code>'R'</code>。</li>
</ul>

<p>返回可能的方向分配数量，使得位于下标 <code>pos</code> 的人 <strong>恰好</strong> 看到 <code>k</code> 个人。</p>

<p>由于答案可能很大，请将其对 <code>10<sup>9</sup> + 7</code> <strong>取余</strong> 后返回。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, pos = 1, k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>下标 0 在 <code>pos = 1</code> 的左侧，下标 2 在 <code>pos = 1</code> 的右侧。</li>
    <li>为了看到 <code>k = 0</code> 个人，下标 0 必须选择 <code>'R'</code>，且下标 2 必须选择 <code>'L'</code>，这样两人都不可见。</li>
    <li>位于下标 1 的人可以选择 <code>'L'</code> 或 <code>'R'</code>，因为这不会影响计数。因此，答案是 2。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, pos = 2, k = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>下标 0 和下标 1 在 <code>pos = 2</code> 的左侧，右侧没有下标。</li>
    <li>为了看到 <code>k = 1</code> 个人，下标 0 或下标 1 中必须恰好有一个选择 <code>'L'</code>，另一个必须选择 <code>'R'</code>。</li>
    <li>有 2 种方法可以选择哪个下标从左侧可见。</li>
    <li>位于下标 2 的人可以选择 <code>'L'</code> 或 <code>'R'</code>，因为这不会影响计数。因此，答案是 <code>2 + 2 = 4</code>。</li>
</ul>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 1, pos = 0, k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li><code>pos = 0</code> 的左侧或右侧没有下标。</li>
    <li>为了看到 <code>k = 0</code> 个人，不需要额外的条件。</li>
    <li>位于下标 0 的人可以选择 <code>'L'</code> 或 <code>'R'</code>。因此，答案是 2。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= pos, k &lt;= n - 1</code></li>
</ul>

## 解题思路

**组合数学 + 枚举**

每人选 L/R，使位置 $\textit{pos}$ 恰好看见 $k$ 人。 $n \le 10^5$，枚举 $2^n$ 不可行。

左边可见当且仅当选 L，右边可见当且仅当选 R，与 $\textit{pos}$ 自己的朝向无关； $\textit{pos}$ 仍有两种选法。

枚举左边可见人数 $a$，则右边需 $k-a$，方案为 $2\binom{\textit{pos}}{a}\binom{n-\textit{pos}-1}{k-a}$。

预处理阶乘与逆元以 $O(1)$ 取组合数。

## 解题过程

位置 $\textit{pos}$ 左边有 $\textit{pos}$ 个人，右边有 $n - \textit{pos} - 1$ 个人。

我们枚举左边可见的人数 $a$，则右边可见的人数为 $b = k - a$。如果 $a$ 和 $b$ 都合法，那么答案增加 $2 \cdot \binom{\textit{pos}}{a} \cdot \binom{n - \textit{pos} - 1}{b}$。其中 $2$ 是因为位于下标 $\textit{pos}$ 的人可以选择 'L' 或 'R'。

对于组合数 $\binom{n}{k}$，我们可以预处理阶乘和逆元来快速计算。

时间复杂度 $O(n)$。其中 $n$ 是输入的整数 $n$。空间复杂度 $O(n)$ 用于存储阶乘和逆元。

## TypeScript 答案

```ts
const N = 100001;
const MOD = 1000000007n;

const f: bigint[] = Array(N).fill(0n);
const g: bigint[] = Array(N).fill(0n);

function qmi(a: bigint, k: bigint, p: bigint): bigint {
    let res = 1n;
    while (k > 0n) {
        if (k & 1n) res = (res * a) % p;
        k >>= 1n;
        a = (a * a) % p;
    }
    return res;
}

f[0] = 1n;
g[0] = 1n;
for (let i = 1; i < N; i++) {
    f[i] = (f[i - 1] * BigInt(i)) % MOD;
    g[i] = qmi(f[i], MOD - 2n, MOD);
}

function comb(n: number, k: number): bigint {
    return (((f[n] * g[k]) % MOD) * g[n - k]) % MOD;
}

function countVisiblePeople(n: number, pos: number, k: number): number {
    const l = pos,
        r = n - pos - 1;
    let ans = 0n;

    for (let a = 0; a <= Math.min(k, l); a++) {
        const b = k - a;
        if (b <= r) {
            ans = (ans + ((((2n * comb(l, a)) % MOD) * comb(r, b)) % MOD)) % MOD;
        }
    }

    return Number(ans);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3800-3899/3881.Direction%20Assignments%20with%20Exactly%20K%20Visible%20People/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
