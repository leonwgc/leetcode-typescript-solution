# 面试题 10.10. 数字流的秩

树状数组 · 中等　|　[力扣原题](https://leetcode.cn/problems/rank-from-stream-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>假设你正在读取一串整数。每隔一段时间，你希望能找出数字 x 的秩(小于或等于 x 的值的个数)。请实现数据结构和算法来支持这些操作，也就是说：</p>

<p>实现 <code>track(int x)</code>&nbsp;方法，每读入一个数字都会调用该方法；</p>

<p>实现 <code>getRankOfNumber(int x)</code> 方法，返回小于或等于 x 的值的个数。</p>

<p><strong>注意：</strong>本题相对原题稍作改动</p>

<p><strong>示例:</strong></p>

<pre><strong>输入:</strong>
[&quot;StreamRank&quot;, &quot;getRankOfNumber&quot;, &quot;track&quot;, &quot;getRankOfNumber&quot;]
[[], [1], [0], [0]]
<strong>输出:
</strong>[null,0,null,1]
</pre>

<p><strong>提示：</strong></p>

<ul>
    <li><code>x &lt;= 50000</code></li>
    <li><code>track</code>&nbsp;和&nbsp;<code>getRankOfNumber</code> 方法的调用次数均不超过 2000 次</li>
</ul>

## 解题思路

**树状数组**

数据流中查询「有多少个数 $\le x$」。每次排序或扫描已插入元素，单次查询线性，跟不上多次询问。

值域不超过约 $5\times 10^4$，前缀计数可用树状数组在 $O(\log U)$ 内更新与查询。

`track` 对 $x+1$ 做 $+1$（下标从 $1$ 起）；`getRankOfNumber` 查询 $[1,x+1]$ 的和。树状数组长度取 $50010$ 覆盖题目范围。

## 解题过程

我们可以使用树状数组维护添加过的数字中，有多少个数字小于等于当前数字。

我们创建一个长度为 $50010$ 的树状数组，对于 `track` 方法，我们将当前数字加一，添加到树状数组中，对于 `getRankOfNumber` 方法，我们直接查询树状数组中小于等于 $x + 1$ 的数字个数。

时间复杂度方面，树状数组的更新和查询操作的时间复杂度均为 $O(\log n)$，其中 $n$ 为树状数组的长度。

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
        for (; x <= this.n; x += x & -x) {
            this.c[x] += delta;
        }
    }

    query(x: number): number {
        let s = 0;
        for (; x > 0; x -= x & -x) {
            s += this.c[x];
        }
        return s;
    }
}

class StreamRank {
    private tree: BinaryIndexedTree = new BinaryIndexedTree(50010);

    constructor() {}

    track(x: number): void {
        this.tree.update(x + 1, 1);
    }

    getRankOfNumber(x: number): number {
        return this.tree.query(x + 1);
    }
}

/**
 * Your StreamRank object will be instantiated and called as such:
 * var obj = new StreamRank()
 * obj.track(x)
 * var param_2 = obj.getRankOfNumber(x)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/10.10.Rank%20from%20Stream/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
