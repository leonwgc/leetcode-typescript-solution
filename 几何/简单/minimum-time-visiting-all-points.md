# 1266. 访问所有点的最小时间

几何 · 简单　|　[力扣原题](https://leetcode.cn/problems/minimum-time-visiting-all-points/)　|　[返回本类目录](../README.md)

## 题目

<p>平面上有 <code>n</code> 个点，点的位置用整数坐标表示 <code>points[i] = [x<sub>i</sub>, y<sub>i</sub>]</code> 。请你计算访问所有这些点需要的 <strong>最小时间</strong>（以秒为单位）。</p>

<p>你需要按照下面的规则在平面上移动：</p>

<ul>
    <li>每一秒内，你可以：
    <ul>
        <li>沿水平方向移动一个单位长度，或者</li>
        <li>沿竖直方向移动一个单位长度，或者</li>
        <li>跨过对角线移动 <code>sqrt(2)</code> 个单位长度（可以看作在一秒内向水平和竖直方向各移动一个单位长度）。</li>
    </ul>
    </li>
    <li>必须按照数组中出现的顺序来访问这些点。</li>
    <li>在访问某个点时，可以经过该点后面出现的点，但经过的那些点不算作有效访问。</li>
</ul>

<p> </p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1266.Minimum%20Time%20Visiting%20All%20Points/images/1626_example_1.png" style="height: 428px; width: 500px;" /></p>

<pre>
<strong>输入：</strong>points = [[1,1],[3,4],[-1,0]]
<strong>输出：</strong>7
<strong>解释：</strong>一条最佳的访问路径是： <strong>[1,1]</strong> -> [2,2] -> [3,3] -> <strong>[3,4] </strong>-> [2,3] -> [1,2] -> [0,1] -> <strong>[-1,0]</strong>
从 [1,1] 到 [3,4] 需要 3 秒
从 [3,4] 到 [-1,0] 需要 4 秒
一共需要 7 秒</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>points = [[3,2],[-2,2]]
<strong>输出：</strong>5
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>points.length == n</code></li>
    <li><code>1 <= n <= 100</code></li>
    <li><code>points[i].length == 2</code></li>
    <li><code>-1000 <= points[i][0], points[i][1] <= 1000</code></li>
</ul>

## 解题思路

**模拟**

平面上每秒可走八个方向，相邻点之间最短时间是切比雪夫距离 $\max(|\Delta x|,|\Delta y|)$：对角一步同时消耗两个方向的差距。点按给定顺序访问，总时间即相邻切比雪夫距离之和。 $n \le 100$，线性累加即可。

## 解题过程

对于两个点 $p_1=(x_1, y_1)$ 和 $p_2=(x_2, y_2)$，横坐标和纵坐标分别移动的距离分别为 $d_x = |x_1 - x_2|$ 和 $d_y = |y_1 - y_2|$。

如果 $d_x \ge d_y$，则沿对角线移动 $d_y$，再沿水平方向移动 $d_x - d_y$；如果 $d_x < d_y$，则沿对角线移动 $d_x$，再沿竖直方向移动 $d_y - d_x$。因此，两个点之间的最短距离为 $\max(d_x, d_y)$。

我们可以遍历所有的点对，计算出每个点对之间的最短距离，然后求和即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为点的个数。

## TypeScript 答案

```ts
function minTimeToVisitAllPoints(points: number[][]): number {
    let ans = 0;
    for (let i = 1; i < points.length; i++) {
        const dx = Math.abs(points[i][0] - points[i - 1][0]);
        const dy = Math.abs(points[i][1] - points[i - 1][1]);
        ans += Math.max(dx, dy);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1266.Minimum%20Time%20Visiting%20All%20Points/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
