# 3189. 得到一个和平棋盘的最少步骤

计数排序 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/minimum-moves-to-get-a-peaceful-board/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个长度为&nbsp;<code>n</code>&nbsp;的二维数组&nbsp;<code>rooks</code>，其中&nbsp;<code>rooks[i] = [x<sub>i</sub>, y<sub>i</sub>]</code>&nbsp;表示 <code>n x n</code>&nbsp;棋盘上一个车的位置。你的任务是每次在垂直或水平方向上移动&nbsp;<strong>1 格</strong>&nbsp;车（到一个相邻的格子）使得棋盘变得&nbsp;<strong>和平</strong>。</p>

<p>如果每行每列都 <strong>只有</strong> 一个车，那么这块棋盘就是和平的。</p>

<p>返回获得和平棋盘所需的 <strong>最少</strong> 步数。</p>

<p><strong>注意 任何时刻&nbsp;</strong>两个车都不能在同一个格子。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">rooks = [[0,0],[1,0],[1,1]]</span></p>

<p><span class="example-io"><b>输出：</b>3</span></p>

<p><strong>解释：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3100-3199/3189.Minimum%20Moves%20to%20Get%20a%20Peaceful%20Board/images/1719285456-CnJqJS-ex1-edited.gif" style="width: 200px; height: 200px;" /></div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">rooks = [[0,0],[0,1],[0,2],[0,3]]</span></p>

<p><span class="example-io"><b>输出：</b></span><span class="example-io">6</span></p>

<p><strong>解释：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3100-3199/3189.Minimum%20Moves%20to%20Get%20a%20Peaceful%20Board/images/1719285456-wtGRzv-ex2-edited.gif" style="width: 200px; height: 200px;" /></div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n == rooks.length &lt;= 500</code></li>
    <li><code>0 &lt;= x<sub>i</sub>, y<sub>i</sub> &lt;= n - 1</code></li>
    <li>输入保证没有两个车在相同的格子。</li>
</ul>

## 解题思路

**贪心**

车只能四向平移，目标是每行每列恰一车。行与列的冲突互相独立，二维匹配没有必要。

把车按行坐标排序后，第 $i$ 小的行应落到行 $i$，列同理。交换任意两车的目标只会不减总步数。

两次排序分别累加 $|x-i|$ 与 $|y-j|$。曼哈顿步数在行列上可加。

## 解题过程

我们可以将所有的车按照横坐标排序，然后将车按顺序分配给每一行，计算每个车到目标位置的距离之和。然后将所有的车按照纵坐标排序，按照同样的方法计算每个车到目标位置的距离之和。最后将两个距离之和相加即为答案。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 为车的数量。

## TypeScript 答案

```ts
function minMoves(rooks: number[][]): number {
    rooks.sort((a, b) => a[0] - b[0]);
    let ans = rooks.reduce((sum, rook, i) => sum + Math.abs(rook[0] - i), 0);
    rooks.sort((a, b) => a[1] - b[1]);
    ans += rooks.reduce((sum, rook, j) => sum + Math.abs(rook[1] - j), 0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3100-3199/3189.Minimum%20Moves%20to%20Get%20a%20Peaceful%20Board/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
