# LCR 059. 数据流中的第 K 大元素

堆（优先队列） · 简单　|　[力扣原题](https://leetcode.cn/problems/jBjn9C/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个找到数据流中第 <code>k</code> 大元素的类（class）。注意是排序后的第 <code>k</code> 大元素，不是第 <code>k</code> 个不同的元素。</p>

<p>请实现 <code>KthLargest</code>&nbsp;类：</p>

<ul>
    <li><code>KthLargest(int k, int[] nums)</code> 使用整数 <code>k</code> 和整数流 <code>nums</code> 初始化对象。</li>
    <li><code>int add(int val)</code> 将 <code>val</code> 插入数据流 <code>nums</code> 后，返回当前数据流中第 <code>k</code> 大的元素。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
[&quot;KthLargest&quot;, &quot;add&quot;, &quot;add&quot;, &quot;add&quot;, &quot;add&quot;, &quot;add&quot;]
[[3, [4, 5, 8, 2]], [3], [5], [10], [9], [4]]
<strong>输出：</strong>
[null, 4, 5, 5, 8, 8]

<strong>解释：</strong>
KthLargest kthLargest = new KthLargest(3, [4, 5, 8, 2]);
kthLargest.add(3);   // return 4
kthLargest.add(5);   // return 5
kthLargest.add(10);  // return 5
kthLargest.add(9);   // return 8
kthLargest.add(4);   // return 8
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>-10<sup>4</sup> &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
    <li><code>-10<sup>4</sup> &lt;= val &lt;= 10<sup>4</sup></code></li>
    <li>最多调用 <code>add</code> 方法 <code>10<sup>4</sup></code> 次</li>
    <li>题目数据保证，在查找第 <code>k</code> 大元素时，数组中至少有 <code>k</code> 个元素</li>
</ul>

<p>&nbsp;</p>

<p><meta charset="UTF-8" />注意：本题与主站 703&nbsp;题相同：&nbsp;<a href="https://leetcode.cn/problems/kth-largest-element-in-a-stream/">https://leetcode.cn/problems/kth-largest-element-in-a-stream/</a></p>

## 解题思路

**单调统计**

每加入一个值，只需保留目前最大的 k 个数。用最小堆保存它们，堆顶就是第 k 大。

## 解题过程

依次插入输入数据。堆未满时插入并上浮，堆满后仅当新数大于堆顶才替换并下沉，每次更新为对数时间。

## TypeScript 答案

```ts
class KthLargest {
    private heap: number[] = [];
    constructor(
        private k: number,
        nums: number[],
    ) {
        for (const x of nums) this.add(x);
    }
    add(val: number): number {
        const a = this.heap;
        if (a.length < this.k) {
            let i = a.length;
            a.push(val);
            while (i > 0) {
                const p = (i - 1) >> 1;
                if (a[p] <= val) break;
                a[i] = a[p];
                i = p;
            }
            a[i] = val;
        } else if (val > a[0]) {
            let i = 0;
            while (i * 2 + 1 < a.length) {
                let j = i * 2 + 1;
                if (j + 1 < a.length && a[j + 1] < a[j]) j++;
                if (a[j] >= val) break;
                a[i] = a[j];
                i = j;
            }
            a[i] = val;
        }
        return a[0];
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof2/%E5%89%91%E6%8C%87%20Offer%20II%20059.%20%E6%95%B0%E6%8D%AE%E6%B5%81%E7%9A%84%E7%AC%AC%20K%20%E5%A4%A7%E6%95%B0%E5%80%BC/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
