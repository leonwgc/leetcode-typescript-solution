# 2558. 从数量最多的堆取走礼物

堆（优先队列） · 简单　|　[力扣原题](https://leetcode.cn/problems/take-gifts-from-the-richest-pile/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>gifts</code> ，表示各堆礼物的数量。每一秒，你需要执行以下操作：</p>

<ul>
    <li>选择礼物数量最多的那一堆。</li>
    <li>如果不止一堆都符合礼物数量最多，从中选择任一堆即可。</li>
    <li>将堆中的礼物数量减少到堆中原来礼物数量的平方根，向下取整。</li>
</ul>

<p>返回在 <code>k</code> 秒后剩下的礼物数量<em>。</em></p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>gifts = [25,64,9,4,100], k = 4
<strong>输出：</strong>29
<strong>解释：</strong>
按下述方式取走礼物：
- 在第一秒，选中最后一堆，剩下 10 个礼物。
- 接着第二秒选中第二堆礼物，剩下 8 个礼物。
- 然后选中第一堆礼物，剩下 5 个礼物。
- 最后，再次选中最后一堆礼物，剩下 3 个礼物。
最后剩下的礼物数量分别是 [5,8,9,4,3] ，所以，剩下礼物的总数量是 29 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>gifts = [1,1,1,1], k = 4
<strong>输出：</strong>4
<strong>解释：</strong>
在本例中，不管选中哪一堆礼物，都必须剩下 1 个礼物。
也就是说，你无法获取任一堆中的礼物。
所以，剩下礼物的总数量是 4 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= gifts.length &lt;= 10<sup>3</sup></code></li>
    <li><code>1 &lt;= gifts[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= k &lt;= 10<sup>3</sup></code></li>
</ul>

## 解题思路

**优先队列（大根堆）**

每次把当前最多的一堆礼物改成 $\lfloor\sqrt{\,\cdot\,}\rfloor$，共 $k$ 次，求剩余总和。每次扫描找最大堆， $k,n\le 10^3$ 尚可，但堆能直接给出当前最大。

大根堆弹出堆顶、压回其平方根（向下取整），重复 $k$ 次后再求和。Python 用相反数模拟。

## 解题过程

我们将数组 $\textit{gifts}$ 转存到大根堆中，然后循环 $k$ 次，每次取出堆顶元素，将堆顶元素开根号的结果再放入堆中。

最后累加堆中所有元素之和作为答案。

时间复杂度 $O(n + k \log n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{gifts}$ 的长度。

## TypeScript 答案

```ts
function pickGifts(gifts: number[], k: number): number {
    const pq = new MaxPriorityQueue<number>();
    gifts.forEach(v => pq.enqueue(v));
    while (k--) {
        let v = pq.dequeue();
        v = Math.floor(Math.sqrt(v));
        pq.enqueue(v);
    }
    let ans = 0;
    while (!pq.isEmpty()) {
        ans += pq.dequeue();
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2500-2599/2558.Take%20Gifts%20From%20the%20Richest%20Pile/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
