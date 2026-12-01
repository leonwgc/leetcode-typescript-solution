# 3878. 统计好子数组

单调栈 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-good-subarrays/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>。</p>

<p>如果一个 <strong>子数组</strong> 中所有元素的 <strong>按位或</strong>&nbsp;等于该子数组中&nbsp;<strong>至少出现一次</strong>&nbsp;的元素，则称其为 <strong>好</strong> 子数组。</p>

<p>返回 <code>nums</code> 中好子数组的数量。</p>

<p><strong>子数组</strong> 是数组中一段连续的 <strong>非空</strong> 元素序列。</p>

<p>这里，两个整数 <code>a</code> 和 <code>b</code> 的按位或表示为 <code>a | b</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [4,2,3]</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p><code>nums</code> 的子数组有：</p>

<table style="border: 1px solid black;">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">子数组</th>
            <th style="border: 1px solid black;">按位或</th>
            <th style="border: 1px solid black;">存在于子数组中</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[4]</code></td>
            <td style="border: 1px solid black;"><code>4 = 4</code></td>
            <td style="border: 1px solid black;">是</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[2]</code></td>
            <td style="border: 1px solid black;"><code>2 = 2</code></td>
            <td style="border: 1px solid black;">是</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[3]</code></td>
            <td style="border: 1px solid black;"><code>3 = 3</code></td>
            <td style="border: 1px solid black;">是</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[4, 2]</code></td>
            <td style="border: 1px solid black;"><code>4 | 2 = 6</code></td>
            <td style="border: 1px solid black;">否</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[2, 3]</code></td>
            <td style="border: 1px solid black;"><code>2 | 3 = 3</code></td>
            <td style="border: 1px solid black;">是</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;"><code>[4, 2, 3]</code></td>
            <td style="border: 1px solid black;"><code>4 | 2 | 3 = 7</code></td>
            <td style="border: 1px solid black;">否</td>
        </tr>
    </tbody>
</table>

<p>因此，<code>nums</code> 的好子数组是 <code>[4]</code>、<code>[2]</code>、<code>[3]</code> 和 <code>[2, 3]</code>。所以答案为 4。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,3,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">6</span></p>

<p><strong>解释：</strong></p>

<p><code>nums</code> 中任何包含 3 的子数组的按位或都等于 3，只包含 1 的子数组的按位或都等于 1。</p>

<p>在这两种情况下，结果都存在于子数组中，因此所有子数组都是好子数组，答案为 6。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**单调栈 + 枚举贡献**

好子数组的按位或等于其中某个元素。 $n \le 10^5$，不能枚举区间。

若或值等于 $\textit{nums}[i]$，则区间内每个数都是 $\textit{nums}[i]$ 的位子集，且该区间须包含 $i$。可用 $i$ 作为「或值贡献者」。

单调栈找出 $i$ 向左、向右能延伸到的最远边界，使中间元素均为 $\textit{nums}[i]$ 的子集。贡献为 $(i-l[i])\cdot(r[i]-i)$。

每个元素作为或值被恰好统计在以其为「栈意义下控制者」的区间内。

## 解题过程

我们可以枚举每个元素 $\textit{nums}[i]$ 作为子数组的按位或结果，统计有多少子数组的按位或恰好等于 $\textit{nums}[i]$。

若一个子数组的按位或为 $\textit{nums}[i]$，则该子数组中的所有元素都必须满足：

$$
\textit{nums}[k] \mid \textit{nums}[i] = \textit{nums}[i]
$$

即子数组中的所有元素必须是 $\textit{nums}[i]$ 的子集。我们可以使用单调栈来找到每个元素 $\textit{nums}[i]$ 的左边界 $l[i]$ 和右边界 $r[i]$，使得在区间 $(l[i], r[i])$ 内的元素都满足上述条件，且 $\textit{nums}[l[i]]$ 和 $\textit{nums}[r[i]]$ 不满足上述条件。则以 $\textit{nums}[i]$ 作为按位或结果的子数组数量为 $(i - l[i]) \cdot (r[i] - i)$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是数组的长度。

## TypeScript 答案

```ts
function countGoodSubarrays(nums: number[]): number {
    const n = nums.length;

    const l = new Array(n).fill(-1);
    const stk: number[] = [];

    for (let i = 0; i < n; i++) {
        const x = nums[i];
        while (
            stk.length &&
            nums[stk[stk.length - 1]] < x &&
            (nums[stk[stk.length - 1]] | x) === x
        ) {
            stk.pop();
        }
        l[i] = stk.length ? stk[stk.length - 1] : -1;
        stk.push(i);
    }

    const r = new Array(n).fill(n);
    stk.length = 0;

    for (let i = n - 1; i >= 0; i--) {
        while (stk.length && (nums[stk[stk.length - 1]] | nums[i]) === nums[i]) {
            stk.pop();
        }
        r[i] = stk.length ? stk[stk.length - 1] : n;
        stk.push(i);
    }

    let ans = 0;
    for (let i = 0; i < n; i++) {
        ans += (i - l[i]) * (r[i] - i);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3800-3899/3878.Count%20Good%20Subarrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
