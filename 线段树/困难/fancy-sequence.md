# 1622. 奇妙序列

线段树 · 困难　|　[力扣原题](https://leetcode.cn/problems/fancy-sequence/)　|　[返回本类目录](../README.md)

## 题目

<p>请你实现三个 API <code>append</code>，<code>addAll</code> 和 <code>multAll</code> 来实现奇妙序列。</p>

<p>请实现 <code>Fancy</code> 类 ：</p>

<ul>
    <li><code>Fancy()</code> 初始化一个空序列对象。</li>
    <li><code>void append(val)</code> 将整数 <code>val</code> 添加在序列末尾。</li>
    <li><code>void addAll(inc)</code> 将所有序列中的现有数值都增加 <code>inc</code> 。</li>
    <li><code>void multAll(m)</code> 将序列中的所有现有数值都乘以整数 <code>m</code> 。</li>
    <li><code>int getIndex(idx)</code> 得到下标为 <code>idx</code> 处的数值（下标从 0 开始），并将结果对 <code>10<sup>9</sup> + 7</code> 取余。如果下标大于等于序列的长度，请返回 <code>-1</code> 。</li>
</ul>

<p> </p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["Fancy", "append", "addAll", "append", "multAll", "getIndex", "addAll", "append", "multAll", "getIndex", "getIndex", "getIndex"]
[[], [2], [3], [7], [2], [0], [3], [10], [2], [0], [1], [2]]
<strong>输出：</strong>
[null, null, null, null, null, 10, null, null, null, 26, 34, 20]

<strong>解释：</strong>
Fancy fancy = new Fancy();
fancy.append(2);   // 奇妙序列：[2]
fancy.addAll(3);   // 奇妙序列：[2+3] -> [5]
fancy.append(7);   // 奇妙序列：[5, 7]
fancy.multAll(2);  // 奇妙序列：[5*2, 7*2] -> [10, 14]
fancy.getIndex(0); // 返回 10
fancy.addAll(3);   // 奇妙序列：[10+3, 14+3] -> [13, 17]
fancy.append(10);  // 奇妙序列：[13, 17, 10]
fancy.multAll(2);  // 奇妙序列：[13*2, 17*2, 10*2] -> [26, 34, 20]
fancy.getIndex(0); // 返回 26
fancy.getIndex(1); // 返回 34
fancy.getIndex(2); // 返回 20
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= val, inc, m <= 100</code></li>
    <li><code>0 <= idx <= 10<sup>5</sup></code></li>
    <li>总共最多会有 <code>10<sup>5</sup></code> 次对 <code>append</code>，<code>addAll</code>，<code>multAll</code> 和 <code>getIndex</code> 的调用。</li>
</ul>

## 解题思路

**线段树**

题目要在序列末尾不断加入新数，还要对当前所有数一起做加法或乘法，再查某一个位置。操作最多 $10^5$ 次，每次把整个序列扫一遍会超时。

加法和乘法都作用在「已经加入的那一段」上，查询又只问一个点，可以用线段树来做区间修改。每个结点记下这段的和，以及还没传给子结点的乘法和加法；真正往下走时再传下去。

序列最长 $10^5$，按 $[1,10^5]$ 动态开点即可。`append` 改一个点，`addAll` 和 `multAll` 改当前前缀，`getIndex` 查一个点，答案对 $10^9+7$ 取模。

## 解题过程

根据题目描述，`append` 在序列末尾加入一个数，`addAll` 给当前所有数加上同一个值，`multAll` 给当前所有数乘上同一个值，`getIndex` 查询某个位置的数。这就是区间加、区间乘和单点查询，可以用线段树维护。

我们给每个结点记录以下信息：

- `v`：这个区间里所有数的和；
- `mul`：还没下传给子结点的乘法，初始为 $1$；
- `add`：还没下传给子结点的加法，初始为 $0$。

这两个标记的含义是：区间里每个数都要先乘上 `mul`，再加上 `add`。如果同一段上先后做了两次修改，不必真的改到叶子，可以把标记合并成一次。设第一次是「乘 $m_1$ 再加 $a_1$」，第二次是「乘 $m_2$ 再加 $a_2$」，那么：

$$
(x \cdot m_1 + a_1)\cdot m_2 + a_2 = x\cdot (m_1 m_2) + (a_1 m_2 + a_2)
$$

也就是新的乘法是 $m_1 m_2$，新的加法是 $a_1 m_2 + a_2$。

因此，给一段乘上 $m$ 时，结点的 `v`、`mul`、`add` 都乘上 $m$；给一段加上 $\textit{inc}$ 时，`v` 加上「区间长度 $\times \textit{inc}$」，`add` 加上 $\textit{inc}$。下传给左右儿子时，按同样的规则先乘后加。代码里把加和乘写成同一次操作：只加相当于「乘 $1$ 再加 $\textit{inc}$」，只乘相当于「乘 $m$ 再加 $0$」。

下标从 $1$ 开始，序列长度不超过 $10^5$，我们按 $[1,10^5]$ 动态开点（用到某个结点时再创建）。`append` 时先让 $n$ 加一，再在位置 $n$ 上加上 $\textit{val}$；`addAll` 和 `multAll` 修改区间 $[1,n]$；`getIndex` 查询位置 $\textit{idx}+1$。所有运算对 $10^9+7$ 取模。

时间复杂度 $O(m \log n)$，空间复杂度 $O(m \log n)$。其中 $m$ 为操作次数， $n$ 为序列长度的上界 $10^5$。

## TypeScript 答案

```ts
const mod = BigInt(1e9 + 7);

class Node {
    left: Node | null = null;
    right: Node | null = null;
    l: number;
    r: number;
    mid: number;
    v = 0n;
    add = 0n;
    mul = 1n;

    constructor(l: number, r: number) {
        this.l = l;
        this.r = r;
        this.mid = (l + r) >> 1;
    }
}

class SegmentTree {
    root = new Node(1, 1e5 + 1);

    modify(l: number, r: number, mul: bigint, add: bigint, node = this.root): void {
        if (l > r) {
            return;
        }
        if (node.l >= l && node.r <= r) {
            this.apply(node, mul, add);
            return;
        }
        this.pushdown(node);
        if (l <= node.mid) {
            this.modify(l, r, mul, add, node.left!);
        }
        if (r > node.mid) {
            this.modify(l, r, mul, add, node.right!);
        }
        this.pushup(node);
    }

    query(l: number, r: number, node = this.root): bigint {
        if (l > r) {
            return 0n;
        }
        if (node.l >= l && node.r <= r) {
            return node.v;
        }
        this.pushdown(node);
        let v = 0n;
        if (l <= node.mid) {
            v = (v + this.query(l, r, node.left!)) % mod;
        }
        if (r > node.mid) {
            v = (v + this.query(l, r, node.right!)) % mod;
        }
        return v;
    }

    apply(node: Node, mul: bigint, add: bigint): void {
        node.v = (node.v * mul + BigInt(node.r - node.l + 1) * add) % mod;
        node.add = (node.add * mul + add) % mod;
        node.mul = (node.mul * mul) % mod;
    }

    pushup(node: Node): void {
        node.v = (node.left!.v + node.right!.v) % mod;
    }

    pushdown(node: Node): void {
        node.left ??= new Node(node.l, node.mid);
        node.right ??= new Node(node.mid + 1, node.r);
        if (node.add !== 0n || node.mul !== 1n) {
            this.apply(node.left, node.mul, node.add);
            this.apply(node.right, node.mul, node.add);
            node.add = 0n;
            node.mul = 1n;
        }
    }
}

class Fancy {
    private n = 0;
    private tree = new SegmentTree();

    append(val: number): void {
        this.n++;
        this.tree.modify(this.n, this.n, 1n, BigInt(val));
    }

    addAll(inc: number): void {
        this.tree.modify(1, this.n, 1n, BigInt(inc));
    }

    multAll(m: number): void {
        this.tree.modify(1, this.n, BigInt(m), 0n);
    }

    getIndex(idx: number): number {
        return idx >= this.n ? -1 : Number(this.tree.query(idx + 1, idx + 1));
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1622.Fancy%20Sequence/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
