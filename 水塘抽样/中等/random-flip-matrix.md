# 519. 随机翻转矩阵

水塘抽样 · 中等　|　[力扣原题](https://leetcode.cn/problems/random-flip-matrix/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个 <code>m x n</code> 的二元矩阵 <code>matrix</code> ，且所有值被初始化为 <code>0</code> 。请你设计一个算法，随机选取一个满足&nbsp;<code>matrix[i][j] == 0</code> 的下标&nbsp;<code>(i, j)</code> ，并将它的值变为 <code>1</code> 。所有满足 <code>matrix[i][j] == 0</code> 的下标 <code>(i, j)</code> 被选取的概率应当均等。</p>

<p>尽量最少调用内置的随机函数，并且优化时间和空间复杂度。</p>

<p>实现 <code>Solution</code> 类：</p>

<ul>
    <li><code>Solution(int m, int n)</code> 使用二元矩阵的大小 <code>m</code> 和 <code>n</code> 初始化该对象</li>
    <li><code>int[] flip()</code> 返回一个满足&nbsp;<code>matrix[i][j] == 0</code> 的随机下标 <code>[i, j]</code> ，并将其对应格子中的值变为 <code>1</code></li>
    <li><code>void reset()</code> 将矩阵中所有的值重置为 <code>0</code></li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入</strong>
["Solution", "flip", "flip", "flip", "reset", "flip"]
[[3, 1], [], [], [], [], []]
<strong>输出</strong>
[null, [1, 0], [2, 0], [0, 0], null, [2, 0]]

<strong>解释</strong>
Solution solution = new Solution(3, 1);
solution.flip();  // 返回 [1, 0]，此时返回 [0,0]、[1,0] 和 [2,0] 的概率应当相同
solution.flip();  // 返回 [2, 0]，因为 [1,0] 已经返回过了，此时返回 [2,0] 和 [0,0] 的概率应当相同
solution.flip();  // 返回 [0, 0]，根据前面已经返回过的下标，此时只能返回 [0,0]
solution.reset(); // 所有值都重置为 0 ，并可以再次选择下标返回
solution.flip();  // 返回 [2, 0]，此时返回 [0,0]、[1,0] 和 [2,0] 的概率应当相同</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= m, n &lt;= 10<sup>4</sup></code></li>
    <li>每次调用<code>flip</code> 时，矩阵中至少存在一个值为 0 的格子。</li>
    <li>最多调用 <code>1000</code> 次 <code>flip</code> 和 <code>reset</code> 方法。</li>
</ul>

## 解题思路

**稀疏随机置换**

把矩阵展平为一列位置。每次从剩余前缀中均匀抽一格，然后用剩余前缀最后一格填补空位。

## 解题过程

哈希表仅记录移动过的位置。抽取后缩短有效前缀，将实际编号还原为行列。重置时清空映射并恢复长度。

## TypeScript 答案

```ts
class Solution {
    private remaining: number;
    private moved = new Map<number, number>();
    constructor(
        private m: number,
        private n: number,
    ) {
        this.remaining = m * n;
    }
    flip(): number[] {
        const i = Math.floor(Math.random() * this.remaining),
            cell = this.moved.get(i) ?? i;
        const tail = --this.remaining;
        this.moved.set(i, this.moved.get(tail) ?? tail);
        return [Math.floor(cell / this.n), cell % this.n];
    }
    reset(): void {
        this.moved.clear();
        this.remaining = this.m * this.n;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0500-0599/0519.Random%20Flip%20Matrix/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
