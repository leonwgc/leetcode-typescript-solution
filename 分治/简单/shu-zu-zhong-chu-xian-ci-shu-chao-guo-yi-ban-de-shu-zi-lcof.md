# LCR 158. 库存管理 II

分治 · 简单　|　[力扣原题](https://leetcode.cn/problems/shu-zu-zhong-chu-xian-ci-shu-chao-guo-yi-ban-de-shu-zi-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>仓库管理员以数组 <code>stock</code> 形式记录商品库存表。<code>stock[i]</code> 表示商品 <code>id</code>，可能存在重复。请返回库存表中数量大于 <code>stock.length / 2</code> 的商品 <code>id</code>。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1：</strong></p>

<pre>
<strong>输入：</strong>stock = [6, 1, 3, 1, 1, 1]
<strong>输出：</strong>1</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= stock.length &lt;= 50000</code></li>
    <li>给定数组为非空数组，且存在结果数字</li>
</ul>

<p>&nbsp;</p>

<p>注意：本题与主站 169 题相同：<a href="https://leetcode.cn/problems/majority-element/">https://leetcode.cn/problems/majority-element/</a></p>

## 解题思路

**多数投票**

每次删除两个不同元素，都不会改变原数组中严格过半元素的身份。

## 解题过程

票数为零就选当前数为候选。相同加一，不同减一。题目保证众数存在，最后的候选就是答案。

## TypeScript 答案

```ts
function inventoryManagement(stock: number[]): number {
    let candidate = 0,
        votes = 0;
    for (const x of stock) {
        if (votes === 0) candidate = x;
        votes += x === candidate ? 1 : -1;
    }
    return candidate;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9839.%20%E6%95%B0%E7%BB%84%E4%B8%AD%E5%87%BA%E7%8E%B0%E6%AC%A1%E6%95%B0%E8%B6%85%E8%BF%87%E4%B8%80%E5%8D%8A%E7%9A%84%E6%95%B0%E5%AD%97/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
