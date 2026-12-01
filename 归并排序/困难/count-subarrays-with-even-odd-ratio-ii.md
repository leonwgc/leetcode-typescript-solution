# 4013. 按奇偶比统计子数组 II

归并排序 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-subarrays-with-even-odd-ratio-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>，以及两个整数 <code>a</code> 和 <code>b</code>。</p>

<p>对于一个<strong>&nbsp;子数组&nbsp;</strong>，定义：</p>

<ul>
    <li><code>x</code> 表示其中偶数元素的数量。</li>
    <li><code>y</code> 表示其中奇数元素的数量。</li>
</ul>

<p>子数组中偶数与奇数的比例定义为 <code>x / y</code>，其中该比例按照精确的有理数值进行比较。</p>

<p>如果一个子数组满足以下条件，则称其为<strong>&nbsp;有效子数组&nbsp;</strong>：</p>

<ul>
    <li><code>y &gt; 0</code>，并且</li>
    <li><code>x / y &lt;= a / b</code>。</li>
</ul>

<p>返回 <code>nums</code> 中有效子数组的数量。</p>

<p><strong>子数组</strong>&nbsp;是数组中一个连续的&nbsp;<strong>非空</strong>&nbsp;元素序列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,1,2], a = 3, b = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">7</span></p>

<p><strong>解释：</strong></p>

<p>以下子数组是有效的：</p>

<table style="border: 1px solid black;">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">子数组</th>
            <th style="border: 1px solid black;">元素</th>
            <th style="border: 1px solid black;">偶数数量</th>
            <th style="border: 1px solid black;">奇数数量</th>
            <th style="border: 1px solid black;">比例</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[0..0]</code></td>
            <td style="border: 1px solid black;"><code>[1]</code></td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>0 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[0..1]</code></td>
            <td style="border: 1px solid black;"><code>[1, 2]</code></td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>1 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[0..2]</code></td>
            <td style="border: 1px solid black;"><code>[1, 2, 1]</code></td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;"><code>1 / 2</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[0..3]</code></td>
            <td style="border: 1px solid black;"><code>[1, 2, 1, 2]</code></td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;"><code>2 / 2</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[1..2]</code></td>
            <td style="border: 1px solid black;"><code>[2, 1]</code></td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>1 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[2..2]</code></td>
            <td style="border: 1px solid black;"><code>[1]</code></td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>0 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[2..3]</code></td>
            <td style="border: 1px solid black;"><code>[1, 2]</code></td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>1 / 1</code></td>
        </tr>
    </tbody>
</table>

<p>因此，有效子数组的数量为 7。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [2,2,1], a = 2, b = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<p>以下子数组是有效的：</p>

<table style="border: 1px solid black;">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">子数组</th>
            <th style="border: 1px solid black;">元素</th>
            <th style="border: 1px solid black;">偶数数量</th>
            <th style="border: 1px solid black;">奇数数量</th>
            <th style="border: 1px solid black;">比例</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[0..2]</code></td>
            <td style="border: 1px solid black;"><code>[2,2,1]</code></td>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>2 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[1..2]</code></td>
            <td style="border: 1px solid black;"><code>[2,1]</code></td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>1 / 1</code></td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>nums[2..2]</code></td>
            <td style="border: 1px solid black;"><code>[1]</code></td>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;"><code>0 / 1</code></td>
        </tr>
    </tbody>
</table>

<p>因此，有效子数组的数量为 3。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [2,2,2], a = 1, b = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">0</span></p>

<p><strong>解释：</strong></p>

<p>每个子数组中的奇数数量都为 0，因此没有子数组满足条件。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= a, b &lt;= 10<sup>9</sup>​​​​​​​</code></li>
</ul>

## 解题思路

**前缀和 + 树状数组**

上一问的双重枚举在 $n=10^5$ 时不可用。原条件 $y>0$ 且 $\frac{x}{y}\le\frac{a}{b}$ 在 $b>0$ 时可改写为 $a y-b x\ge 0$；全为偶数的子数组会使该式为负，因而两种限制可以合并。

把奇数记为 $+a$、偶数记为 $-b$ 后，问题变成统计元素和 $\ge 0$ 的非空子数组，即有多少对前缀和满足 $s[L]\le s[R]$。

按 $R$ 扫描时，对离散化后的前缀和用树状数组维护左侧出现次数，查询不超过 $s[R]$ 的个数再插入当前值。

## 解题过程

对于一个子数组，设其中偶数元素的个数为 $x$，奇数元素的个数为 $y$。题目要求 $y > 0$ 且 $\frac{x}{y} \le \frac{a}{b}$。由于 $b > 0$, $y > 0$，该不等式等价于 $a \cdot y - b \cdot x \ge 0$。

而当 $y = 0$ 时，由于子数组非空，必然有 $x > 0$，此时 $a \cdot y - b \cdot x = -b \cdot x < 0$，上述不等式不成立。因此，题目中的两个条件可以合并为 $a \cdot y - b \cdot x \ge 0$。

我们把 $\textit{nums}$ 中的奇数视作 $a$，偶数视作 $-b$，得到数组 $\textit{arr}$，那么原问题等价于：统计 $\textit{arr}$ 中有多少个元素和 $\ge 0$ 的非空连续子数组。

设 $\textit{arr}$ 的前缀和数组为 $s$，则子数组 $[L, R - 1]$ 的元素和等于 $s[R] - s[L]$，问题进一步转化为：有多少个下标对 $(L, R)$ 满足 $0 \le L < R \le n$ 且 $s[R] - s[L] \ge 0$，即 $s[L] \le s[R]$？

我们枚举 $R$，需要快速统计 $R$ 左边满足 $s[L] \le s[R]$ 的 $L$ 的个数。这可以用树状数组来维护：先对 $s$ 中的所有值进行离散化（排序去重），然后从左到右遍历 $s$。对于每个值 $v = s[R]$，我们在树状数组中查询已经插入且不大于 $v$ 的元素个数，将其累加到答案中，然后把 $v$ 插入树状数组。

时间复杂度 $O(n \log n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
class BinaryIndexedTree {
    private n: number;
    private c: number[];

    constructor(n: number) {
        this.n = n;
        this.c = new Array(n + 1).fill(0);
    }

    update(x: number, delta: number): void {
        while (x <= this.n) {
            this.c[x] += delta;
            x += x & -x;
        }
    }

    query(x: number): number {
        let sum = 0;
        while (x > 0) {
            sum += this.c[x];
            x -= x & -x;
        }
        return sum;
    }
}

function countRatioSubarrays(nums: number[], a: number, b: number): number {
    const n = nums.length;

    const s = new Array<number>(n + 1).fill(0);

    for (let i = 0; i < n; i++) {
        s[i + 1] = s[i] + (nums[i] % 2 === 1 ? a : -b);
    }

    const st = [...s].sort((x, y) => x - y);

    const uniq: number[] = [];
    for (const x of st) {
        if (uniq.length === 0 || uniq[uniq.length - 1] !== x) {
            uniq.push(x);
        }
    }

    const bit = new BinaryIndexedTree(uniq.length + 1);

    let ans = 0;

    for (const v of s) {
        const x = lowerBound(uniq, v) + 1;

        ans += bit.query(x);
        bit.update(x, 1);
    }

    return ans;
}

function lowerBound(values: number[], target: number): number {
    let left = 0;
    let right = values.length;
    while (left < right) {
        const mid = (left + right) >>> 1;
        if (values[mid] < target) left = mid + 1;
        else right = mid;
    }
    return left;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/4000-4099/4013.Count%20Subarrays%20With%20Even%20Odd%20Ratio%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
