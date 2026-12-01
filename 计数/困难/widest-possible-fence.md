# 4007. 栅栏的最宽宽度

计数 · 困难　|　[力扣原题](https://leetcode.cn/problems/widest-possible-fence/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>planks</code>，其中 <code>planks[i]</code> 表示第 <code>i</code>&nbsp;块木板的高度。每块木板的宽度为 1 个单位。</p>

<p>你想要用木板建造一个栅栏，栅栏中的所有木板必须具有 <strong>相同</strong> 的高度。</p>

<p>你可以直接使用原本的木板，或者将两块不同的原始木板组合成一块新木板，其高度 <strong>等于</strong> 这两块木板的高度之和。每块原始木板 <strong>最多</strong> 只能使用一次，并且不需要使用所有的原始木板。</p>

<p>返回可以建造的栅栏的 <strong>最大可能宽度</strong>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">planks = [1,3,2,5,7,5,4,2,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>我们可以得到四块高度为 5 的木板。</p>

<ul>
    <li><code>planks[3] = 5</code></li>
    <li><code>planks[5] = 5</code></li>
    <li><code>planks[0] + planks[6] = 1 + 4 = 5</code></li>
    <li><code>planks[1] + planks[2] = 3 + 2 = 5</code></li>
</ul>

<p>因此，最大宽度为 4。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">planks = [2,3,7]</span></p>

<p><strong>输出：</strong> <span class="example-io">1</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>即使组合两块不同的原始木板，也不可能形成两块高度相同的木板。</li>
    <li>由于不需要使用所有的原始木板，我们可以选择任意一块木板作为栅栏。</li>
    <li>因此，最大可能宽度为 1。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= planks.length &lt;= 1000</code></li>
    <li><code>1 &lt;= planks[i] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**计数 + 枚举**

同一行栅栏必须等高，木板可以单根使用、两根同高叠放，或两根不同高叠放。若按木板逐根搜索组合，方案数随 $n$ 增长过快。

高度先计数后，每一种目标行高只来自「高度 $h$ 本身」「两根 $h/2$」或「一对 $x+y=h$」。同一根木板不会同时进入两种配对，故可按高度对直接累加列数。

$n\le 1000$，枚举所有有序高度对是 $O(m^2)$，取这些列数的最大值即可。

## 解题过程

我们先用哈希表 $\textit{cnt}$ 统计每种高度木板的数量。

对于目标高度 $h$，能够得到的高度为 $h$ 的木板数量由三部分组成：

- 直接使用高度为 $h$ 的木板，共 $\textit{cnt}[h]$ 块；
- 若 $h$ 为偶数，两块高度为 $h/2$ 的木板可以组合成一块，共 $\lfloor \textit{cnt}[h/2] / 2 \rfloor$ 块；
- 对于满足 $x + y = h$ 且 $x < y$ 的每对高度，可以组合出 $\min(\textit{cnt}[x], \textit{cnt}[y])$ 块。

对于固定的 $h$，这三部分以及不同的 $(x, h - x)$ 高度对所涉及的原始木板互不重叠，因此可以直接相加。

我们枚举 $\textit{cnt}$ 中的每种高度 $x$，把贡献累加到哈希表 $t$ 中：

- $t[x] \mathrel{+}= \textit{cnt}[x]$，表示直接使用高度为 $x$ 的木板；
- $t[2x] \mathrel{+}= \lfloor \textit{cnt}[x] / 2 \rfloor$，表示两块高度为 $x$ 的木板两两组合；
- 对于每种高度 $y > x$， $t[x + y] \mathrel{+}= \min(\textit{cnt}[x], \textit{cnt}[y])$，表示高度 $x$ 与高度 $y$ 的木板组合。

答案即为 $t$ 中的最大值。

时间复杂度 $O(n + m^2)$，空间复杂度 $O(m)$。其中 $n$ 为木板数量， $m$ 为不同高度的数量， $m \leq n$。

## TypeScript 答案

```ts
function maximumWidth(planks: number[]): number {
    const cnt = new Map<number, number>();
    for (const x of planks) {
        cnt.set(x, (cnt.get(x) ?? 0) + 1);
    }

    const t = new Map<number, number>();
    let ans = 0;

    for (const [x, v1] of cnt) {
        t.set(x, (t.get(x) ?? 0) + v1);
        ans = Math.max(ans, t.get(x)!);

        t.set(x * 2, (t.get(x * 2) ?? 0) + Math.floor(v1 / 2));
        ans = Math.max(ans, t.get(x * 2)!);

        for (const [y, v2] of cnt) {
            if (y > x) {
                const key = x + y;
                t.set(key, (t.get(key) ?? 0) + Math.min(v1, v2));
                ans = Math.max(ans, t.get(key)!);
            }
        }
    }

    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/4000-4099/4007.Widest%20Possible%20Fence/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
