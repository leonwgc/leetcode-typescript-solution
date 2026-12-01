# LCR 041. 数据流中的移动平均值

数据流 · 简单　|　[力扣原题](https://leetcode.cn/problems/qIsx9U/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数据流和一个窗口大小，根据该滑动窗口的大小，计算滑动窗口里所有数字的平均值。</p>

<p>实现 <code>MovingAverage</code> 类：</p>

<ul>
    <li><code>MovingAverage(int size)</code> 用窗口大小 <code>size</code> 初始化对象。</li>
    <li><code>double next(int val)</code>&nbsp;成员函数 <code>next</code>&nbsp;每次调用的时候都会往滑动窗口增加一个整数，请计算并返回数据流中最后 <code>size</code> 个值的移动平均值，即滑动窗口里所有数字的平均值。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
inputs = [&quot;MovingAverage&quot;, &quot;next&quot;, &quot;next&quot;, &quot;next&quot;, &quot;next&quot;]
inputs = [[3], [1], [10], [3], [5]]
<strong>输出：</strong>
[null, 1.0, 5.5, 4.66667, 6.0]

<strong>解释：</strong>
MovingAverage movingAverage = new MovingAverage(3);
movingAverage.next(1); // 返回 1.0 = 1 / 1
movingAverage.next(10); // 返回 5.5 = (1 + 10) / 2
movingAverage.next(3); // 返回 4.66667 = (1 + 10 + 3) / 3
movingAverage.next(5); // 返回 6.0 = (10 + 3 + 5) / 3
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= size &lt;= 1000</code></li>
    <li><code>-10<sup>5</sup> &lt;= val &lt;= 10<sup>5</sup></code></li>
    <li>最多调用 <code>next</code> 方法 <code>10<sup>4</sup></code> 次</li>
</ul>

<p>&nbsp;</p>

<p><meta charset="UTF-8" />注意：本题与主站 346&nbsp;题相同：&nbsp;<a href="https://leetcode.cn/problems/moving-average-from-data-stream/">https://leetcode.cn/problems/moving-average-from-data-stream/</a></p>

## 解题思路

**定长滑动窗口**

平均值只依赖最近 size 个值，循环数组可复用最老的位置。

## 解题过程

新值到来时从总和中减去将被覆盖的值，加上新值。窗口尚未装满时用当前元素数作分母。

## TypeScript 答案

```ts
class MovingAverage {
    private values: number[];
    private pos = 0;
    private count = 0;
    private sum = 0;
    constructor(private size: number) {
        this.values = Array(size).fill(0);
    }
    next(val: number): number {
        this.sum += val - this.values[this.pos];
        this.values[this.pos] = val;
        this.pos = (this.pos + 1) % this.size;
        this.count = Math.min(this.count + 1, this.size);
        return this.sum / this.count;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof2/%E5%89%91%E6%8C%87%20Offer%20II%20041.%20%E6%BB%91%E5%8A%A8%E7%AA%97%E5%8F%A3%E7%9A%84%E5%B9%B3%E5%9D%87%E5%80%BC/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
