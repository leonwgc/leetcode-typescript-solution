# 149. 直线上最多的点数

几何 · 困难　|　[力扣原题](https://leetcode.cn/problems/max-points-on-a-line/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个数组 <code>points</code> ，其中 <code>points[i] = [x<sub>i</sub>, y<sub>i</sub>]</code> 表示 <strong>X-Y</strong> 平面上的一个点。求最多有多少个点在同一条直线上。</p>

<p> </p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0100-0199/0149.Max%20Points%20on%20a%20Line/images/plane1.jpg" style="width: 300px; height: 294px;" />
<pre>
<strong>输入：</strong>points = [[1,1],[2,2],[3,3]]
<strong>输出：</strong>3
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0100-0199/0149.Max%20Points%20on%20a%20Line/images/plane2.jpg" style="width: 300px; height: 294px;" />
<pre>
<strong>输入：</strong>points = [[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]
<strong>输出：</strong>4
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= points.length <= 300</code></li>
    <li><code>points[i].length == 2</code></li>
    <li><code>-10<sup>4</sup> <= x<sub>i</sub>, y<sub>i</sub> <= 10<sup>4</sup></code></li>
    <li><code>points</code> 中的所有点 <strong>互不相同</strong></li>
</ul>

## 解题思路

**方向向量归一化**

固定一个基点，与它共线的其他点有相同的约分方向。整数归一化避免浮点斜率误差。

## 解题过程

用最大公约数约分横纵差，把相反方向统一为同一符号。统计最多的方向，再加上基点本身。

## TypeScript 答案

```ts
function maxPoints(points: number[][]): number {
    function gcd(a: number, b: number): number {
        return b ? gcd(b, a % b) : a;
    }
    let answer = Math.min(1, points.length);
    for (let i = 0; i < points.length; i++) {
        const counts = new Map<string, number>();
        for (let j = i + 1; j < points.length; j++) {
            let x = points[j][0] - points[i][0],
                y = points[j][1] - points[i][1];
            const g = gcd(Math.abs(x), Math.abs(y));
            x /= g;
            y /= g;
            if (x < 0 || (x === 0 && y < 0)) {
                x = -x;
                y = -y;
            }
            const k = x + ',' + y,
                n = (counts.get(k) ?? 0) + 1;
            counts.set(k, n);
            answer = Math.max(answer, n + 1);
        }
    }
    return answer;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0149.Max%20Points%20on%20a%20Line/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
