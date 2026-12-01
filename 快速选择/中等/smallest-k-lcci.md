# 面试题 17.14. 最小K个数

快速选择 · 中等　|　[力扣原题](https://leetcode.cn/problems/smallest-k-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个算法，找出数组中最小的k个数。以任意顺序返回这k个数均可。</p>
<p><strong>示例：</strong></p>
<pre><strong>输入：</strong> arr = [1,3,5,7,2,4,6,8], k = 4
<strong>输出：</strong> [1,2,3,4]
</pre>
<p><strong>提示：</strong></p>
<ul>
    <li><code>0 &lt;= len(arr) &lt;= 100000</code></li>
    <li><code>0 &lt;= k &lt;= min(100000, len(arr))</code></li>
</ul>

## 解题思路

**快速选择**

只需把前 k 小的数分到左侧。随机选枢轴做三路划分，可同时处理大量重复值。

## 解题过程

按与枢轴的比较将区间划成小于、等于、大于三段。只进一步划分包含第 k 小位置的区间，最后截取前 k 项。

## TypeScript 答案

```ts
function smallestK(arr: number[], k: number): number[] {
    if (k === 0) return [];
    let l = 0,
        r = arr.length - 1;
    while (l < r) {
        const pivot = arr[l + Math.floor(Math.random() * (r - l + 1))];
        let a = l,
            i = l,
            b = r;
        while (i <= b) {
            if (arr[i] < pivot) {
                [arr[i], arr[a]] = [arr[a], arr[i]];
                i++;
                a++;
            } else if (arr[i] > pivot) {
                [arr[i], arr[b]] = [arr[b], arr[i]];
                b--;
            } else i++;
        }
        if (k - 1 < a) r = a - 1;
        else if (k - 1 > b) l = b + 1;
        else break;
    }
    return arr.slice(0, k);
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/17.14.Smallest%20K/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
