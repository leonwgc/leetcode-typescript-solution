# 410. 分割数组的最大值

二分查找 · 困难　|　[力扣原题](https://leetcode.cn/problems/split-array-largest-sum/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个非负整数数组 <code>nums</code> 和一个整数&nbsp;<code>k</code> ，你需要将这个数组分成&nbsp;<code>k</code><em>&nbsp;</em>个非空的连续子数组，使得这&nbsp;<code>k</code><em>&nbsp;</em>个子数组各自和的最大值 <strong>最小</strong>。</p>

<p>返回分割后最小的和的最大值。</p>

<p><strong>子数组</strong> 是数组中连续的部分。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [7,2,5,10,8], k = 2
<strong>输出：</strong>18
<strong>解释：</strong>
一共有四种方法将 nums 分割为 2 个子数组。
其中最好的方式是将其分为 [7,2,5] 和 [10,8] 。
因为此时这两个子数组各自的和的最大值为18，在所有情况中最小。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3,4,5], k = 2
<strong>输出：</strong>9
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,4,4], k = 3
<strong>输出：</strong>4
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 1000</code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>6</sup></code></li>
    <li><code>1 &lt;= k &lt;= min(50, nums.length)</code></li>
</ul>

## 解题思路

**二分查找**

枚举全部分割点组合，段数与长度都会爆炸。观察到：子数组和的上限越大，所需段数越少，可行性关于上限单调。

对上限 $\textit{mid}$ 二分，贪心从左累加，超过 $\textit{mid}$ 就新开一段，判断段数是否不超过 $k$。左界为 $\max(\textit{nums})$，右界为总和。

二分找最小可行上限，把组合搜索换成线性校验。

## 解题过程

我们注意到，当子数组的和的最大值越大，子数组的个数越少，当存在一个满足条件的子数组和的最大值时，那么比这个最大值更大的子数组和的最大值一定也满足条件。也就是说，我们可以对子数组和的最大值进行二分查找，找到满足条件的最小值。

我们定义二分查找的左边界 $\textit{left} = \max(\textit{nums})$，右边界 $\textit{right} = \textit{sum}(\textit{nums})$，然后对于二分查找的每一步，我们取中间值 $\textit{mid} = \lfloor \frac{\textit{left} + \textit{right}}{2} \rfloor$，然后判断是否存在一个分割方式，使得子数组的和的最大值不超过 $\textit{mid}$，如果存在，则说明 $\textit{mid}$ 可能是满足条件的最小值，因此我们将右边界调整为 $\textit{mid}$，否则我们将左边界调整为 $\textit{mid} + 1$。

我们如何判断是否存在一个分割方式，使得子数组的和的最大值不超过 $\textit{mid}$ 呢？我们可以使用贪心的方法，从左到右遍历数组，将数组中的元素依次加入到子数组中，如果当前子数组的和大于 $\textit{mid}$，则我们将当前元素加入到下一个子数组中。如果我们能够将数组分割成不超过 $k$ 个子数组，且每个子数组的和的最大值不超过 $\textit{mid}$，则说明 $\textit{mid}$ 是满足条件的最小值，否则 $\textit{mid}$ 不是满足条件的最小值。

时间复杂度 $O(n \log m)$，空间复杂度 $O(1)$。其中 $n$ 和 $m$ 分别是数组的长度和数组所有元素的和。

## TypeScript 答案

```ts
function splitArray(nums: number[], k: number): number {
    let l = Math.max(...nums);
    let r = nums.reduce((a, b) => a + b);

    const check = (mx: number) => {
        let [s, cnt] = [0, 0];
        for (const x of nums) {
            s += x;
            if (s > mx) {
                s = x;
                if (++cnt === k) return false;
            }
        }
        return true;
    };

    while (l < r) {
        const mid = (l + r) >> 1;
        if (check(mid)) {
            r = mid;
        } else {
            l = mid + 1;
        }
    }
    return l;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0410.Split%20Array%20Largest%20Sum/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
