# LCP 40. 心算挑战

贪心 · 简单　|　[力扣原题](https://leetcode.cn/problems/uOAnQW/)　|　[返回本类目录](../README.md)

## 题目

「力扣挑战赛」心算项目的挑战比赛中，要求选手从 `N` 张卡牌中选出 `cnt` 张卡牌，若这 `cnt` 张卡牌数字总和为偶数，则选手成绩「有效」且得分为 `cnt` 张卡牌数字总和。
给定数组 `cards` 和 `cnt`，其中 `cards[i]` 表示第 `i` 张卡牌上的数字。 请帮参赛选手计算最大的有效得分。若不存在获取有效得分的卡牌方案，则返回 0。

**示例 1：**

> 输入：`cards = [1,2,8,9], cnt = 3`
>
> 输出：`18`
>
> 解释：选择数字为 1、8、9 的这三张卡牌，此时可获得最大的有效得分 1+8+9=18。

**示例 2：**

> 输入：`cards = [3,3,1], cnt = 1`
>
> 输出：`0`
>
> 解释：不存在获取有效得分的卡牌方案。

**提示：**

- `1 <= cnt <= cards.length <= 10^5`
- `1 <= cards[i] <= 1000`

## 解题思路

**贪心 + 排序**

$n\le 10^5$，选取 $\textit{cnt}$ 张牌使和最大且为偶数。和的奇偶由奇数个数决定，应优先拿最大的 $\textit{cnt}$ 张。

若该和已为偶数则最优。否则在已选集合与未选集合之间做一次奇偶对换：用未选的最大奇数换已选的最小偶数，或用未选的最大偶数换已选的最小奇数，取较大的那个偶数和；两种都不可行则返回 $0$。

## 解题过程

我们注意到，题目选取的是子序列，因此我们可以考虑先对数组进行排序。

接下来，我们先贪心地选取最大的 $\textit{cnt}$ 个数，如果这些数的和为偶数，则直接返回这个和 $\textit{ans}$。

否则，我们有两种贪心策略：

1. 在最大的 $\textit{cnt}$ 个数中，找到一个最小的偶数 $\textit{mi1}$，然后在剩下的 $n - \textit{cnt}$ 个数中，找到一个最大的奇数 $\textit{mx1}$，将 $\textit{mi1}$ 替换为 $\textit{mx1}$，如果存在这样的替换，那么替换后的和 $\textit{ans} - \textit{mi1} + \textit{mx1}$ 一定是偶数；
1. 在最大的 $\textit{cnt}$ 个数中，找到一个最小的奇数 $\textit{mi2}$，然后在剩下的 $n - \textit{cnt}$ 个数中，找到一个最大的偶数 $\textit{mx2}$，将 $\textit{mi2}$ 替换为 $\textit{mx2}$，如果存在这样的替换，那么替换后的和 $\textit{ans} - \textit{mi2} + \textit{mx2}$ 一定是偶数。

我们取最大的偶数和作为答案。如果不存在偶数和，则返回 $0$。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 为数组长度。

## TypeScript 答案

```ts
function maxmiumScore(cards: number[], cnt: number): number {
    cards.sort((a, b) => a - b);
    let ans = 0;
    const n = cards.length;
    for (let i = 0; i < cnt; ++i) {
        ans += cards[n - i - 1];
    }
    if (ans % 2 === 0) {
        return ans;
    }
    const inf = 1 << 29;
    let mx1 = -inf,
        mx2 = -inf;
    for (let i = 0; i < n - cnt; ++i) {
        if (cards[i] % 2 === 1) {
            mx1 = cards[i];
        } else {
            mx2 = cards[i];
        }
    }
    let mi1 = inf,
        mi2 = inf;
    for (let i = n - 1; i >= n - cnt; --i) {
        if (cards[i] % 2 === 1) {
            mi2 = cards[i];
        } else {
            mi1 = cards[i];
        }
    }
    ans = Math.max(ans - mi1 + mx1, ans - mi2 + mx2);
    return ans < 0 ? 0 : ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcp/LCP%2040.%20%E5%BF%83%E7%AE%97%E6%8C%91%E6%88%98/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
