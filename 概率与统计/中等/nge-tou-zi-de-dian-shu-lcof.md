# LCR 185. 统计结果概率

概率与统计 · 中等　|　[力扣原题](https://leetcode.cn/problems/nge-tou-zi-de-dian-shu-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>你选择掷出 <code>num</code> 个色子，请返回所有点数总和的概率。</p>

<p>你需要用一个浮点数数组返回答案，其中第 <code>i</code> 个元素代表这 <code>num</code> 个骰子所能掷出的点数集合中第 <code>i</code> 小的那个的概率。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>num = 3
<strong>输出：</strong>[0.00463,0.01389,0.02778,0.04630,0.06944,0.09722,0.11574,0.12500,0.12500,0.11574,0.09722,0.06944,0.04630,0.02778,0.01389,0.00463]
</pre>

<p><strong>示例&nbsp;2：</strong></p>

<pre>
<strong>输入：</strong>num = 5
<strong>输出:</strong>[0.00013,0.00064,0.00193,0.00450,0.00900,0.01620,0.02636,0.03922,0.05401,0.06944,0.08372,0.09452,0.10031,0.10031,0.09452,0.08372,0.06944,0.05401,0.03922,0.02636,0.01620,0.00900,0.00450,0.00193,0.00064,0.00013]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= num &lt;= 11</code></li>
</ul>

<p>&nbsp;</p>

## 解题思路

**概率动态规划**

加入一枚独立骰子，相当于把旧点数分布分别平移 1 到 6 点，每种平移的权重都是六分之一。

## 解题过程

把最小可能和作为数组的零号位置。每枚骰子使结果长度增加 5，枚举旧下标与六个点数偏移累加概率。

## TypeScript 答案

```ts
function statisticsProbability(num: number): number[] {
    let p = [1];
    for (let d = 0; d < num; d++) {
        const next = Array<number>(p.length + 5).fill(0);
        for (let i = 0; i < p.length; i++) for (let j = 0; j < 6; j++) next[i + j] += p[i] / 6;
        p = next;
    }
    return p;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9860.%20n%E4%B8%AA%E9%AA%B0%E5%AD%90%E7%9A%84%E7%82%B9%E6%95%B0/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
