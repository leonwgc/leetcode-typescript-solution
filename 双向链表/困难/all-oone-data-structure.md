# 432. 全 O(1) 的数据结构

双向链表 · 困难　|　[力扣原题](https://leetcode.cn/problems/all-oone-data-structure/)　|　[返回本类目录](../README.md)

## 题目

<p>请你设计一个用于存储字符串计数的数据结构，并能够返回计数最小和最大的字符串。</p>

<p>实现 <code>AllOne</code> 类：</p>

<ul>
    <li><code>AllOne()</code> 初始化数据结构的对象。</li>
    <li><code>inc(String key)</code> 字符串 <code>key</code> 的计数增加 <code>1</code> 。如果数据结构中尚不存在 <code>key</code> ，那么插入计数为 <code>1</code> 的 <code>key</code> 。</li>
    <li><code>dec(String key)</code> 字符串 <code>key</code> 的计数减少 <code>1</code> 。如果 <code>key</code> 的计数在减少后为 <code>0</code> ，那么需要将这个 <code>key</code> 从数据结构中删除。测试用例保证：在减少计数前，<code>key</code> 存在于数据结构中。</li>
    <li><code>getMaxKey()</code> 返回任意一个计数最大的字符串。如果没有元素存在，返回一个空字符串 <code>""</code> 。</li>
    <li><code>getMinKey()</code> 返回任意一个计数最小的字符串。如果没有元素存在，返回一个空字符串 <code>""</code> 。</li>
</ul>

<p><strong>注意：</strong>每个函数都应当满足 <code>O(1)</code> 平均时间复杂度。</p>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入</strong>
["AllOne", "inc", "inc", "getMaxKey", "getMinKey", "inc", "getMaxKey", "getMinKey"]
[[], ["hello"], ["hello"], [], [], ["leet"], [], []]
<strong>输出</strong>
[null, null, null, "hello", "hello", null, "hello", "leet"]

<strong>解释</strong>
AllOne allOne = new AllOne();
allOne.inc("hello");
allOne.inc("hello");
allOne.getMaxKey(); // 返回 "hello"
allOne.getMinKey(); // 返回 "hello"
allOne.inc("leet");
allOne.getMaxKey(); // 返回 "hello"
allOne.getMinKey(); // 返回 "leet"
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= key.length &lt;= 10</code></li>
    <li><code>key</code> 由小写英文字母组成</li>
    <li>测试用例保证：在每次调用 <code>dec</code> 时，数据结构中总存在 <code>key</code></li>
    <li>最多调用 <code>inc</code>、<code>dec</code>、<code>getMaxKey</code> 和 <code>getMinKey</code> 方法 <code>5 * 10<sup>4</sup></code> 次</li>
</ul>

## 解题思路

**计数桶与双向链表**

相同次数的键共用一个桶，各桶依次数递增排列。每次增减一只会移动到相邻次数，故只需检查相邻桶。

## 解题过程

哈希表定位键所在桶。创建缺少的相邻桶、移动键并清理空桶，首尾哨兵旁的桶分别提供最小和最大键。

## TypeScript 答案

```ts
class Bucket {
    keys = new Set<string>();
    prev: Bucket = this;
    next: Bucket = this;
    constructor(public count: number) {}
}
class AllOne {
    private sentinel = new Bucket(0);
    private location = new Map<string, Bucket>();
    private after(prev: Bucket, n: number): Bucket {
        const b = new Bucket(n);
        b.prev = prev;
        b.next = prev.next;
        prev.next.prev = b;
        prev.next = b;
        return b;
    }
    private clear(b: Bucket): void {
        if (!b.keys.size && b !== this.sentinel) {
            b.prev.next = b.next;
            b.next.prev = b.prev;
        }
    }
    inc(key: string): void {
        const b = this.location.get(key) ?? this.sentinel;
        const target =
            b.next !== this.sentinel && b.next.count === b.count + 1
                ? b.next
                : this.after(b, b.count + 1);
        b.keys.delete(key);
        target.keys.add(key);
        this.location.set(key, target);
        this.clear(b);
    }
    dec(key: string): void {
        const b = this.location.get(key)!;
        b.keys.delete(key);
        if (b.count === 1) this.location.delete(key);
        else {
            const target =
                b.prev.count === b.count - 1 ? b.prev : this.after(b.prev, b.count - 1);
            target.keys.add(key);
            this.location.set(key, target);
        }
        this.clear(b);
    }
    getMaxKey(): string {
        return this.sentinel.prev.keys.values().next().value ?? '';
    }
    getMinKey(): string {
        return this.sentinel.next.keys.values().next().value ?? '';
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0432.All%20O%60one%20Data%20Structure/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
