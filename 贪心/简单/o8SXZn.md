# LCP 33. 蓄水

贪心 · 简单　|　[力扣原题](https://leetcode.cn/problems/o8SXZn/)　|　[返回本类目录](../README.md)

## 题目

给定 N 个无限容量且初始均空的水缸，每个水缸配有一个水桶用来打水，第 `i` 个水缸配备的水桶容量记作 `bucket[i]`。小扣有以下两种操作：

- 升级水桶：选择任意一个水桶，使其容量增加为 `bucket[i]+1`
- 蓄水：将全部水桶接满水，倒入各自对应的水缸

每个水缸对应最低蓄水量记作 `vat[i]`，返回小扣至少需要多少次操作可以完成所有水缸蓄水要求。

注意：实际蓄水量 **达到或超过** 最低蓄水量，即完成蓄水要求。

**示例 1：**

> 输入：`bucket = [1,3], vat = [6,8]`
>
> 输出：`4`
>
> 解释：
> 第 1 次操作升级 bucket[0]；
> 第 2 ~ 4 次操作均选择蓄水，即可完成蓄水要求。
> ![vat1.gif](https://fastly.jsdelivr.net/gh/doocs/leetcode@main/lcp/LCP%2033.%20%E8%93%84%E6%B0%B4/images/1616122992-RkDxoL-vat1.gif)

**示例 2：**

> 输入：`bucket = [9,0,1], vat = [0,2,2]`
>
> 输出：`3`
>
> 解释：
> 第 1 次操作均选择升级 bucket[1]
> 第 2~3 次操作选择蓄水，即可完成蓄水要求。

**提示：**

- `1 <= bucket.length == vat.length <= 100`
- `0 <= bucket[i], vat[i] <= 10^4`

## 解题思路

**贪心 + 枚举**

水缸数不超过 $100$，容量上限 $10^4$。升级应全部发生在蓄水之前，否则同等次数下每次倒入的水更少。蓄水次数 $x$ 确定后，第 $i$ 个桶至少要有 $\lceil \textit{vat}_i/x\rceil$ 的容量，升级次数随之确定。

$x$ 的上界是 $\textit{vat}$ 的最大值（再多倒只会浪费）。枚举 $x$，累加各桶的升级次数 $y$，取 $x+y$ 的最小值。全部 $\textit{vat}$ 为 $0$ 时无需操作。

## 解题过程

题目中涉及两个操作：升级水桶、蓄水。我们应该贪心地把升级水桶的操作放在前面，这样在蓄水时，每次能蓄水的量就会更多，操作次数就会更少。

首先，如果最低蓄水量 $\textit{vat}$ 中所有元素都为 $0$，说明不需要蓄水，直接返回 $0$ 即可。

接下来，我们可以枚举蓄水的次数 $x$，其中 $x \in [1, \max(\textit{vat})]$，那么在开始蓄水前，每个水桶的容量至少应该为 $\lceil \frac{\textit{vat}_i}{x} \rceil$，其中 $\lceil \rceil$ 表示向上取整。因此，每个水桶的升级次数为 $\max(0, \lceil \frac{\textit{vat}_i}{x} \rceil - \textit{bucket}_i)$，我们将所有水桶的升级次数累加，记为 $y$，再加上蓄水的次数 $x$，就是总的操作次数。答案为所有 $x + y$ 中的最小值。

时间复杂度 $O(n \times M)$，空间复杂度 $O(1)$。其中 $n$ 和 $M$ 分别为数组 $\textit{vat}$ 的长度和数组 $\textit{vat}$ 中的最大值。

## TypeScript 答案

```ts
function storeWater(bucket: number[], vat: number[]): number {
    const mx = Math.max(...vat);
    if (mx === 0) {
        return 0;
    }
    const n = vat.length;
    let ans = 1 << 30;
    for (let x = 1; x <= mx; ++x) {
        let y = 0;
        for (let i = 0; i < n; ++i) {
            y += Math.max(0, Math.ceil(vat[i] / x) - bucket[i]);
        }
        ans = Math.min(ans, x + y);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcp/LCP%2033.%20%E8%93%84%E6%B0%B4/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
