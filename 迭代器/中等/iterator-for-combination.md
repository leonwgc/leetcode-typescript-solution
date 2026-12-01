# 1286. 字母组合迭代器

迭代器 · 中等　|　[力扣原题](https://leetcode.cn/problems/iterator-for-combination/)　|　[返回本类目录](../README.md)

## 题目

<p>请你设计一个迭代器类&nbsp;<code>CombinationIterator</code>&nbsp;，包括以下内容：</p>

<ul>
    <li><code>CombinationIterator(string characters, int combinationLength)</code>&nbsp;一个构造函数，输入参数包括：用一个&nbsp;<strong>有序且字符唯一&nbsp;</strong>的字符串&nbsp;<code>characters</code>（该字符串只包含小写英文字母）和一个数字&nbsp;<code>combinationLength</code>&nbsp;。</li>
    <li>函数&nbsp;<em><code>next()</code>&nbsp;</em>，按&nbsp;<strong>字典序&nbsp;</strong>返回长度为&nbsp;<code>combinationLength</code> 的下一个字母组合。</li>
    <li>函数&nbsp;<em><code>hasNext()</code>&nbsp;</em>，只有存在长度为&nbsp;<code>combinationLength</code> 的下一个字母组合时，才返回&nbsp;<code>true</code></li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:</strong>
["CombinationIterator", "next", "hasNext", "next", "hasNext", "next", "hasNext"]
[["abc", 2], [], [], [], [], [], []]
<strong>输出：</strong>
[null, "ab", true, "ac", true, "bc", false]
<strong>解释：
</strong>CombinationIterator iterator = new CombinationIterator("abc", 2); // 创建迭代器 iterator
iterator.next(); // 返回 "ab"
iterator.hasNext(); // 返回 true
iterator.next(); // 返回 "ac"
iterator.hasNext(); // 返回 true
iterator.next(); // 返回 "bc"
iterator.hasNext(); // 返回 false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= combinationLength &lt;=&nbsp;characters.length &lt;= 15</code></li>
    <li>&nbsp;<code>characters</code>&nbsp;中每个字符都 <strong>不同</strong></li>
    <li>每组测试数据最多对&nbsp;<code>next</code>&nbsp;和&nbsp;<code>hasNext</code>&nbsp;调用&nbsp;<code>10<sup>4</sup></code>次</li>
    <li>题目保证每次调用函数&nbsp;<code>next</code>&nbsp;时都存在下一个字母组合。</li>
</ul>

## 解题思路

**组合下标迭代**

递增下标元组按字典序排列时，与由有序字符生成的组合顺序一致。

## 解题过程

先输出当前下标对应的字符。由右向左寻找仍能增加的位置，增加一后将右侧重置为紧邻的递增下标。找不到即可判定结束。

## TypeScript 答案

```ts
class CombinationIterator {
    private indexes: number[];
    private ready = true;
    constructor(
        private characters: string,
        private combinationLength: number,
    ) {
        this.indexes = Array.from({ length: combinationLength }, (_, i) => i);
    }
    next(): string {
        const a = this.indexes,
            k = a.length,
            n = this.characters.length;
        const value = a.map((i) => this.characters[i]).join('');
        let j = k - 1;
        while (j >= 0 && a[j] === n - k + j) j--;
        if (j < 0) this.ready = false;
        else {
            a[j]++;
            for (let i = j + 1; i < k; i++) a[i] = a[i - 1] + 1;
        }
        return value;
    }
    hasNext(): boolean {
        return this.ready;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1286.Iterator%20for%20Combination/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
