# 352. 将数据流变为多个不相交区间

有序集合 · 困难　|　[力扣原题](https://leetcode.cn/problems/data-stream-as-disjoint-intervals/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由非负整数组成的数据流输入 <code>a<sub>1</sub>, a<sub>2</sub>, ..., a<sub>n</sub></code>，请你将目前为止看到的数字汇总为一组不相交的区间列表。</p>

<p>实现 <code>SummaryRanges</code> 类：</p>

<ul>
    <li><code>SummaryRanges()</code> 初始化一个空的数据流对象。</li>
    <li><code>void addNum(int value)</code> 将整数 <code>value</code> 添加到数据流中。</li>
    <li><code>int[][] getIntervals()</code> 返回当前数据流中的整数汇总为一组不相交的区间列表 <code>[start<sub>i</sub>, end<sub>i</sub>]</code>。答案应按 <code>start<sub>i</sub></code> 升序排序。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入</strong>
["SummaryRanges", "addNum", "getIntervals", "addNum", "getIntervals", "addNum", "getIntervals", "addNum", "getIntervals", "addNum", "getIntervals"]
[[], [1], [], [3], [], [7], [], [2], [], [6], []]
<strong>输出</strong>
[null, null, [[1, 1]], null, [[1, 1], [3, 3]], null, [[1, 1], [3, 3], [7, 7]], null, [[1, 3], [7, 7]], null, [[1, 3], [6, 7]]]

<strong>解释</strong>
SummaryRanges summaryRanges = new SummaryRanges();
summaryRanges.addNum(1);      // arr = [1]
summaryRanges.getIntervals(); // 返回 [[1, 1]]
summaryRanges.addNum(3);      // arr = [1, 3]
summaryRanges.getIntervals(); // 返回 [[1, 1], [3, 3]]
summaryRanges.addNum(7);      // arr = [1, 3, 7]
summaryRanges.getIntervals(); // 返回 [[1, 1], [3, 3], [7, 7]]
summaryRanges.addNum(2);      // arr = [1, 2, 3, 7]
summaryRanges.getIntervals(); // 返回 [[1, 3], [7, 7]]
summaryRanges.addNum(6);      // arr = [1, 2, 3, 6, 7]
summaryRanges.getIntervals(); // 返回 [[1, 3], [6, 7]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= value &lt;= 10<sup>4</sup></code></li>
    <li>最多会调用 <code>addNum</code> 和 <code>getIntervals</code> 方法 <code>3 * 10<sup>4</sup></code> 次。</li>
    <li>最多会调用 <code>getIntervals</code> 方法 <code>10<sup>2</sup></code> 次。</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong>如果存在大量合并，并且与数据流的大小相比，不相交区间的数量很小，该怎么办?</p>

## 解题思路

**有界位图与区间扫描**

数据值位于 0 到 10000，直接记录出现状态。连续的一段已出现值恰好对应一个极大区间。

## 解题过程

插入时将对应位设为一，重复插入没有副作用。查询从小到大跳过空位，遇到已设置位就延伸到连续段末尾再输出。

## TypeScript 答案

```ts
class SummaryRanges {
    private present = new Uint8Array(10001);
    addNum(value: number): void {
        this.present[value] = 1;
    }
    getIntervals(): number[][] {
        const ans: number[][] = [];
        for (let i = 0; i < this.present.length; i++) {
            if (!this.present[i]) continue;
            const start = i;
            while (this.present[i + 1]) i++;
            ans.push([start, i]);
        }
        return ans;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0352.Data%20Stream%20as%20Disjoint%20Intervals/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
