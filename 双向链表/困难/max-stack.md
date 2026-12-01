# 716. 最大栈

双向链表 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/max-stack/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个最大栈数据结构，既支持栈操作，又支持查找栈中最大元素。</p>

<p>实现 <code>MaxStack</code> 类：</p>

<ul>
    <li><code>MaxStack()</code> 初始化栈对象</li>
    <li><code>void push(int x)</code> 将元素 x 压入栈中。</li>
    <li><code>int pop()</code> 移除栈顶元素并返回这个元素。</li>
    <li><code>int top()</code> 返回栈顶元素，无需移除。</li>
    <li><code>int peekMax()</code> 检索并返回栈中最大元素，无需移除。</li>
    <li><code>int popMax()</code> 检索并返回栈中最大元素，并将其移除。如果有多个最大元素，只要移除 <strong>最靠近栈顶</strong> 的那个。</li>
</ul>

<p> </p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入</strong>
["MaxStack", "push", "push", "push", "top", "popMax", "top", "peekMax", "pop", "top"]
[[], [5], [1], [5], [], [], [], [], [], []]
<strong>输出</strong>
[null, null, null, null, 5, 5, 1, 5, 1, 5]

<strong>解释</strong>
MaxStack stk = new MaxStack();
stk.push(5);   // [<strong>5</strong>] - 5 既是栈顶元素，也是最大元素
stk.push(1);   // [<strong>5</strong>, <strong>1</strong>] - 栈顶元素是 1，最大元素是 5
stk.push(5);   // [5, 1, <strong>5</strong>] - 5 既是栈顶元素，也是最大元素
stk.top();     // 返回 5，[5, 1, <strong>5</strong>] - 栈没有改变
stk.popMax();  // 返回 5，[<strong>5</strong>, <strong>1</strong>] - 栈发生改变，栈顶元素不再是最大元素
stk.top();     // 返回 1，[<strong>5</strong>, <strong>1</strong>] - 栈没有改变
stk.peekMax(); // 返回 5，[<strong>5</strong>, <strong>1</strong>] - 栈没有改变
stk.pop();     // 返回 1，[<strong>5</strong>] - 此操作后，5 既是栈顶元素，也是最大元素
stk.top();     // 返回 5，[<strong>5</strong>] - 栈没有改变
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>-10<sup>7</sup> <= x <= 10<sup>7</sup></code></li>
    <li>最多调用 <code>10<sup>4</sup></code> 次 <code>push</code>、<code>pop</code>、<code>top</code>、<code>peekMax</code> 和 <code>popMax</code></li>
    <li>调用 <code>pop</code>、<code>top</code>、<code>peekMax</code> 或 <code>popMax</code> 时，栈中 <strong>至少存在一个元素</strong></li>
</ul>

<p> </p>

<p><b>进阶：</b> </p>

<ul>
    <li>试着设计解决方案：调用 <code>top</code> 方法的时间复杂度为 <code>O(1)</code> ，调用其他方法的时间复杂度为 <code>O(logn)</code> 。 </li>
</ul>

## 解题思路

**双向链表与最大堆**

链表维护栈顺序，堆按数值和插入序号降序排列。最大值相同则选择最近入栈者。

## 解题过程

普通弹栈从链尾摘除并标记失效。查询堆顶时先清除过期记录，popMax 再从链表摘除同一节点。清除成本分摊到各次删除。

## TypeScript 答案

```ts
class StackEntry {
    prev: StackEntry = this;
    next: StackEntry = this;
    alive = true;
    constructor(
        public value: number,
        public id: number,
    ) {}
}
class MaxStack {
    private root = new StackEntry(0, -1);
    private id = 0;
    private h = new BinaryHeap<StackEntry>((a, b) =>
        a.value !== b.value ? a.value > b.value : a.id > b.id,
    );
    push(x: number): void {
        const e = new StackEntry(x, this.id++);
        e.prev = this.root.prev;
        e.next = this.root;
        e.prev.next = e;
        this.root.prev = e;
        this.h.push(e);
    }
    private unlink(e: StackEntry): number {
        e.alive = false;
        e.prev.next = e.next;
        e.next.prev = e.prev;
        return e.value;
    }
    pop(): number {
        return this.unlink(this.root.prev);
    }
    top(): number {
        return this.root.prev.value;
    }
    peekMax(): number {
        while (!this.h.peek().alive) this.h.pop();
        return this.h.peek().value;
    }
    popMax(): number {
        this.peekMax();
        return this.unlink(this.h.pop());
    }
}
class BinaryHeap<T> {
    private items: T[] = [];
    constructor(private before: (a: T, b: T) => boolean) {}
    get size(): number {
        return this.items.length;
    }
    peek(): T {
        return this.items[0];
    }
    push(value: T): void {
        const a = this.items;
        let i = a.length;
        a.push(value);
        while (i > 0) {
            const p = (i - 1) >> 1;
            if (!this.before(value, a[p])) break;
            a[i] = a[p];
            i = p;
        }
        a[i] = value;
    }
    pop(): T {
        const a = this.items,
            first = a[0],
            last = a.pop()!;
        if (!a.length) return first;
        let i = 0;
        while (i * 2 + 1 < a.length) {
            let j = i * 2 + 1;
            if (j + 1 < a.length && this.before(a[j + 1], a[j])) j++;
            if (!this.before(a[j], last)) break;
            a[i] = a[j];
            i = j;
        }
        a[i] = last;
        return first;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0716.Max%20Stack/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
