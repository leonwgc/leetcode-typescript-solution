# 3508. 设计路由器

队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/implement-router/)　|　[返回本类目录](../README.md)

## 题目

<p>请你设计一个数据结构来高效管理网络路由器中的数据包。每个数据包包含以下属性：</p>

<ul>
    <li><code>source</code>：生成该数据包的机器的唯一标识符。</li>
    <li><code>destination</code>：目标机器的唯一标识符。</li>
    <li><code>timestamp</code>：该数据包到达路由器的时间戳。</li>
</ul>

<p>实现 <code>Router</code> 类：</p>

<p><code>Router(int memoryLimit)</code>：初始化路由器对象，并设置固定的内存限制。</p>

<ul>
    <li><code>memoryLimit</code> 是路由器在任意时间点可以存储的 <strong>最大</strong> 数据包数量。</li>
    <li>如果添加一个新数据包会超过这个限制，则必须移除 <strong>最旧的</strong> 数据包以腾出空间。</li>
</ul>

<p><code>bool addPacket(int source, int destination, int timestamp)</code>：将具有给定属性的数据包添加到路由器。</p>

<ul>
    <li>如果路由器中已经存在一个具有相同 <code>source</code>、<code>destination</code> 和 <code>timestamp</code> 的数据包，则视为重复数据包。</li>
    <li>如果数据包成功添加（即不是重复数据包），返回 <code>true</code>；否则返回 <code>false</code>。</li>
</ul>

<p><code>int[] forwardPacket()</code>：以 FIFO（先进先出）顺序转发下一个数据包。</p>

<ul>
    <li>从存储中移除该数据包。</li>
    <li>以数组 <code>[source, destination, timestamp]</code> 的形式返回该数据包。</li>
    <li>如果没有数据包可以转发，则返回空数组。</li>
</ul>

<p><code>int getCount(int destination, int startTime, int endTime)</code>：</p>

<ul>
    <li>返回当前存储在路由器中（即尚未转发）的，且目标地址为指定 <code>destination</code> 且时间戳在范围 <code>[startTime, endTime]</code>（包括两端）内的数据包数量。</li>
</ul>

<p><strong>注意</strong>：对于 <code>addPacket</code> 的查询会按照 <code>timestamp</code> 的非递减顺序进行。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><br />
<span class="example-io">["Router", "addPacket", "addPacket", "addPacket", "addPacket", "addPacket", "forwardPacket", "addPacket", "getCount"]<br />
[[3], [1, 4, 90], [2, 5, 90], [1, 4, 90], [3, 5, 95], [4, 5, 105], [], [5, 2, 110], [5, 100, 110]]</span></p>

<p><strong>输出：</strong><br />
<span class="example-io">[null, true, true, false, true, true, [2, 5, 90], true, 1] </span></p>

<p><strong>解释：</strong></p>
<code>Router router = new Router(3);</code> // 初始化路由器，内存限制为 3。<br />
<code>router.addPacket(1, 4, 90);</code> // 数据包被添加，返回 True。<br />
<code>router.addPacket(2, 5, 90);</code> // 数据包被添加，返回 True。<br />
<code>router.addPacket(1, 4, 90);</code> // 这是一个重复数据包，返回 False。<br />
<code>router.addPacket(3, 5, 95);</code> // 数据包被添加，返回 True。<br />
<code>router.addPacket(4, 5, 105);</code> // 数据包被添加，<code>[1, 4, 90]</code> 被移除，因为数据包数量超过限制，返回 True。<br />
<code>router.forwardPacket();</code> // 转发数据包 <code>[2, 5, 90]</code> 并将其从路由器中移除。<br />
<code>router.addPacket(5, 2, 110);</code> // 数据包被添加，返回 True。<br />
<code>router.getCount(5, 100, 110);</code> // 唯一目标地址为 5 且时间在 <code>[100, 110]</code>&nbsp;范围内的数据包是 <code>[4, 5, 105]</code>，返回 1。</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><br />
<span class="example-io">["Router", "addPacket", "forwardPacket", "forwardPacket"]<br />
[[2], [7, 4, 90], [], []]</span></p>

<p><strong>输出：</strong><br />
<span class="example-io">[null, true, [7, 4, 90], []] </span></p>

<p><strong>解释：</strong></p>
<code>Router router = new Router(2);</code> // 初始化路由器，内存限制为 2。<br />
<code>router.addPacket(7, 4, 90);</code> // 返回 True。<br />
<code>router.forwardPacket();</code> // 返回 <code>[7, 4, 90]</code>。<br />
<code>router.forwardPacket();</code> // 没有数据包可以转发，返回 <code>[]</code>。</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= memoryLimit &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= source, destination &lt;= 2 * 10<sup>5</sup></code></li>
    <li><code>1 &lt;= timestamp &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= startTime &lt;= endTime &lt;= 10<sup>9</sup></code></li>
    <li><code>addPacket</code>、<code>forwardPacket</code> 和 <code>getCount</code> 方法的总调用次数最多为 <code>10<sup>5</sup></code>。</li>
    <li>对于 <code>addPacket</code> 的查询，<code>timestamp</code> 按非递减顺序给出。</li>
</ul>

## 解题思路

**哈希表 + 队列 + 二分查找**

路由器需同时去重、按到达顺序淘汰最旧包，以及按目的地与时间窗口计数。源地址与目的地不超过 $2\times 10^5$，时间戳不超过 $10^9$，三元组需要 $18+18+30$ 位，无法装进一个 $64$ 位整数，因此集合直接保存三元组。队列保存当前缓存，长度达到上限时弹出队首。

同一目的地的时间戳单调追加，转发只移动该目的地的左端指针，故 $\textit{getCount}$ 可在未转发的后缀上二分。三者合用即可满足所有操作的复杂度要求。

## 解题过程

我们用一个哈希表 $\textit{vis}$ 来存储已经添加过的数据包的哈希值，用一个队列 $q$ 来存储当前路由器中的数据包，用一个哈希表 $\textit{idx}$ 来记录每个目标地址已经转发的数据包数量，用一个哈希表 $d$ 来存储每个目标地址对应的时间戳列表。

对于 $\textit{addPacket}$ 方法，我们计算数据包的哈希值，如果已经存在于 $\textit{vis}$ 中，则返回 $\textit{false}$；否则将其添加到 $\textit{vis}$ 中，并检查当前队列的大小是否超过内存限制，如果超过则调用 $\textit{forwardPacket}$ 方法移除最旧的数据包，然后将新数据包添加到队列中，并将时间戳添加到对应目标地址的时间戳列表中，最后返回 $\textit{true}$。时间复杂度为 $O(1)$。

对于 $\textit{forwardPacket}$ 方法，如果队列为空则返回空数组；否则移除队列头部的数据包，并从 $\textit{vis}$ 中删除其哈希值，更新对应目标地址的已转发数据包数量，最后返回该数据包。时间复杂度为 $O(1)$。

对于 $\textit{getCount}$ 方法，我们获取对应目标地址的时间戳列表和已转发数据包数量，然后使用二分查找找到时间戳在指定范围内的数量，最后返回该数量。时间复杂度为 $O(\log n)$，其中 $n$ 是时间戳列表的长度。

空间复杂度 $O(n)$。

## TypeScript 答案

```ts
class Router {
    private lim: number;
    private vis: Set<string>;
    private q: [number, number, number][];
    private idx: Map<number, number>;
    private d: Map<number, number[]>;

    constructor(memoryLimit: number) {
        this.lim = memoryLimit;
        this.vis = new Set();
        this.q = [];
        this.idx = new Map();
        this.d = new Map();
    }

    private f(a: number, b: number, c: number): string {
        return `${a}#${b}#${c}`;
    }

    addPacket(source: number, destination: number, timestamp: number): boolean {
        const x = this.f(source, destination, timestamp);
        if (this.vis.has(x)) {
            return false;
        }
        this.vis.add(x);
        if (this.q.length >= this.lim) {
            this.forwardPacket();
        }
        this.q.push([source, destination, timestamp]);
        if (!this.d.has(destination)) {
            this.d.set(destination, []);
        }
        this.d.get(destination)!.push(timestamp);
        return true;
    }

    forwardPacket(): number[] {
        if (this.q.length === 0) {
            return [];
        }
        const [s, d, t] = this.q.shift()!;
        this.vis.delete(this.f(s, d, t));
        this.idx.set(d, (this.idx.get(d) ?? 0) + 1);
        return [s, d, t];
    }

    getCount(destination: number, startTime: number, endTime: number): number {
        const ls = this.d.get(destination) ?? [];
        const k = this.idx.get(destination) ?? 0;
        const i = this.lowerBound(ls, startTime, k);
        const j = this.lowerBound(ls, endTime + 1, k);
        return j - i;
    }

    private lowerBound(arr: number[], target: number, from: number): number {
        let l = from,
            r = arr.length;
        while (l < r) {
            const m = Math.floor((l + r) / 2);
            if (arr[m] < target) {
                l = m + 1;
            } else {
                r = m;
            }
        }
        return l;
    }
}

/**
 * Your Router object will be instantiated and called as such:
 * var obj = new Router(memoryLimit)
 * var param_1 = obj.addPacket(source,destination,timestamp)
 * var param_2 = obj.forwardPacket()
 * var param_3 = obj.getCount(destination,startTime,endTime)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3508.Implement%20Router/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
