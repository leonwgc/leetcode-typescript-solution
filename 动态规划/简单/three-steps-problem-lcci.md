# 面试题 08.01. 三步问题

动态规划 · 简单　|　[力扣原题](https://leetcode.cn/problems/three-steps-problem-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>三步问题。有个小孩正在上楼梯，楼梯有n阶台阶，小孩一次可以上1阶、2阶或3阶。实现一种方法，计算小孩有多少种上楼梯的方式。结果可能很大，你需要对结果模1000000007。</p>

<p> <strong>示例1:</strong></p>

<pre>
<strong> 输入</strong>：n = 3
<strong> 输出</strong>：4
<strong> 说明</strong>: 有四种走法
</pre>

<p> <strong>示例2:</strong></p>

<pre>
<strong> 输入</strong>：n = 5
<strong> 输出</strong>：13
</pre>

<p> <strong>提示:</strong></p>

<ol>
<li>n范围在[1, 1000000]之间</li>
</ol>

## 解题思路

**动态规划**

到第 i 阶的最后一步可以来自前三阶。把空路径计为一种，可统一处理起点。

## 解题过程

从零阶开始迭代，每次把此前三项相加后取模，窗口向前移动一格。只保存三个数。

## TypeScript 答案

```ts
function waysToStep(n: number): number {
    let a = 0,
        b = 0,
        c = 1;
    for (let i = 0; i < n; i++) {
        [a, b, c] = [b, c, (a + b + c) % 1000000007];
    }
    return c;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/08.01.Three%20Steps%20Problem/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
