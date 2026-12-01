# 2102. 序列顺序查询

堆（优先队列） · 困难　|　[力扣原题](https://leetcode.cn/problems/sequentially-ordinal-rank-tracker/)　|　[返回本类目录](../README.md)

## 题目

<p>一个观光景点由它的名字&nbsp;<code>name</code> 和景点评分&nbsp;<code>score</code>&nbsp;组成，其中&nbsp;<code>name</code>&nbsp;是所有观光景点中&nbsp;<strong>唯一</strong>&nbsp;的字符串，<code>score</code>&nbsp;是一个整数。景点按照最好到最坏排序。景点评分 <strong>越高</strong>&nbsp;，这个景点越好。如果有两个景点的评分一样，那么 <strong>字典序较小</strong>&nbsp;的景点更好。</p>

<p>你需要搭建一个系统，查询景点的排名。初始时系统里没有任何景点。这个系统支持：</p>

<ul>
    <li><strong>添加</strong> 景点，每次添加 <strong>一个</strong> 景点。</li>
    <li><strong>查询 </strong>已经添加景点中第&nbsp;<code>i</code>&nbsp;<strong>好</strong>&nbsp;的景点，其中&nbsp;<code>i</code>&nbsp;是系统目前位置查询的次数（包括当前这一次）。
    <ul>
        <li>比方说，如果系统正在进行第 <code>4</code>&nbsp;次查询，那么需要返回所有已经添加景点中第 <code>4</code>&nbsp;好的。</li>
    </ul>
    </li>
</ul>

<p>注意，测试数据保证&nbsp;<strong>任意查询时刻</strong>&nbsp;，查询次数都 <strong>不超过</strong>&nbsp;系统中景点的数目。</p>

<p>请你实现&nbsp;<code>SORTracker</code>&nbsp;类：</p>

<ul>
    <li><code>SORTracker()</code>&nbsp;初始化系统。</li>
    <li><code>void add(string name, int score)</code>&nbsp;向系统中添加一个名为&nbsp;<code>name</code> 评分为&nbsp;<code>score</code>&nbsp;的景点。</li>
    <li><code>string get()</code>&nbsp;查询第 <code>i</code>&nbsp;好的景点，其中 <code>i</code>&nbsp;是目前系统查询的次数（包括当前这次查询）。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["SORTracker", "add", "add", "get", "add", "get", "add", "get", "add", "get", "add", "get", "get"]
[[], ["bradford", 2], ["branford", 3], [], ["alps", 2], [], ["orland", 2], [], ["orlando", 3], [], ["alpine", 2], [], []]
<strong>输出：</strong>
[null, null, null, "branford", null, "alps", null, "bradford", null, "bradford", null, "bradford", "orland"]

<strong>解释：</strong>
SORTracker tracker = new SORTracker(); // 初始化系统
tracker.add("bradford", 2); // 添加 name="bradford" 且 score=2 的景点。
tracker.add("branford", 3); // 添加 name="branford" 且 score=3 的景点。
tracker.get();              // 从好到坏的景点为：branford ，bradford 。
                            // 注意到 branford 比 bradford 好，因为它的 <strong>评分更高</strong> (3 &gt; 2) 。
                            // 这是第 1 次调用 get() ，所以返回最好的景点："branford" 。
tracker.add("alps", 2);     // 添加 name="alps" 且 score=2 的景点。
tracker.get();              // 从好到坏的景点为：branford, alps, bradford 。
                            // 注意 alps 比 bradford 好，虽然它们评分相同，都为 2 。
                            // 这是因为 "alps" <strong>字典序</strong>&nbsp;比 "bradford" 小。
                            // 返回第 2 好的地点 "alps" ，因为当前为第 2 次调用 get() 。
tracker.add("orland", 2);   // 添加 name="orland" 且 score=2 的景点。
tracker.get();              // 从好到坏的景点为：branford, alps, bradford, orland 。
                            // 返回 "bradford" ，因为当前为第 3 次调用 get() 。
tracker.add("orlando", 3);  // 添加 name="orlando" 且 score=3 的景点。
tracker.get();              // 从好到坏的景点为：branford, orlando, alps, bradford, orland 。
                            // 返回 "bradford".
tracker.add("alpine", 2);   // 添加 name="alpine" 且 score=2 的景点。
tracker.get();              // 从好到坏的景点为：branford, orlando, alpine, alps, bradford, orland 。
                            // 返回 "bradford" 。
tracker.get();              // 从好到坏的景点为：branford, orlando, alpine, alps, bradford, orland 。
                            // 返回 "orland" 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>name</code>&nbsp;只包含小写英文字母，且每个景点名字互不相同。</li>
    <li><code>1 &lt;= name.length &lt;= 10</code></li>
    <li><code>1 &lt;= score &lt;= 10<sup>5</sup></code></li>
    <li>任意时刻，调用&nbsp;<code>get</code>&nbsp;的次数都不超过调用&nbsp;<code>add</code>&nbsp;的次数。</li>
    <li><strong>总共</strong>&nbsp;调用&nbsp;<code>add</code> 和&nbsp;<code>get</code>&nbsp;不超过&nbsp;<code>4 * 10<sup>4</sup></code>&nbsp;</li>
</ul>

## 解题思路

**双堆维护排名分界**

第 i 次 get 需要当前第 i 好的地点。将已经越过的排名与尚待查询的排名分成两堆。

## 解题过程

左堆保留前面已经查询的排名数，堆顶是其中最差者。插入时维持这条边界，查询时从右堆取最佳者移到左堆。

## TypeScript 答案

```ts
type Place = { name: string; score: number };
class SORTracker {
    private better = (a: Place, b: Place) =>
        a.score !== b.score ? a.score > b.score : a.name < b.name;
    private left = new BinaryHeap<Place>((a, b) => this.better(b, a));
    private right = new BinaryHeap<Place>(this.better);
    add(name: string, score: number): void {
        const p = { name, score };
        if (this.left.size && this.better(p, this.left.peek())) {
            this.right.push(this.left.pop());
            this.left.push(p);
        } else this.right.push(p);
    }
    get(): string {
        const p = this.right.pop();
        this.left.push(p);
        return p.name;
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2100-2199/2102.Sequentially%20Ordinal%20Rank%20Tracker/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
