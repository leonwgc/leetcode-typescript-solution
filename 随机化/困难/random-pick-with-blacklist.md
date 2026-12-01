# 710. 黑名单中的随机数

随机化 · 困难　|　[力扣原题](https://leetcode.cn/problems/random-pick-with-blacklist/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数 <code>n</code> 和一个 <strong>无重复</strong> 黑名单整数数组&nbsp;<code>blacklist</code>&nbsp;。设计一种算法，从 <code>[0, n - 1]</code> 范围内的任意整数中选取一个&nbsp;<strong>未加入&nbsp;</strong>黑名单&nbsp;<code>blacklist</code>&nbsp;的整数。任何在上述范围内且不在黑名单&nbsp;<code>blacklist</code>&nbsp;中的整数都应该有 <strong>同等的可能性</strong> 被返回。</p>

<p>优化你的算法，使它最小化调用语言 <strong>内置</strong> 随机函数的次数。</p>

<p>实现&nbsp;<code>Solution</code>&nbsp;类:</p>

<ul>
    <li><code>Solution(int n, int[] blacklist)</code>&nbsp;初始化整数 <code>n</code> 和被加入黑名单&nbsp;<code>blacklist</code>&nbsp;的整数</li>
    <li><code>int pick()</code>&nbsp;返回一个范围为 <code>[0, n - 1]</code> 且不在黑名单&nbsp;<code>blacklist</code> 中的随机整数</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入</strong>
["Solution", "pick", "pick", "pick", "pick", "pick", "pick", "pick"]
[[7, [2, 3, 5]], [], [], [], [], [], [], []]
<strong>输出</strong>
[null, 0, 4, 1, 6, 1, 0, 4]

<b>解释
</b>Solution solution = new Solution(7, [2, 3, 5]);
solution.pick(); // 返回0，任何[0,1,4,6]的整数都可以。注意，对于每一个pick的调用，
                 // 0、1、4和6的返回概率必须相等(即概率为1/4)。
solution.pick(); // 返回 4
solution.pick(); // 返回 1
solution.pick(); // 返回 6
solution.pick(); // 返回 1
solution.pick(); // 返回 0
solution.pick(); // 返回 4
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= blacklist.length &lt;= min(10<sup>5</sup>, n - 1)</code></li>
    <li><code>0 &lt;= blacklist[i] &lt; n</code></li>
    <li><code>blacklist</code>&nbsp;中所有值都 <strong>不同</strong></li>
    <li>&nbsp;<code>pick</code>&nbsp;最多被调用&nbsp;<code>2 * 10<sup>4</sup></code>&nbsp;次</li>
</ul>

## 解题思路

**黑名单重映射**

设白名单大小为 m。低位区间内的黑名单元素和高位区间内的白名单元素数量相同，可以一一配对。

## 解题过程

将低位黑名单编号依次映射到从 m 开始的合法值。每次在低位区间均匀取数，查表替换即可。

## TypeScript 答案

```ts
class Solution {
    private limit: number;
    private mapping = new Map<number, number>();
    constructor(n: number, blacklist: number[]) {
        this.limit = n - blacklist.length;
        const forbidden = new Set(blacklist);
        let next = this.limit;
        for (const x of blacklist)
            if (x < this.limit) {
                while (forbidden.has(next)) next++;
                this.mapping.set(x, next++);
            }
    }
    pick(): number {
        const x = Math.floor(Math.random() * this.limit);
        return this.mapping.get(x) ?? x;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0710.Random%20Pick%20with%20Blacklist/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
