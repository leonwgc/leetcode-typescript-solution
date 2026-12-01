# 346. 数据流中的移动平均值

队列 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/moving-average-from-data-stream/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数据流和一个窗口大小，根据该滑动窗口的大小，计算其所有整数的移动平均值。</p>

<p>实现 <code>MovingAverage</code> 类：</p>

<ul>
    <li><code>MovingAverage(int size)</code> 用窗口大小 <code>size</code> 初始化对象。</li>
    <li><code>double next(int val)</code> 计算并返回数据流中最后 <code>size</code> 个值的移动平均值。</li>
</ul>

<p> </p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["MovingAverage", "next", "next", "next", "next"]
[[3], [1], [10], [3], [5]]
<strong>输出：</strong>
[null, 1.0, 5.5, 4.66667, 6.0]

<strong>解释：</strong>
MovingAverage movingAverage = new MovingAverage(3);
movingAverage.next(1); // 返回 1.0 = 1 / 1
movingAverage.next(10); // 返回 5.5 = (1 + 10) / 2
movingAverage.next(3); // 返回 4.66667 = (1 + 10 + 3) / 3
movingAverage.next(5); // 返回 6.0 = (10 + 3 + 5) / 3
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= size <= 1000</code></li>
    <li><code>-10<sup>5</sup> <= val <= 10<sup>5</sup></code></li>
    <li>最多调用 <code>next</code> 方法 <code>10<sup>4</sup></code> 次</li>
</ul>

## 解题思路

**队列**

循环数组需手写取模。队列保存窗口：满则弹出队首并减和，再入队新值。语义相同，实现更直观。

## 解题过程

我们可以使用一个队列 $q$ 来存储最后 $\textit{size}$ 个元素，同时用一个变量 $s$ 来记录这 $\textit{size}$ 个元素的和。

在调用 $\textit{next}$ 函数时，我们首先判断队列 $q$ 的长度是否等于 $\textit{size}$，如果等于 $\textit{size}$，则将队列 $q$ 的头部元素出队，并且更新 $s$ 的值。然后将 $\textit{val}$ 入队，并且更新 $s$ 的值。最后返回 $\frac{s}{\textit{len}(q)}$ 的值即可。

时间复杂度 $O(1)$，空间复杂度 $O(n)$。其中 $n$ 是题目给定的整数 $\textit{size}$。

## TypeScript 答案

```ts
class MovingAverage {
    private q: number[] = [];
    private s: number = 0;
    private n: number;

    constructor(size: number) {
        this.n = size;
    }

    next(val: number): number {
        if (this.q.length === this.n) {
            this.s -= this.q.shift()!;
        }
        this.q.push(val);
        this.s += val;
        return this.s / this.q.length;
    }
}

/**
 * Your MovingAverage object will be instantiated and called as such:
 * var obj = new MovingAverage(size)
 * var param_1 = obj.next(val)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0346.Moving%20Average%20from%20Data%20Stream/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
