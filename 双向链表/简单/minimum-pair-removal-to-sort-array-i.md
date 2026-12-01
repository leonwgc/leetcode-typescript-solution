# 3507. 移除最小数对使数组有序 I

双向链表 · 简单　|　[力扣原题](https://leetcode.cn/problems/minimum-pair-removal-to-sort-array-i/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个数组 <code>nums</code>，你可以执行以下操作任意次数：</p>

<ul>
    <li>选择 <strong>相邻&nbsp;</strong>元素对中 <strong>和最小</strong> 的一对。如果存在多个这样的对，选择最左边的一个。</li>
    <li>用它们的和替换这对元素。</li>
</ul>

<p>返回将数组变为&nbsp;<strong>非递减&nbsp;</strong>所需的&nbsp;<strong>最小操作次数&nbsp;</strong>。</p>

<p>如果一个数组中每个元素都大于或等于它前一个元素（如果存在的话），则称该数组为<strong>非递减</strong>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [5,2,3,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>元素对 <code>(3,1)</code> 的和最小，为 4。替换后&nbsp;<code>nums = [5,2,4]</code>。</li>
    <li>元素对 <code>(2,4)</code> 的和为 6。替换后&nbsp;<code>nums = [5,6]</code>。</li>
</ul>

<p>数组 <code>nums</code> 在两次操作后变为非递减。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,2]</span></p>

<p><strong>输出：</strong> <span class="example-io">0</span></p>

<p><strong>解释：</strong></p>

<p>数组 <code>nums</code> 已经是非递减的。</p>
</div>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 50</code></li>
    <li><code>-1000&nbsp;&lt;= nums[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**模拟**

$n \le 50$，每次将相邻和最小的一对合并，操作次数不超过 $n-1$。直接模拟：每轮扫描相邻和、替换并删除右侧元素，直到数组非递减。

无需维护更复杂的结构；平方级扫描已落在约束之内。

## 解题过程

我们定义一个函数 $\textit{is\_non\_decreasing}(a)$，用于判断数组 $a$ 是否为非递减数组。

我们使用一个循环，直到数组 $\textit{arr}$ 为非递减数组为止。在每次循环中，我们找到数组 $\textit{arr}$ 中相邻元素对的和的最小值，并记录该对的左边元素的下标 $k$。然后，我们将该对的和替换左边的元素，并删除右边的元素。最后，我们返回操作的次数。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 为数组的长度。

## TypeScript 答案

```ts
function minimumPairRemoval(nums: number[]): number {
    const arr = nums.slice();
    let ans = 0;
    const isNonDecreasing = (a: number[]): boolean => {
        for (let i = 1; i < a.length; i++) {
            if (a[i] < a[i - 1]) {
                return false;
            }
        }
        return true;
    };
    while (!isNonDecreasing(arr)) {
        let k = 0;
        let s = arr[0] + arr[1];
        for (let i = 1; i < arr.length - 1; ++i) {
            const t = arr[i] + arr[i + 1];
            if (s > t) {
                s = t;
                k = i;
            }
        }
        arr[k] = s;
        arr.splice(k + 1, 1);
        ans++;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3507.Minimum%20Pair%20Removal%20to%20Sort%20Array%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
