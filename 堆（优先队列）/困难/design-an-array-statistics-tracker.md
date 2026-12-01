# 3369. 设计数组统计跟踪器

堆（优先队列） · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/design-an-array-statistics-tracker/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个数据结构来跟踪它其中的值，并回答一些有关其平均值、中位数和众数的询问。</p>

<p>实现&nbsp;<code>StatisticsTracker</code> 类。</p>

<ul>
    <li><code>StatisticsTracker()</code>：用空数组初始化&nbsp;<code>StatisticsTracker</code>&nbsp;对象。</li>
    <li><code>void addNumber(int number)</code>：将&nbsp;<code>number</code>&nbsp;添加到数据结构中。</li>
    <li><code>void removeFirstAddedNumber()</code>：从数据结构删除最早添加的数字。</li>
    <li><code>int getMean()</code>：返回数据结构中数字向下取整的 <strong>平均值</strong>。</li>
    <li><code>int getMedian()</code>：返回数据结构中数字的 <strong>中位数</strong>。</li>
    <li><code>int getMode()</code>：返回数据结构中数字的 <strong>众数</strong>。如果有多个众数，返回最小的那个。</li>
</ul>

<p><b>注意：</b></p>

<ul>
    <li>数组的 <strong>平均值</strong> 是所有值的和除以数组中值的数量。</li>
    <li>数组的 <strong>中位数</strong> 是在非递减顺序排序后数组的中间元素。如果中位数有两个选择，则取两个值中较大的一个。</li>
    <li>数组的 <strong>众数</strong>&nbsp;是数组中出现次数最多的元素。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><br />
<span class="example-io">["StatisticsTracker", "addNumber", "addNumber", "addNumber", "addNumber", "getMean", "getMedian", "getMode", "removeFirstAddedNumber", "getMode"]<br />
[[], [4], [4], [2], [3], [], [], [], [], []]</span></p>

<p><strong>输出：</strong><br />
<span class="example-io">[null, null, null, null, null, 3, 4, 4, null, 2] </span></p>

<p><strong>解释：</strong></p>
StatisticsTracker statisticsTracker = new StatisticsTracker();<br />
statisticsTracker.addNumber(4); // 现在数据结构中有 [4]<br />
statisticsTracker.addNumber(4); // 现在数据结构中有 [4, 4]<br />
statisticsTracker.addNumber(2); // 现在数据结构中有 [4, 4, 2]<br />
statisticsTracker.addNumber(3); // 现在数据结构中有 [4, 4, 2, 3]<br />
statisticsTracker.getMean(); // return 3<br />
statisticsTracker.getMedian(); // return 4<br />
statisticsTracker.getMode(); // return 4<br />
statisticsTracker.removeFirstAddedNumber(); // 现在数据结构中有 [4, 2, 3]<br />
statisticsTracker.getMode(); // return 2</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><br />
<span class="example-io">["StatisticsTracker", "addNumber", "addNumber", "getMean", "removeFirstAddedNumber", "addNumber", "addNumber", "removeFirstAddedNumber", "getMedian", "addNumber", "getMode"]<br />
[[], [9], [5], [], [], [5], [6], [], [], [8], []]</span></p>

<p><strong>输出：</strong><br />
<span class="example-io">[null, null, null, 7, null, null, null, null, 6, null, 5] </span></p>

<p><strong>解释：</strong></p>
StatisticsTracker statisticsTracker = new StatisticsTracker();<br />
statisticsTracker.addNumber(9); // 现在数据结构中有 [9]<br />
statisticsTracker.addNumber(5); // 现在数据结构中有 [9, 5]<br />
statisticsTracker.getMean(); // return 7<br />
statisticsTracker.removeFirstAddedNumber(); // 现在数据结构中有 [5]<br />
statisticsTracker.addNumber(5); // 现在数据结构中有 [5, 5]<br />
statisticsTracker.addNumber(6); // 现在数据结构中有 [5, 5, 6]<br />
statisticsTracker.removeFirstAddedNumber(); // 现在数据结构中有 [5, 6]<br />
statisticsTracker.getMedian(); // return 6<br />
statisticsTracker.addNumber(8); // 现在数据结构中有 [5, 6, 8]<br />
statisticsTracker.getMode(); // return 5</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= number &lt;= 10<sup>9</sup></code></li>
    <li><code>addNumber</code>，<code>removeFirstAddedNumber</code>，<code>getMean</code>，<code>getMedian</code>&nbsp;和&nbsp;<code>getMode</code>&nbsp;的总调用次数最多为&nbsp;<code>10<sup>5</sup></code>。</li>
    <li><code>removeFirstAddedNumber</code>，<code>getMean</code>，<code>getMedian</code>&nbsp;和&nbsp;<code>getMode</code>&nbsp;只会在数据结构中至少有一个元素时被调用。</li>
</ul>

## 解题思路

**顺序统计与频率堆**

队列决定移除次序，顺序统计树按排名取得中位数，频率堆按出现次数降序及数值升序提供众数。

## 解题过程

每次增删同步更新总和、树和频数。频数改变时写入新堆记录，查询众数前清除旧记录。用相邻排名前缀和之差取得偏上的中位数。

## TypeScript 答案

```ts
class StatisticsTracker {
    private queue: number[] = [];
    private head = 0;
    private sum = 0;
    private ordered = new OrderedNumbers();
    private counts = new Map<number, number>();
    private h = new BinaryHeap<[number, number]>((a, b) =>
        a[1] !== b[1] ? a[1] > b[1] : a[0] < b[0],
    );
    private update(v: number, d: number): void {
        const n = (this.counts.get(v) ?? 0) + d;
        this.counts.set(v, n);
        if (n) this.h.push([v, n]);
        this.sum += v * d;
    }
    addNumber(v: number): void {
        this.queue.push(v);
        this.ordered.add(v);
        this.update(v, 1);
    }
    removeFirstAddedNumber(): void {
        const v = this.queue[this.head++];
        this.ordered.remove(v);
        this.update(v, -1);
    }
    getMean(): number {
        return Math.floor(this.sum / (this.queue.length - this.head));
    }
    getMedian(): number {
        const k = Math.floor((this.queue.length - this.head) / 2);
        return this.ordered.prefix(k + 1) - this.ordered.prefix(k);
    }
    getMode(): number {
        while (this.counts.get(this.h.peek()[0]) !== this.h.peek()[1]) this.h.pop();
        return this.h.peek()[0];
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
class RankNode {
    left: RankNode | null = null;
    right: RankNode | null = null;
    priority = Math.random();
    count = 1;
    size = 1;
    sum: number;
    constructor(public value: number) {
        this.sum = value;
    }
}
class OrderedNumbers {
    private root: RankNode | null = null;
    private refresh(t: RankNode): RankNode {
        t.size = t.count + (t.left?.size ?? 0) + (t.right?.size ?? 0);
        t.sum = t.value * t.count + (t.left?.sum ?? 0) + (t.right?.sum ?? 0);
        return t;
    }
    private join(a: RankNode | null, b: RankNode | null): RankNode | null {
        if (!a || !b) return a ?? b;
        if (a.priority > b.priority) {
            a.right = this.join(a.right, b);
            return this.refresh(a);
        }
        b.left = this.join(a, b.left);
        return this.refresh(b);
    }
    private update(t: RankNode | null, v: number, delta: number): RankNode | null {
        if (!t) return new RankNode(v);
        if (v === t.value) {
            t.count += delta;
            if (!t.count) return this.join(t.left, t.right);
        } else if (v < t.value) {
            t.left = this.update(t.left, v, delta);
            if (t.left && t.left.priority > t.priority) {
                const high = t.left;
                t.left = high.right;
                high.right = this.refresh(t);
                return this.refresh(high);
            }
        } else {
            t.right = this.update(t.right, v, delta);
            if (t.right && t.right.priority > t.priority) {
                const high = t.right;
                t.right = high.left;
                high.left = this.refresh(t);
                return this.refresh(high);
            }
        }
        return this.refresh(t);
    }
    add(v: number): void {
        this.root = this.update(this.root, v, 1);
    }
    remove(v: number): void {
        this.root = this.update(this.root, v, -1);
    }
    prefix(k: number): number {
        let total = 0,
            t = this.root;
        while (t && k > 0) {
            const left = t.left?.size ?? 0;
            if (k <= left) {
                t = t.left;
                continue;
            }
            const take = Math.min(k - left, t.count);
            total += (t.left?.sum ?? 0) + take * t.value;
            k -= left + take;
            t = t.right;
        }
        return total;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3300-3399/3369.Design%20an%20Array%20Statistics%20Tracker/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
