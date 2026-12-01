# 677. 键值映射

字典树 · 中等　|　[力扣原题](https://leetcode.cn/problems/map-sum-pairs/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个 map ，满足以下几点:</p>

<ul>
    <li>字符串表示键，整数表示值</li>
    <li>返回具有前缀等于给定字符串的键的值的总和</li>
</ul>

<p>实现一个 <code>MapSum</code> 类：</p>

<ul>
    <li><code>MapSum()</code> 初始化 <code>MapSum</code> 对象</li>
    <li><code>void insert(String key, int val)</code> 插入 <code>key-val</code> 键值对，字符串表示键 <code>key</code> ，整数表示值 <code>val</code> 。如果键 <code>key</code> 已经存在，那么原来的键值对&nbsp;<code>key-value</code>&nbsp;将被替代成新的键值对。</li>
    <li><code>int sum(string prefix)</code> 返回所有以该前缀 <code>prefix</code> 开头的键 <code>key</code> 的值的总和。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>
["MapSum", "insert", "sum", "insert", "sum"]
[[], ["apple", 3], ["ap"], ["app", 2], ["ap"]]
<strong>输出：</strong>
[null, null, 3, null, 5]

<strong>解释：</strong>
MapSum mapSum = new MapSum();
mapSum.insert("apple", 3);
mapSum.sum("ap");           // 返回 3 (<u>ap</u>ple = 3)
mapSum.insert("app", 2);
mapSum.sum("ap");           // 返回 5 (<u>ap</u>ple + <u>ap</u>p = 3 + 2 = 5)
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= key.length, prefix.length &lt;= 50</code></li>
    <li><code>key</code> 和 <code>prefix</code> 仅由小写英文字母组成</li>
    <li><code>1 &lt;= val &lt;= 1000</code></li>
    <li>最多调用 <code>50</code> 次 <code>insert</code> 和 <code>sum</code></li>
</ul>

## 解题思路

**哈希表 + 前缀树**

`sum(prefix)` 要所有以该前缀开头的键值之和，且 `insert` 会覆盖旧值。每次扫哈希表所有键是线性于键数。

字典树节点存子树值和。插入时把 $\Delta=\textit{val}-\text{旧值}$ 加到路径上；查询走到前缀节点即可。哈希表记下每个键的当前值以便算 $\Delta$。

## 解题过程

我们用哈希表 $d$ 存放键值对，用前缀树 $t$ 存放键值对的前缀和。前缀树的每个节点包含两个信息：

- $\textit{val}$：以该节点为前缀的键值对的值的总和
- `children`：长度为 $26$ 的数组，存放该节点的子节点

插入键值对 $(\textit{key}, \textit{val})$ 时，我们先判断哈希表是否存在该键，如果存在，那么前缀树每个节点的 $\textit{val}$ 都要减去该键原来的值，然后再加上新的值。如果不存在，那么前缀树每个节点的 $\textit{val}$ 都要加上新的值。

查询前缀和时，我们从前缀树的根节点开始，遍历前缀字符串，如果当前节点的子节点中不存在该字符，那么说明前缀树中不存在该前缀，返回 $0$。否则，继续遍历下一个字符，直到遍历完前缀字符串，返回当前节点的 $\textit{val}$。

时间复杂度方面，插入键值对的时间复杂度为 $O(n)$，其中 $n$ 为键的长度。查询前缀和的时间复杂度为 $O(m)$，其中 $m$ 为前缀的长度。

空间复杂度 $O(nm \times C)$。其中 $n$ 和 $m$ 分别是键的数量以及键的最大长度；而 $C$ 是字符集的大小，本题中 $C = 26$。

## TypeScript 答案

```ts
class Trie {
    children: Trie[];
    val: number;

    constructor() {
        this.children = new Array(26);
        this.val = 0;
    }

    insert(w: string, x: number) {
        let node: Trie = this;
        for (const c of w) {
            const i = c.charCodeAt(0) - 97;
            if (!node.children[i]) {
                node.children[i] = new Trie();
            }
            node = node.children[i];
            node.val += x;
        }
    }

    search(w: string): number {
        let node: Trie = this;
        for (const c of w) {
            const i = c.charCodeAt(0) - 97;
            if (!node.children[i]) {
                return 0;
            }
            node = node.children[i];
        }
        return node.val;
    }
}

class MapSum {
    d: Map<string, number>;
    t: Trie;
    constructor() {
        this.d = new Map();
        this.t = new Trie();
    }

    insert(key: string, val: number): void {
        const x = val - (this.d.get(key) ?? 0);
        this.d.set(key, val);
        this.t.insert(key, x);
    }

    sum(prefix: string): number {
        return this.t.search(prefix);
    }
}

/**
 * Your MapSum object will be instantiated and called as such:
 * var obj = new MapSum()
 * obj.insert(key,val)
 * var param_2 = obj.sum(prefix)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0677.Map%20Sum%20Pairs/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
