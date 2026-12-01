# 307. 区域和检索 - 数组可修改

树状数组 · 中等　|　[力扣原题](https://leetcode.cn/problems/range-sum-query-mutable/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个数组 <code>nums</code> ，请你完成两类查询。</p>

<ol>
    <li>其中一类查询要求 <strong>更新</strong> 数组&nbsp;<code>nums</code>&nbsp;下标对应的值</li>
    <li>另一类查询要求返回数组&nbsp;<code>nums</code>&nbsp;中索引&nbsp;<code>left</code>&nbsp;和索引&nbsp;<code>right</code>&nbsp;之间（&nbsp;<strong>包含&nbsp;</strong>）的nums元素的 <strong>和</strong>&nbsp;，其中&nbsp;<code>left &lt;= right</code></li>
</ol>

<p>实现 <code>NumArray</code> 类：</p>

<ul>
    <li><code>NumArray(int[] nums)</code> 用整数数组 <code>nums</code> 初始化对象</li>
    <li><code>void update(int index, int val)</code> 将 <code>nums[index]</code> 的值 <strong>更新</strong> 为 <code>val</code></li>
    <li><code>int sumRange(int left, int right)</code> 返回数组&nbsp;<code>nums</code>&nbsp;中索引&nbsp;<code>left</code>&nbsp;和索引&nbsp;<code>right</code>&nbsp;之间（&nbsp;<strong>包含&nbsp;</strong>）的nums元素的 <strong>和</strong>&nbsp;（即，<code>nums[left] + nums[left + 1], ..., nums[right]</code>）</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入</strong>：
["NumArray", "sumRange", "update", "sumRange"]
[[[1, 3, 5]], [0, 2], [1, 2], [0, 2]]
<strong>输出</strong>：
[null, 9, null, 8]

<strong>解释</strong>：
NumArray numArray = new NumArray([1, 3, 5]);
numArray.sumRange(0, 2); // 返回 1 + 3 + 5 = 9
numArray.update(1, 2);   // nums = [1,2,5]
numArray.sumRange(0, 2); // 返回 1 + 2 + 5 = 8
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 3 *&nbsp;10<sup>4</sup></code></li>
    <li><code>-100 &lt;= nums[i] &lt;= 100</code></li>
    <li><code>0 &lt;= index &lt; nums.length</code></li>
    <li><code>-100 &lt;= val &lt;= 100</code></li>
    <li><code>0 &lt;= left &lt;= right &lt; nums.length</code></li>
    <li>调用 <code>update</code> 和 <code>sumRange</code> 方法次数不大于&nbsp;<code>3 * 10<sup>4</sup></code>&nbsp;</li>
</ul>

## 解题思路

**树状数组**

相对 303 题，本题需在单点修改后仍能快速求区间和。若每次修改后重建前缀和，或每次询问线性扫描，均无法同时把两类操作压到对数级。

树状数组用低位差分维护前缀和： $\textit{update}$ 沿 $x+=x\&-x$ 向上加增量， $\textit{query}$ 沿 $x-=x\&-x$ 向下取前缀。区间和写成两个前缀之差；修改时先读出旧值再写入差值。构造按位插入即可。

## 解题过程

树状数组，也称作“二叉索引树”（Binary Indexed Tree）或 Fenwick 树。 它可以高效地实现如下两个操作：

1. **单点更新** $\textit{update}(x, \textit{delta})$： 把序列 $x$ 位置的数加上一个值 $\textit{delta}$；
1. **前缀和查询** $\textit{query}(x)$：查询序列 $[1,...x]$ 区间的区间和，即位置 $x$ 的前缀和。

这两个操作的时间复杂度均为 $O(\log n)$。

树状数组最基本的功能就是求比某点 $x$ 小的点的个数（这里的比较是抽象的概念，可以是数的大小、坐标的大小、质量的大小等等）。

对于本题，我们在构造函数中，先创建一个树状数组，然后遍历数组中每个元素的下标 $i$（从 $1$ 开始）和对应的值 $v$，调用 $\textit{update}(i, v)$，即可完成树状数组的初始化。时间复杂度为 $O(n \log n)$。

对于 $\textit{sumRange}(\textit{left}, \textit{right})$，我们可以通过 $\textit{query}(\textit{right} + 1) - \textit{query}(\textit{left})$ 得到区间和。时间复杂度为 $O(\log n)$。

对于 $\textit{update}(\textit{index}, \textit{val})$，我们可以先通过 $\textit{sumRange}(\textit{index}, \textit{index})$ 得到原来的值 $\textit{prev}$，然后调用 $\textit{update}(\textit{index}, \textit{val} - \textit{prev})$，即可完成更新。时间复杂度为 $O(\log n)$。

空间复杂度 $O(n)$。

## TypeScript 答案

```ts
class BinaryIndexedTree {
    private n: number;
    private c: number[];

    constructor(n: number) {
        this.n = n;
        this.c = Array(n + 1).fill(0);
    }

    update(x: number, delta: number): void {
        while (x <= this.n) {
            this.c[x] += delta;
            x += x & -x;
        }
    }

    query(x: number): number {
        let s = 0;
        while (x > 0) {
            s += this.c[x];
            x -= x & -x;
        }
        return s;
    }
}

class NumArray {
    private tree: BinaryIndexedTree;

    constructor(nums: number[]) {
        const n = nums.length;
        this.tree = new BinaryIndexedTree(n);
        for (let i = 0; i < n; ++i) {
            this.tree.update(i + 1, nums[i]);
        }
    }

    update(index: number, val: number): void {
        const prev = this.sumRange(index, index);
        this.tree.update(index + 1, val - prev);
    }

    sumRange(left: number, right: number): number {
        return this.tree.query(right + 1) - this.tree.query(left);
    }
}

/**
 * Your NumArray object will be instantiated and called as such:
 * var obj = new NumArray(nums)
 * obj.update(index,val)
 * var param_2 = obj.sumRange(left,right)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0307.Range%20Sum%20Query%20-%20Mutable/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
