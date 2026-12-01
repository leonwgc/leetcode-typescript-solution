# 705. 设计哈希集合

哈希函数 · 简单　|　[力扣原题](https://leetcode.cn/problems/design-hashset/)　|　[返回本类目录](../README.md)

## 题目

<p>不使用任何内建的哈希表库设计一个哈希集合（HashSet）。</p>

<p>实现 <code>MyHashSet</code> 类：</p>

<ul>
    <li><code>void add(key)</code> 向哈希集合中插入值 <code>key</code> 。</li>
    <li><code>bool contains(key)</code> 返回哈希集合中是否存在这个值 <code>key</code> 。</li>
    <li><code>void remove(key)</code> 将给定值 <code>key</code> 从哈希集合中删除。如果哈希集合中没有这个值，什么也不做。</li>
</ul>
&nbsp;

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["MyHashSet", "add", "add", "contains", "contains", "add", "contains", "remove", "contains"]
[[], [1], [2], [1], [3], [2], [2], [2], [2]]
<strong>输出：</strong>
[null, null, null, true, false, null, true, null, false]

<strong>解释：</strong>
MyHashSet myHashSet = new MyHashSet();
myHashSet.add(1);      // set = [1]
myHashSet.add(2);      // set = [1, 2]
myHashSet.contains(1); // 返回 True
myHashSet.contains(3); // 返回 False ，（未找到）
myHashSet.add(2);      // set = [1, 2]
myHashSet.contains(2); // 返回 True
myHashSet.remove(2);   // set = [1]
myHashSet.contains(2); // 返回 False ，（已移除）</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= key &lt;= 10<sup>6</sup></code></li>
    <li>最多调用 <code>10<sup>4</sup></code> 次 <code>add</code>、<code>remove</code> 和 <code>contains</code></li>
</ul>

## 解题思路

**静态数组实现**

需要实现不含重复键的集合，键的范围是 $[0, 10^6]$，操作次数不超过 $10^4$。用平衡树或哈希表库函数可以完成，但题目意在自行设计底层存储。

键本身已是非负整数且上界固定，可直接作为下标。开辟长度为 $10^6+1$ 的布尔数组，添加、删除、查询都变成对单个位置的读写，均为 $O(1)$。

空间与值域成正比而非与操作次数成正比，在本题限制下可以接受。

## 解题过程

直接创建一个大小为 $1000001$ 的数组，初始时数组中的每个元素都为 `false`，表示哈希集合中不存在该元素。

往哈希集合添加元素时，将数组中对应位置的值置为 `true`；删除元素时，将数组中对应位置的值置为 `false`；当查询元素是否存在时，直接返回数组中对应位置的值即可。

以上操作的时间复杂度均为 $O(1)$。

## TypeScript 答案

```ts
class MyHashSet {
    data: Array<boolean>;
    constructor() {
        this.data = new Array(10 ** 6 + 1).fill(false);
    }

    add(key: number): void {
        this.data[key] = true;
    }

    remove(key: number): void {
        this.data[key] = false;
    }

    contains(key: number): boolean {
        return this.data[key];
    }
}

/**
 * Your MyHashSet object will be instantiated and called as such:
 * var obj = new MyHashSet()
 * obj.add(key)
 * obj.remove(key)
 * var param_3 = obj.contains(key)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0705.Design%20HashSet/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
