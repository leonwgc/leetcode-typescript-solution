# 3739. 统计主要元素子数组数目 II

归并排序 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-subarrays-with-majority-element-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>target</code>。</p>

<p>返回数组 <code>nums</code> 中满足 <code>target</code> 是&nbsp;<strong>主要元素&nbsp;</strong>的&nbsp;<strong>子数组&nbsp;</strong>的数目。</p>

<p>一个子数组的&nbsp;<strong>主要元素&nbsp;</strong>是指该元素在该子数组中出现的次数&nbsp;<strong>严格大于&nbsp;</strong>其长度的&nbsp;<strong>一半&nbsp;</strong>。</p>

<p><strong>子数组&nbsp;</strong>是数组中的一段连续且&nbsp;<b>非空&nbsp;</b>的元素序列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [1,2,2,3], target = 2</span></p>

<p><strong>输出:</strong> <span class="example-io">5</span></p>

<p><strong>解释:</strong></p>

<p>以 <code>target = 2</code> 为主要元素的子数组有:</p>

<ul>
    <li><code>nums[1..1] = [2]</code></li>
    <li><code>nums[2..2] = [2]</code></li>
    <li><code>nums[1..2] = [2,2]</code></li>
    <li><code>nums[0..2] = [1,2,2]</code></li>
    <li><code>nums[1..3] = [2,2,3]</code></li>
</ul>

<p>因此共有 5 个这样的子数组。</p>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [1,1,1,1], target = 1</span></p>

<p><strong>输出:</strong> <span class="example-io">10</span></p>

<p><strong>解释: </strong></p>

<p>所有 10 个子数组都以 1 为主要元素。</p>
</div>

<p><strong class="example">示例 3:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [1,2,3], target = 4</span></p>

<p><strong>输出:</strong> <span class="example-io">0</span></p>

<p><strong>解释:</strong></p>

<p><code>target = 4</code> 完全没有出现在 <code>nums</code> 中。因此，不可能有任何以 4 为主要元素的子数组。故答案为 0。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>​​​​​​​9</sup></code></li>
    <li><code>1 &lt;= target &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**树状数组**

上一题的平方枚举在更长数组上不够。把 $\textit{target}$ 看成 $+1$、其余看成 $-1$，主要元素等价于子段和大于 $0$。枚举右端点时，需要统计更小的前缀和个数，树状数组在平移后的值域 $[-n,n]$ 上完成。

## 解题过程

根据题目描述，我们可以将数组中等于 $\textit{target}$ 的元素视为 $1$，不等于 $\textit{target}$ 的元素视为 $-1$。这样 $\textit{target}$ 是子数组的主要元素等价于该子数组中 $1$ 的数量严格大于 $-1$ 的数量，即子数组的和严格大于 $0$。

我们可以枚举以每个位置结尾的子数组，记当前位置前缀和为 $s$，则以该位置结尾的子数组中和大于 $0$ 的子数组数目等价于前缀和小于 $s$ 的前缀和的数量。我们可以使用树状数组来维护前缀和的出现次数，从而高效地计算出答案。前缀和的数据范围为 $[-n, n]$，我们可以将前缀和整体右移 $n+1$ 个单位，使其变为 $[1, 2n+1]$。

时间复杂度 $O(n \log n)$，空间复杂度 $O(n)$。其中 $n$ 是数组的长度。

## TypeScript 答案

```ts
class BinaryIndexedTree {
    private n: number;
    private c: number[];

    constructor(n: number) {
        this.n = n;
        this.c = Array(n + 1).fill(0);
    }

    update(x: number, delta: number): void {
        for (; x <= this.n; x += x & -x) {
            this.c[x] += delta;
        }
    }

    query(x: number): number {
        let s = 0;
        for (; x > 0; x -= x & -x) {
            s += this.c[x];
        }
        return s;
    }
}

function countMajoritySubarrays(nums: number[], target: number): number {
    const n = nums.length;
    const tree = new BinaryIndexedTree(2 * n + 1);
    let s = n + 1;
    tree.update(s, 1);
    let ans = 0;
    for (const x of nums) {
        s += x === target ? 1 : -1;
        ans += tree.query(s - 1);
        tree.update(s, 1);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3700-3799/3739.Count%20Subarrays%20With%20Majority%20Element%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
