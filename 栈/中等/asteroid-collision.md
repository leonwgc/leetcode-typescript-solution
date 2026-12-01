# 735. 小行星碰撞

栈 · 中等　|　[力扣原题](https://leetcode.cn/problems/asteroid-collision/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组 <code>asteroids</code>，表示在同一行的小行星。数组中小行星的索引表示它们在空间中的相对位置。</p>

<p>对于数组中的每一个元素，其绝对值表示小行星的大小，正负表示小行星的移动方向（正表示向右移动，负表示向左移动）。每一颗小行星以相同的速度移动。</p>

<p>找出碰撞后剩下的所有小行星。碰撞规则：两个小行星相互碰撞，较小的小行星会爆炸。如果两颗小行星大小相同，则两颗小行星都会爆炸。两颗移动方向相同的小行星，永远不会发生碰撞。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>asteroids = [5,10,-5]
<strong>输出：</strong>[5,10]
<b>解释：</b>10 和 -5 碰撞后只剩下 10 。 5 和 10 永远不会发生碰撞。</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>asteroids = [8,-8]
<strong>输出：</strong>[]
<b>解释：</b>8 和 -8 碰撞后，两者都发生爆炸。</pre>

<p><strong class="example">示例 3：</strong></p>

<pre>
<strong>输入：</strong>asteroids = [10,2,-5]
<strong>输出：</strong>[10]
<b>解释：</b>2 和 -5 发生碰撞后剩下 -5 。10 和 -5 发生碰撞后剩下 10 。</pre>

<p><strong class="example">示例 4：</strong></p>

<pre>
<b>输入：</b>asteroids = [3,5,-6,2,-1,4]
<b>输出：</b>[-6,2,4]
<b>解释：</b>小行星 -6 使小行星 3 和 5 爆炸，然后继续向左移动。在另一边，小行星 2 摧毁了小行星 -1。由于 2 和 4 都向右移动，它们永远不会相撞。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= asteroids.length&nbsp;&lt;= 10<sup>4</sup></code></li>
    <li><code>-1000 &lt;= asteroids[i] &lt;= 1000</code></li>
    <li><code>asteroids[i] != 0</code></li>
</ul>

## 解题思路

**栈**

行星只在「右行遇到左行」时相撞，同向或相离都不会撞。 $n\le 10^4$，模拟每一对碰撞需要按存活序列处理，栈正好保存仍向右、尚未被摧毁的行星。

正数不会与左侧相撞，直接入栈。负数则不断与栈顶的正数比质量：栈顶更小则爆炸并继续，相等则双方消失，栈顶更大则当前行星消失。

从左到右扫一遍，每个行星至多入栈出栈一次，时间 $O(n)$。

## 解题过程

我们从左到右遍历每个小行星 $x$，由于每个小行星可能与之前的多个小行星发生碰撞，考虑用栈来存储。

- 对于当前小行星，如果 $x \gt 0$，那么它一定不会跟前面的小行星发生碰撞，我们可以直接将 $x$ 入栈。
- 否则，如果栈不为空并且栈顶元素大于 $0$，且栈顶元素小于 $-x$，那么栈顶元素对应的小行星会发生爆炸，我们循环将栈顶元素出栈，直到不满足条件。此时如果栈顶元素等于 $-x$，那么两个小行星会发生爆炸，只需要将栈顶元素出栈即可；如果栈为空，或者栈顶元素小于 $0$，那么当前小行星不会发生碰撞，我们将 $x$ 入栈。

最后我们返回栈中的元素即为答案。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{asteroids}$ 的长度。

## TypeScript 答案

```ts
function asteroidCollision(asteroids: number[]): number[] {
    const stk: number[] = [];
    for (const x of asteroids) {
        if (x > 0) {
            stk.push(x);
        } else {
            while (stk.length && stk.at(-1) > 0 && stk.at(-1) < -x) {
                stk.pop();
            }
            if (stk.length && stk.at(-1) === -x) {
                stk.pop();
            } else if (!stk.length || stk.at(-1) < 0) {
                stk.push(x);
            }
        }
    }
    return stk;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0735.Asteroid%20Collision/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
