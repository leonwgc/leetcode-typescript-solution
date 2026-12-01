# 315. 计算右侧小于当前元素的个数

有序集合 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-of-smaller-numbers-after-self/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code><em> </em>，按要求返回一个新数组&nbsp;<code>counts</code><em> </em>。数组 <code>counts</code> 有该性质： <code>counts[i]</code> 的值是&nbsp; <code>nums[i]</code> 右侧小于&nbsp;<code>nums[i]</code> 的元素的数量。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [5,2,6,1]
<strong>输出：</strong><code>[2,1,1,0]
<strong>解释：</strong></code>
5 的右侧有 <strong>2 </strong>个更小的元素 (2 和 1)
2 的右侧仅有 <strong>1 </strong>个更小的元素 (1)
6 的右侧有 <strong>1 </strong>个更小的元素 (1)
1 的右侧有 <strong>0 </strong>个更小的元素
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [-1]
<strong>输出：</strong>[0]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [-1,-1]
<strong>输出：</strong>[0,0]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>-10<sup>4</sup> &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**树状数组**

从右向左处理数组时，数据结构中只含当前位置右侧的元素。查询小于当前值的频数即可。

## 解题过程

将数值排序去重以压缩坐标，在树状数组中查询当前排名之前的前缀和，再把本排名频数加一。同值不会计入答案。

## TypeScript 答案

```ts
function countSmaller(nums: number[]): number[] {
    const values = [...new Set(nums)].sort((a, b) => a - b),
        tree = new Fenwick(values.length),
        result = Array<number>(nums.length);
    for (let i = nums.length - 1; i >= 0; i--) {
        const r = lowerBound(values, nums[i]);
        result[i] = tree.prefix(r);
        tree.add(r, 1);
    }
    return result;
}
function lowerBound(a: number[], value: number): number {
    let l = 0,
        r = a.length;
    while (l < r) {
        const m = (l + r) >>> 1;
        if (a[m] < value) l = m + 1;
        else r = m;
    }
    return l;
}
class Fenwick {
    private tree: number[];
    constructor(n: number) {
        this.tree = Array(n + 1).fill(0);
    }
    add(i: number, delta: number): void {
        for (i++; i < this.tree.length; i += i & -i) this.tree[i] += delta;
    }
    prefix(end: number): number {
        let sum = 0;
        for (let i = end; i > 0; i -= i & -i) sum += this.tree[i];
        return sum;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0315.Count%20of%20Smaller%20Numbers%20After%20Self/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
