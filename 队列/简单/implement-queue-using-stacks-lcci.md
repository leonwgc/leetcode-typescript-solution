# 面试题 03.04. 化栈为队

队列 · 简单　|　[力扣原题](https://leetcode.cn/problems/implement-queue-using-stacks-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>实现一个MyQueue类，该类用两个栈来实现一个队列。</p><br><p><strong>示例：</strong><pre>MyQueue queue = new MyQueue();<br><br>queue.push(1);<br>queue.push(2);<br>queue.peek();  // 返回 1<br>queue.pop();   // 返回 1<br>queue.empty(); // 返回 false</pre></p><br><p><strong>说明：</strong><br><ul><li>你只能使用标准的栈操作 -- 也就是只有 <code>push to top</code>, <code>peek/pop from top</code>, <code>size</code> 和 <code>is empty</code> 操作是合法的。</li><li>你所使用的语言也许不支持栈。你可以使用 list 或者 deque（双端队列）来模拟一个栈，只要是标准的栈操作即可。</li><li>假设所有操作都是有效的 （例如，一个空的队列不会调用 pop 或者 peek 操作）。</li></ul></p>

## 解题思路

**双栈**

栈是后进先出，队列要先进先出。每次入队都把已有元素倒到辅助栈再倒回，正确但使 `push` 成为线性。

入队与出队的次序相反，只需在出队侧再反转一次。为此用 `stk1` 只负责入队，`stk2` 只负责出队；仅当 `stk2` 为空时才把 `stk1` 一次性倒入。

`move` 保证每个元素至多从 `stk1` 迁到 `stk2` 一次，出队与取队首均摊 $O(1)$。判空则看两栈是否都空。

## 解题过程

我们使用两个栈，其中栈 `stk1`用于入队，另一个栈 `stk2` 用于出队。

入队时，直接将元素入栈 $\textit{stk1}$。时间复杂度 $O(1)$。

出队时，先判断栈 $\textit{stk2}$ 是否为空，如果为空，则将栈 $\textit{stk1}$ 中的元素全部出栈并入栈 $\textit{stk2}$，然后再从栈 $\textit{stk2}$ 中出栈一个元素。如果栈 $\textit{stk2}$ 不为空，则直接从栈 $\textit{stk2}$ 中出栈一个元素。均摊时间复杂度 $O(1)$。

获取队首元素时，先判断栈 $\textit{stk2}$ 是否为空，如果为空，则将栈 $\textit{stk1}$ 中的元素全部出栈并入栈 $\textit{stk2}$，然后再从栈 $\textit{stk2}$ 中获取栈顶元素。如果栈 $\textit{stk2}$ 不为空，则直接从栈 $\textit{stk2}$ 中获取栈顶元素。均摊时间复杂度 $O(1)$。

判断队列是否为空时，只要判断两个栈是否都为空即可。时间复杂度 $O(1)$。

## TypeScript 答案

```ts
class MyQueue {
    stk1: number[];
    stk2: number[];

    constructor() {
        this.stk1 = [];
        this.stk2 = [];
    }

    push(x: number): void {
        this.stk1.push(x);
    }

    pop(): number {
        this.move();
        return this.stk2.pop();
    }

    peek(): number {
        this.move();
        return this.stk2.at(-1);
    }

    empty(): boolean {
        return !this.stk1.length && !this.stk2.length;
    }

    move(): void {
        if (!this.stk2.length) {
            while (this.stk1.length) {
                this.stk2.push(this.stk1.pop()!);
            }
        }
    }
}

/**
 * Your MyQueue object will be instantiated and called as such:
 * var obj = new MyQueue()
 * obj.push(x)
 * var param_2 = obj.pop()
 * var param_3 = obj.peek()
 * var param_4 = obj.empty()
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/03.04.Implement%20Queue%20using%20Stacks/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
