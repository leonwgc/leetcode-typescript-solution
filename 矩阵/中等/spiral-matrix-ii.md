# 59. 螺旋矩阵 II

矩阵 · 中等　|　[力扣原题](https://leetcode.cn/problems/spiral-matrix-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个正整数 <code>n</code> ，生成一个包含 <code>1</code> 到 <code>n<sup>2</sup></code> 所有元素，且元素按顺时针顺序螺旋排列的 <code>n x n</code> 正方形矩阵 <code>matrix</code> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0059.Spiral%20Matrix%20II/images/spiraln.jpg" style="width: 242px; height: 242px;" />
<pre>
<strong>输入：</strong>n = 3
<strong>输出：</strong>[[1,2,3],[8,9,4],[7,6,5]]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 1
<strong>输出：</strong>[[1]]
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= n <= 20</code></li>
</ul>

## 解题思路

**模拟**

与螺旋读取相对，本题要把 $1$ 到 $n^2$ 按同样顺序填入方阵。若按层填充、每层四条边分别赋值再收缩边界， $n \le 20$ 可以通过，但边界同样容易写错。

沿当前方向前进，下一步越界或已填则右转。空白格子为 $0$，已填非零，因此不必另开访问数组。

用方向数组循环四种走法，依次填入即可。

## 解题过程

我们可以直接模拟螺旋矩阵的生成过程。

定义一个二维数组 $\textit{ans}$，用于存储螺旋矩阵。用 $i$ 和 $j$ 分别表示当前位置的行号和列号，用 $k$ 表示当前的方向编号， $\textit{dirs}$ 表示方向编号与方向的对应关系。

从 $1$ 开始，依次填入矩阵中的每个位置。每次填入一个位置后，计算下一个位置的行号和列号，如果下一个位置不在矩阵中或者已经被填过，则改变方向，再计算下一个位置的行号和列号。

时间复杂度 $O(n^2)$，空间复杂度 $O(1)$。其中 $n$ 是矩阵的边长。

## TypeScript 答案

```ts
function generateMatrix(n: number): number[][] {
    const ans: number[][] = Array.from({ length: n }, () => Array(n).fill(0));
    const dirs = [0, 1, 0, -1, 0];
    let [i, j, k] = [0, 0, 0];
    for (let v = 1; v <= n * n; v++) {
        ans[i][j] = v;
        const [x, y] = [i + dirs[k], j + dirs[k + 1]];
        if (x < 0 || x >= n || y < 0 || y >= n || ans[x][y] !== 0) {
            k = (k + 1) % 4;
        }
        i += dirs[k];
        j += dirs[k + 1];
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0059.Spiral%20Matrix%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
