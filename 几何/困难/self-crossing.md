# 335. 路径交叉

几何 · 困难　|　[力扣原题](https://leetcode.cn/problems/self-crossing/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>distance</code><em> </em>。</p>

<p>从 <strong>X-Y</strong> 平面上的点&nbsp;<code>(0,0)</code>&nbsp;开始，先向北移动 <code>distance[0]</code> 米，然后向西移动 <code>distance[1]</code> 米，向南移动 <code>distance[2]</code> 米，向东移动 <code>distance[3]</code> 米，持续移动。也就是说，每次移动后你的方位会发生逆时针变化。</p>

<p>判断你所经过的路径是否相交。如果相交，返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0335.Self%20Crossing/images/selfcross1-plane.jpg" style="width: 400px; height: 435px;" />
<pre>
<strong>输入：</strong>distance = [2,1,1,2]
<strong>输出：</strong>true
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0335.Self%20Crossing/images/selfcross2-plane.jpg" style="width: 400px; height: 435px;" />
<pre>
<strong>输入：</strong>distance = [1,2,3,4]
<strong>输出：</strong>false
</pre>

<p><strong>示例 3：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0335.Self%20Crossing/images/selfcross3-plane.jpg" style="width: 400px; height: 435px;" />
<pre>
<strong>输入：</strong>distance = [1,1,1,1]
<strong>输出：</strong>true</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;=&nbsp;distance.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;=&nbsp;distance[i] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**局部相交判定**

不断向同一方向转弯时，第一处自交只会涉及当前边与前三、前四或前五条边。三种情况分别对应横穿、贴边和由内缩转向外跨。

## 解题过程

从第四条边开始检查这三组长度关系，等号也算相交。每组只访问至多六条边，扫描到末尾仍未命中则无自交。

## TypeScript 答案

```ts
function isSelfCrossing(d: number[]): boolean {
    for (let i = 3; i < d.length; i++) {
        if (d[i] >= d[i - 2] && d[i - 1] <= d[i - 3]) return true;
        if (i >= 4 && d[i - 1] === d[i - 3] && d[i] + d[i - 4] >= d[i - 2]) return true;
        if (
            i >= 5 &&
            d[i - 2] >= d[i - 4] &&
            d[i] + d[i - 4] >= d[i - 2] &&
            d[i - 1] <= d[i - 3] &&
            d[i - 1] + d[i - 5] >= d[i - 3]
        )
            return true;
    }
    return false;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0335.Self%20Crossing/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
