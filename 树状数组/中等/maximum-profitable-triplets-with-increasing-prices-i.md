# 2907. 价格递增的最大利润三元组 I

树状数组 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/maximum-profitable-triplets-with-increasing-prices-i/)　|　[返回本类目录](../README.md)

## 题目

<p>给定两个长度为 <code>n</code> 的 <b>下标从 0 开始</b>&nbsp;的数组 <code>prices</code> 和 <code>profits</code>。商店里有 <code>n</code> 件商品，其中第 <code>i</code> 件商品的价格为 <code>prices[i]</code>，利润为 <code>profits[i]</code>。</p>

<p>我们必须按照以下条件选择三件商品：</p>

<ul>
    <li><code>prices[i] &lt; prices[j] &lt; prices[k]</code>，其中 <code>i &lt; j &lt; k</code>。</li>
</ul>

<p>如果我们选择满足上述条件的索引 <code>i</code>，<code>j</code> 和 <code>k</code> 的商品，那么利润就是 <code>profits[i] + profits[j] + profits[k]</code>。</p>

<p>返回我们能得到的最大利润，如果无法选择三件满足条件的商品，则返回 <code>-1</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<b>输入：</b> prices = [10,2,3,4], profits = [100,2,7,10]
<b>输出：</b> 19
<b>解释：</b> 我们不能选择索引为 i=0 的商品，因为不存在索引 j 和 k 满足条件。
所以我们能选择的唯一三元组是索引为 1，2 和 3 的商品，这是一个有效的选择，因为 prices[1] &lt; prices[2] &lt; prices[3]。
答案就是它们的利润之和，即 2 + 7 + 10 = 19。</pre>

<p><b>示例 2:</b></p>

<pre>
<b>输入：</b> prices = [1,2,3,4,5], profits = [1,5,3,4,6]
<b>输出：</b> 15
<b>解释：</b> 我们可以选择任意三件商品，因为对于每个索引三元组 i，j 和 k 满足 i &lt; j &lt; k，条件都成立。
因此我们能得到的最大利润就是三件最赚钱的商品，它们的索引分别是 1，3 和 4。
答案就是它们的利润之和，即 5 + 4 + 6 = 15。</pre>

<p><b>示例 3:</b></p>

<pre>
<b>输入：</b> prices = [4,3,2,1], profits = [33,20,19,87]
<b>输出：</b> -1
<b>解释：</b> 我们不能选择任何满足条件的索引三元组，所以我们返回 -1。
</pre>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>3 &lt;= prices.length == profits.length &lt;= 2000</code></li>
    <li><code>1 &lt;= prices[i] &lt;= 10<sup>6</sup></code></li>
    <li><code>1 &lt;= profits[i] &lt;= 10<sup>6</sup></code></li>
</ul>

## 解题思路

**树状数组**

方法一对每个中间下标线性扫描左右，总时间 $O(n^2)$。把「价格小于 $p$ 的最大利润」看成前缀最值查询，可用树状数组在离散或值域上维护。

从左到右查询并插入，得到每个位置左侧更低价格的最大利润；从右到左对价格取对称后再做一次，得到右侧。枚举中间项即可在 $O(n \log U)$ 内完成。

## 解题过程

我们可以用两个树状数组分别维护每个价格左边以及右边的最大利润，然后枚举中间的价格，通过树状数组查询左右两边的最大利润，最后取最大值即可。

时间复杂度 $O(n \log M)$，空间复杂度 $O(M)$。其中 $n$ 是数组 $\textit{prices}$ 的长度，而 $M$ 是数组 $\textit{prices}$ 中的最大值，本题中 $M \le 10^6$。

由于 $\textit{prices}$ 的长度不超过 $2000$，而 $\textit{prices}[i]$ 的取值达到 $10^6$，因此，我们可以对 $\textit{prices}$ 进行离散化处理，这样可以将空间复杂度降低到 $O(n)$。

## TypeScript 答案

```ts
class BinaryIndexedTree {
    private n: number;
    private c: number[];

    constructor(n: number) {
        this.n = n;
        this.c = Array(n + 1).fill(0);
    }

    update(x: number, v: number): void {
        while (x <= this.n) {
            this.c[x] = Math.max(this.c[x], v);
            x += x & -x;
        }
    }

    query(x: number): number {
        let mx = 0;
        while (x > 0) {
            mx = Math.max(mx, this.c[x]);
            x -= x & -x;
        }
        return mx;
    }
}

function maxProfit(prices: number[], profits: number[]): number {
    const n: number = prices.length;
    const left: number[] = Array(n).fill(0);
    const right: number[] = Array(n).fill(0);
    const m = Math.max(...prices);

    const tree1: BinaryIndexedTree = new BinaryIndexedTree(m + 1);
    const tree2: BinaryIndexedTree = new BinaryIndexedTree(m + 1);

    for (let i = 0; i < n; i++) {
        const x: number = prices[i];
        left[i] = tree1.query(x - 1);
        tree1.update(x, profits[i]);
    }

    for (let i = n - 1; i >= 0; i--) {
        const x: number = m + 1 - prices[i];
        right[i] = tree2.query(x - 1);
        tree2.update(x, profits[i]);
    }

    let ans: number = -1;

    for (let i = 0; i < n; i++) {
        if (left[i] > 0 && right[i] > 0) {
            ans = Math.max(ans, left[i] + profits[i] + right[i]);
        }
    }

    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2900-2999/2907.Maximum%20Profitable%20Triplets%20With%20Increasing%20Prices%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
