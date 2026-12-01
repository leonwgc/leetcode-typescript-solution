# LCR 159. 库存管理 III

快速选择 · 简单　|　[力扣原题](https://leetcode.cn/problems/zui-xiao-de-kge-shu-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>仓库管理员以数组 <code>stock</code> 形式记录商品库存表，其中 <code>stock[i]</code> 表示对应商品库存余量。请返回库存余量最少的 <code>cnt</code> 个商品余量，返回&nbsp;<strong>顺序不限</strong>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>stock = [2,5,7,4], cnt = 1
<strong>输出：</strong>[2]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>stock = [0,2,3,6], cnt = 2
<strong>输出：</strong>[0,2] 或 [2,0]</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= cnt &lt;= stock.length &lt;= 10000</code></li>
    <li><code>0 &lt;= stock[i] &lt;= 10000</code></li>
</ul>

<p>&nbsp;</p>

## 解题思路

**排序**

取最小 $k$ 个数，不必得到第 $k$ 小之外的相对次序。全排序后截前 $k$ 位即可， $n$ 规模下 $O(n \log n)$ 可接受。

后续方法再分别用堆和划分降低不必要的排序开销。

## 解题过程

我们可以直接对数组 `arr` 按从小到大排序，然后取前 $k$ 个数即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 为数组 $\textit{arr}$ 的长度。

## TypeScript 答案

```ts
function inventoryManagement(arr: number[], k: number): number[] {
    let start = 0;
    let end = arr.length;
    while (start < end && end > k) {
        const index = start + Math.floor(Math.random() * (end - start));
        [arr[start], arr[index]] = [arr[index], arr[start]];
        const num = arr[start];
        let mark = start;
        for (let i = start + 1; i < end; i++) {
            if (arr[i] < num) {
                mark++;
                [arr[i], arr[mark]] = [arr[mark], arr[i]];
            }
        }
        [arr[start], arr[mark]] = [arr[mark], arr[start]];

        if (mark >= k) {
            end = mark;
        } else {
            start = mark + 1;
        }
    }
    return arr.slice(0, k);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9840.%20%E6%9C%80%E5%B0%8F%E7%9A%84k%E4%B8%AA%E6%95%B0/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
