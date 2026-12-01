# 面试题 17.09. 第 k 个数

堆（优先队列） · 中等　|　[力扣原题](https://leetcode.cn/problems/get-kth-magic-number-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>有些数的素因子只有 3，5，7，请设计一个算法找出第 k 个数。注意，不是必须有这些素因子，而是必须不包含其他的素因子。例如，前几个数按顺序应该是 1，3，5，7，9，15，21。</p>
<p><strong>示例 1:</strong></p>
<pre><strong>输入: </strong>k = 5

<strong>输出: </strong>9

</pre>

## 解题思路

**优先队列（小根堆）**

只含因子 $3,5,7$ 的第 $k$ 小正整数。从 $1$ 起乘因子会重复生成，集合去重后若再排序，整体偏慢。

小根堆弹出当前最小，再乘 $3,5,7$ 投入堆，并用 $\textit{vis}$ 避免同一乘积入堆两次。

循环 $k-1$ 次后堆顶即第 $k$ 个数。每个值至多展开三次，代价 $O(k \log k)$。

## 解题过程

用一个小根堆维护当前最小的数，每次取出最小的数，然后乘以 $3$, $5$, $7$，分别加入堆中，直到取出第 $k$ 个数。

时间复杂度 $O(k \log k)$，空间复杂度 $O(k)$。

## TypeScript 答案

```ts
function getKthMagicNumber(k: number): number {
    const dp = [1];
    const index = [0, 0, 0];
    while (dp.length < k) {
        const a = dp[index[0]] * 3;
        const b = dp[index[1]] * 5;
        const c = dp[index[2]] * 7;
        const num = Math.min(a, b, c);
        dp.push(num);
        if (a === num) {
            index[0]++;
        }
        if (b === num) {
            index[1]++;
        }
        if (c === num) {
            index[2]++;
        }
    }
    return dp[k - 1];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/17.09.Get%20Kth%20Magic%20Number/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
