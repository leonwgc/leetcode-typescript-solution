# LCR 184. 设计自助结算系统

单调队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/dui-lie-de-zui-da-zhi-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>请设计一个自助结账系统，该系统需要通过一个队列来模拟顾客通过购物车的结算过程，需要实现的功能有：</p>

<ul>
    <li><code>get_max()</code>：获取结算商品中的最高价格，如果队列为空，则返回 -1</li>
    <li><code>add(value)</code>：将价格为 <code>value</code> 的商品加入待结算商品队列的尾部</li>
    <li><code>remove()</code>：移除第一个待结算的商品价格，如果队列为空，则返回 -1</li>
</ul>

<p>注意，为保证该系统运转高效性，以上函数的均摊时间复杂度均为 O(1)</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
输入:
["Checkout","add","add","get_max","remove","get_max"]
[[],[4],[7],[],[],[]]

输出: [null,null,null,7,4,7]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
输入:
["Checkout","remove","get_max"]
[[],[],[]]

输出: [null,-1,-1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= get_max, add, remove 的总操作数&nbsp;&lt;= 10000</code></li>
    <li><code>1 &lt;= value &lt;= 10^5</code></li>
</ul>

<p>&nbsp;</p>

## 解题思路

**双队列**

普通队列取最大需扫描。与滑动窗口类似，另维护单调递减队列：入队时弹出队尾较小值，出队时若队头等于出队元素则同步弹出。

`get_max` 读单调队列队头，空则返回 $-1$。

## 解题过程

我们维护两个队列 $q_1$ 和 $q_2$，其中 $q_1$ 用于存储所有元素，而 $q_2$ 用于存储当前队列中的最大值。

当获取队列中的最大值时，如果队列 $q_2$ 不为空，则队列中的最大值即为 $q_2$ 的队首元素；否则队列为空，返回 $-1$。

当向队列中添加元素时，我们需要将 $q_2$ 弹出所有队尾元素小于当前元素的元素，然后将当前元素添加到 $q_2$ 的队尾，最后将当前元素添加到 $q_1$ 的队尾。

当从队列中弹出元素时，如果 $q_1$ 为空，则返回 $-1$；否则，如果 $q_1$ 的队首元素等于 $q_2$ 的队首元素，则将 $q_2$ 的队首元素弹出，然后将 $q_1$ 的队首元素弹出；否则，只将 $q_1$ 的队首元素弹出。

以上操作的时间复杂度均为 $O(1)$，空间复杂度为 $O(n)$。其中 $n$ 为队列中的元素个数。

## TypeScript 答案

```ts
class Checkout {
    private queue: number[];
    private deque: number[];

    constructor() {
        this.queue = [];
        this.deque = [];
    }

    get_max(): number {
        return this.deque[0] ?? -1;
    }

    add(value: number): void {
        this.queue.push(value);
        while (this.deque.length !== 0 && this.deque[this.deque.length - 1] < value) {
            this.deque.pop();
        }
        this.deque.push(value);
    }

    remove(): number {
        const res = this.queue.shift();
        if (res === this.deque[0]) {
            this.deque.shift();
        }
        return res ?? -1;
    }
}

/**
 * Your Checkout object will be instantiated and called as such:
 * var obj = new Checkout()
 * var param_1 = obj.get_max()
 * obj.add(value)
 * var param_3 = obj.remove()
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9859%20-%20II.%20%E9%98%9F%E5%88%97%E7%9A%84%E6%9C%80%E5%A4%A7%E5%80%BC/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
