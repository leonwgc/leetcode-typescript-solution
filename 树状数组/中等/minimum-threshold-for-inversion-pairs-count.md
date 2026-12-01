# 3520. 逆序对计数的最小阈值

树状数组 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/minimum-threshold-for-inversion-pairs-count/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组&nbsp;<code>nums</code>&nbsp;和一个整数&nbsp;<code>k</code>。</p>

<p><strong>阈值&nbsp;</strong>为&nbsp;<code>x</code>&nbsp;的逆序对是一对下标&nbsp;<code>(i, j)</code>&nbsp;满足：</p>

<ul>
    <li><code>i &lt; j</code></li>
    <li><code>nums[i] &gt; nums[j]</code></li>
    <li>两个数字的差&nbsp;<strong>最多为</strong>&nbsp;<code>x</code>（即&nbsp;<code>nums[i] - nums[j] &lt;= x</code>）。</li>
</ul>

<p>你的任务是确定最小的整数 <code>min_threshold</code>，使得 <strong>至少</strong> 有 <code>k</code> 个逆序对的阈值是&nbsp;<code>min_threshold</code>。</p>

<p>如果没有这样的整数，返回&nbsp;<code>-1</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>nums = [1,2,3,4,3,2,1], k = 7</span></p>

<p><strong>输出：</strong><span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>对于阈值&nbsp;<code>x = 2</code>，逆序对有：</p>

<ol>
    <li><code>(3, 4)</code> 其中&nbsp;<code>nums[3] == 4</code> 和 <code>nums[4] == 3</code>.</li>
    <li><code>(2, 5)</code> 其中 <code>nums[2] == 3</code> 和 <code>nums[5] == 2</code>.</li>
    <li><code>(3, 5)</code> 其中 <code>nums[3] == 4</code> 和 <code>nums[5] == 2</code>.</li>
    <li><code>(4, 5)</code> 其中 <code>nums[4] == 3</code> 和 <code>nums[5] == 2</code>.</li>
    <li><code>(1, 6)</code> 其中 <code>nums[1] == 2</code> 和 <code>nums[6] == 1</code>.</li>
    <li><code>(2, 6)</code> 其中 <code>nums[2] == 3</code> 和 <code>nums[6] == 1</code>.</li>
    <li><code>(4, 6)</code> 其中 <code>nums[4] == 3</code> 和 <code>nums[6] == 1</code>.</li>
    <li><code>(5, 6)</code> 其中 <code>nums[5] == 2</code> 和 <code>nums[6] == 1</code>.</li>
</ol>

<p>如果我们选择小于 2 的任意整数作为阈值，则逆序对的数量少于 <code>k</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>nums = [10,9,9,9,1], k = 4</span></p>

<p><span class="example-io"><b>输出：</b>8</span></p>

<p><strong>解释：</strong></p>

<p>对于阈值&nbsp;<code>x = 8</code>，逆序对有：</p>

<ol>
    <li><code>(0, 1)</code> 其中&nbsp;<code>nums[0] == 10</code> 和&nbsp;<code>nums[1] == 9</code>。</li>
    <li><code>(0, 2)</code> 其中 <code>nums[0] == 10</code> 和 <code>nums[2] == 9</code>。</li>
    <li><code>(0, 3)</code> 其中 <code>nums[0] == 10</code> 和 <code>nums[3] == 9</code>。</li>
    <li><code>(1, 4)</code> 其中 <code>nums[1] == 9</code> 和 <code>nums[4] == 1</code>。</li>
    <li><code>(2, 4)</code> 其中 <code>nums[2] == 9</code> 和 <code>nums[4] == 1</code>。</li>
    <li><code>(3, 4)</code> 其中 <code>nums[3] == 9</code> 和 <code>nums[4] == 1</code>。</li>
</ol>

<p>如果我们选择小于 8 的任意整数作为阈值，则逆序对的数量少于 <code>k</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= k &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**二分阈值与树状数组**

阈值越大，满足差值条件的逆序对越多。给定阈值 x 时，以当前数 v 为右端的合法前项介于 v+1 和 v+x 之间。

## 解题过程

离散化数值后，从左向右用树状数组查询该闭区间，再插入 v。先检查最大差能否凑齐 k 对，再二分第一个可行阈值。

## TypeScript 答案

```ts
function minThreshold(nums: number[], k: number): number {
    const sorted = [...new Set(nums)].sort((a, b) => a - b);
    function enough(x: number): boolean {
        const tree = new Fenwick(sorted.length);
        let count = 0;
        for (const v of nums) {
            count +=
                tree.prefix(lowerBound(sorted, v + x + 1)) -
                tree.prefix(lowerBound(sorted, v + 1));
            if (count >= k) return true;
            tree.add(lowerBound(sorted, v), 1);
        }
        return count >= k;
    }
    let l = 0,
        r = sorted[sorted.length - 1] - sorted[0];
    if (!enough(r)) return -1;
    while (l < r) {
        const m = Math.floor((l + r) / 2);
        if (enough(m)) r = m;
        else l = m + 1;
    }
    return l;
}
function lowerBound(a: number[], value: number): number {
    let l = 0,
        r = a.length;
    while (l < r) {
        const m = (l + r) >>> 1;
        if (a[m] < value) l = m + 1;
        else r = m;
    }
    return l;
}
class Fenwick {
    private tree: number[];
    constructor(n: number) {
        this.tree = Array(n + 1).fill(0);
    }
    add(i: number, delta: number): void {
        for (i++; i < this.tree.length; i += i & -i) this.tree[i] += delta;
    }
    prefix(end: number): number {
        let sum = 0;
        for (let i = end; i > 0; i -= i & -i) sum += this.tree[i];
        return sum;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3520.Minimum%20Threshold%20for%20Inversion%20Pairs%20Count/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
