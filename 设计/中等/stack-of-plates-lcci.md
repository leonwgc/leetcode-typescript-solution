# 面试题 03.03. 堆盘子

设计 · 中等　|　[力扣原题](https://leetcode.cn/problems/stack-of-plates-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>堆盘子。设想有一堆盘子，堆太高可能会倒下来。因此，在现实生活中，盘子堆到一定高度时，我们就会另外堆一堆盘子。请实现数据结构<code>SetOfStacks</code>，模拟这种行为。<code>SetOfStacks</code>应该由多个栈组成，并且在前一个栈填满时新建一个栈。此外，<code>SetOfStacks.push()</code>和<code>SetOfStacks.pop()</code>应该与普通栈的操作方法相同（也就是说，pop()返回的值，应该跟只有一个栈时的情况一样）。 进阶：实现一个<code>popAt(int index)</code>方法，根据指定的子栈，执行pop操作。</p>
<p>当某个栈为空时，应当删除该栈。当栈中没有元素或不存在该栈时，<code>pop</code>，<code>popAt</code>&nbsp;应返回 -1.</p>
<p><strong>示例1:</strong></p>
<pre><strong> 输入</strong>：
[&quot;StackOfPlates&quot;, &quot;push&quot;, &quot;push&quot;, &quot;popAt&quot;, &quot;pop&quot;, &quot;pop&quot;]
[[1], [1], [2], [1], [], []]
<strong> 输出</strong>：
[null, null, null, 2, 1, -1]
</pre>
<p><strong>示例2:</strong></p>
<pre><strong> 输入</strong>：
[&quot;StackOfPlates&quot;, &quot;push&quot;, &quot;push&quot;, &quot;push&quot;, &quot;popAt&quot;, &quot;popAt&quot;, &quot;popAt&quot;]
[[2], [1], [2], [3], [0], [0], [0]]
<strong> 输出</strong>：
[null, null, null, null, 2, 1, 3]
</pre>

## 解题思路

**模拟**

容量为 $\textit{cap}$ 的栈满后要新开一叠，并支持按叠弹出。用一维数组手动切分边界，下标计算易错，且中间一叠变空后的收缩不自然。

把「若干有界栈」直接建成栈的列表： $\textit{stk}[-1]$ 为当前叠。

$\textit{push}$ 在末叠满时追加空列表再压入； $\textit{pop}$ 委托 $\textit{popAt}$ 最后一叠； $\textit{popAt}$ 弹出指定叠，空则从列表删除以免留下空洞。 $\textit{cap}=0$ 时拒绝一切压入。

## 解题过程

我们可以使用一个栈列表 $\textit{stk}$ 来模拟这个过程，初始时 $\textit{stk}$ 为空。

- 当调用 $\textit{push}$ 方法时，如果 $\textit{cap}$ 为 0，直接返回。否则，如果 $\textit{stk}$ 为空或者 $\textit{stk}$ 的最后一个栈的长度大于等于 $\textit{cap}$，则新建一个栈。然后将元素 $\textit{val}$ 加入到 $\textit{stk}$ 的最后一个栈中。时间复杂度为 $O(1)$。
- 当调用 $\textit{pop}$ 方法时，返回 $\textit{popAt}(|\textit{stk}| - 1)$ 的结果。时间复杂度 $O(1)$。
- 当调用 $\textit{popAt}$ 方法时，如果 $\textit{index}$ 不在 $[0, |\textit{stk}|)$ 范围内，返回 -1。否则，返回 $\textit{stk}[\textit{index}]$ 的栈顶元素，并将其弹出。如果弹出后 $\textit{stk}[\textit{index}]$ 为空，将其从 $\textit{stk}$ 中删除。时间复杂度 $O(1)$。

空间复杂度 $O(n)$。其中 $n$ 为元素个数。

## TypeScript 答案

```ts
class StackOfPlates {
    private cap: number;
    private stacks: number[][];
    constructor(cap: number) {
        this.cap = cap;
        this.stacks = [];
    }
    push(val: number): void {
        if (this.cap === 0) {
            return;
        }
        const n = this.stacks.length;
        const stack = this.stacks[n - 1];
        if (stack == null || stack.length === this.cap) {
            this.stacks.push([val]);
        } else {
            stack.push(val);
        }
    }
    pop(): number {
        const n = this.stacks.length;
        if (n === 0) {
            return -1;
        }
        const stack = this.stacks[n - 1];
        const res = stack.pop();
        if (stack.length === 0) {
            this.stacks.pop();
        }
        return res;
    }
    popAt(index: number): number {
        if (index >= this.stacks.length) {
            return -1;
        }
        const stack = this.stacks[index];
        const res = stack.pop();
        if (stack.length === 0) {
            this.stacks.splice(index, 1);
        }
        return res;
    }
}
/**
 * Your StackOfPlates object will be instantiated and called as such:
 * var obj = new StackOfPlates(cap)
 * obj.push(val)
 * var param_2 = obj.pop()
 * var param_3 = obj.popAt(index)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/03.03.Stack%20of%20Plates/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
