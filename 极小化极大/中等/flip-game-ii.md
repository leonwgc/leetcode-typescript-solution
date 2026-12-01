# 294. 翻转游戏 II

极小化极大 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/flip-game-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>你和朋友玩一个叫做「翻转游戏」的游戏。游戏规则如下：</p>

<p>给你一个字符串 <code>currentState</code> ，其中只含 <code>'+'</code> 和 <code>'-'</code> 。你和朋友轮流将&nbsp;<strong>连续 </strong>的两个&nbsp;<code>"++"</code>&nbsp;反转成&nbsp;<code>"--"</code> 。当一方无法进行有效的翻转时便意味着游戏结束，则另一方获胜。默认每个人都会采取最优策略。</p>

<p>请你写出一个函数来判定起始玩家 <strong>是否存在必胜的方案</strong> ：如果存在，返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>
&nbsp;

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>currentState = "++++"
<strong>输出：</strong>true
<strong>解释：</strong>起始玩家可将中间的 <code>"++"</code> 翻转变为 <code>"+--+" 从而得胜。</code></pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>currentState = "+"
<strong>输出：</strong>false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= currentState.length &lt;= 60</code></li>
    <li><code>currentState[i]</code> 不是 <code>'+'</code> 就是 <code>'-'</code></li>
    <li>不能有超过 20 个连续的&nbsp;<code>'+'</code>。</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong>请推导你算法的时间复杂度。</p>

## 解题思路

**记忆化博弈**

只要某个合法翻转能让对手进入必败状态，当前局面就能取胜。

## 解题过程

枚举相邻的两个加号，把它们换成减号后递归判断。若所有后继都必胜或无后继，就缓存并返回失败。

## TypeScript 答案

```ts
function canWin(currentState: string): boolean {
    const memo = new Map<string, boolean>();
    function win(s: string): boolean {
        if (memo.has(s)) return memo.get(s)!;
        for (let i = 0; i + 1 < s.length; i++)
            if (s.slice(i, i + 2) === '++' && !win(s.slice(0, i) + '--' + s.slice(i + 2))) {
                memo.set(s, true);
                return true;
            }
        memo.set(s, false);
        return false;
    }
    return win(currentState);
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0294.Flip%20Game%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
