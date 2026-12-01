# 3510. 移除最小数对使数组有序 II

堆（优先队列） · 困难　|　[力扣原题](https://leetcode.cn/problems/minimum-pair-removal-to-sort-array-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个数组 <code>nums</code>，你可以执行以下操作任意次数：</p>

<ul>
    <li>选择 <strong>相邻&nbsp;</strong>元素对中 <strong>和最小</strong> 的一对。如果存在多个这样的对，选择最左边的一个。</li>
    <li>用它们的和替换这对元素。</li>
</ul>

<p>返回将数组变为&nbsp;<strong>非递减&nbsp;</strong>所需的&nbsp;<strong>最小操作次数&nbsp;</strong>。</p>

<p>如果一个数组中每个元素都大于或等于它前一个元素（如果存在的话），则称该数组为<strong>非递减</strong>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [5,2,3,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>元素对 <code>(3,1)</code> 的和最小，为 4。替换后&nbsp;<code>nums = [5,2,4]</code>。</li>
    <li>元素对 <code>(2,4)</code> 的和为 6。替换后&nbsp;<code>nums = [5,6]</code>。</li>
</ul>

<p>数组 <code>nums</code> 在两次操作后变为非递减。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,2]</span></p>

<p><strong>输出：</strong> <span class="example-io">0</span></p>

<p><strong>解释：</strong></p>

<p>数组 <code>nums</code> 已经是非递减的。</p>
</div>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>-10<sup>9</sup> &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**双向链表与最小堆**

用链表维护仍存活的相邻关系，用堆按相邻和及左端原下标排序。同时维护逆序相邻对数量，降至零即可停止。

## 解题过程

合并前扣除周围旧边的逆序贡献，用左节点保存和并删除右节点。补回新边贡献与堆记录，用版本号和邻接关系过滤失效候选。

## TypeScript 答案

```ts
function minimumPairRemoval(nums: number[]): number {
    const a = nums.slice(),
        n = a.length,
        prev = a.map((_, i) => i - 1),
        next = a.map((_, i) => (i + 1 < n ? i + 1 : -1)),
        ver = Array<number>(n).fill(0);
    type Edge = { i: number; j: number; v: number; w: number; sum: number };
    const heap = new BinaryHeap<Edge>((x, y) => (x.sum !== y.sum ? x.sum < y.sum : x.i < y.i));
    const inv = (i: number, j: number) => Number(i >= 0 && j >= 0 && a[i] > a[j]);
    function enqueue(i: number) {
        if (i < 0 || next[i] < 0) return;
        const j = next[i];
        heap.push({ i, j, v: ver[i], w: ver[j], sum: a[i] + a[j] });
    }
    let bad = 0,
        steps = 0;
    for (let i = 0; i < n - 1; i++) {
        bad += inv(i, i + 1);
        enqueue(i);
    }
    while (bad) {
        const e = heap.pop(),
            { i, j } = e;
        if (ver[i] !== e.v || ver[j] !== e.w || next[i] !== j) continue;
        const l = prev[i],
            r = next[j];
        bad -= inv(l, i) + inv(i, j) + inv(j, r);
        a[i] = e.sum;
        ver[i]++;
        ver[j]++;
        next[i] = r;
        next[j] = -1;
        if (r >= 0) prev[r] = i;
        bad += inv(l, i) + inv(i, r);
        enqueue(l);
        enqueue(i);
        steps++;
    }
    return steps;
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3510.Minimum%20Pair%20Removal%20to%20Sort%20Array%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
