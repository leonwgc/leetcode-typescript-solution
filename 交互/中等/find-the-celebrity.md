# 277. 搜寻名人

交互 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/find-the-celebrity/)　|　[返回本类目录](../README.md)

## 题目

<p>假设你是一个专业的狗仔，参加了一个&nbsp;<code>n</code>&nbsp;人派对，其中每个人被从&nbsp;<code>0</code>&nbsp;到&nbsp;<code>n - 1</code>&nbsp;标号。在这个派对人群当中可能存在一位&nbsp;“名人”。所谓 “名人” 的定义是：其他所有&nbsp;<code>n - 1</code>&nbsp;个人都认识他/她，而他/她并不认识其他任何人。</p>

<p>现在你想要确认这个 “名人” 是谁，或者确定这里没有&nbsp;“名人”。而你唯一能做的就是问诸如 “A&nbsp;你好呀，请问你认不认识&nbsp;B呀？”&nbsp;的问题，以确定 A 是否认识 B。你需要在（渐近意义上）尽可能少的问题内来确定这位 “名人” 是谁（或者确定这里没有 “名人”）。</p>

<p>给定整数&nbsp;<code>n</code>&nbsp;和一个辅助函数&nbsp;<code>bool knows(a, b)</code>&nbsp;用来获取&nbsp;<code>a</code> 是否认识&nbsp;<code>b</code>。实现一个函数&nbsp;<code>int findCelebrity(n)</code>。派对最多只会有一个 “名人” 参加。</p>

<p>若&nbsp;“名人” 存在，请返回他/她的编号；若&nbsp;“名人”&nbsp;不存在，请返回&nbsp;<code>-1</code>。</p>

<p><strong>注意</strong>&nbsp;<code>n x n</code>&nbsp;的二维数组&nbsp;<code>graph</code>&nbsp;给定的输入并不是&nbsp;<strong>直接</strong>&nbsp;提供给你的，而是&nbsp;<strong>只能</strong>&nbsp;通过辅助函数 <code>knows</code>&nbsp;获取。<code>graph[i][j] == 1</code>&nbsp;表示&nbsp;<code>i</code> 认识 <code>j</code>，而&nbsp;<code>graph[i][j] == 0</code>&nbsp;表示&nbsp;<code>j</code>&nbsp;不认识&nbsp;<code>i</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0277.Find%20the%20Celebrity/images/g1.jpg" style="width: 224px; height: 145px;" />
<pre>
<strong>输入: </strong>graph = [[1,1,0],[0,1,0],[1,1,1]]
<strong>输出: </strong>1
<strong>解释: </strong>有编号分别为 0、1 和 2 的三个人。graph[i][j] = 1 代表编号为 i 的人认识编号为 j 的人，而 graph[i][j] = 0 则代表编号为 i 的人不认识编号为 j 的人。“名人” 是编号 1 的人，因为 0 和 2 均认识他/她，但 1 不认识任何人。
</pre>
<strong> </strong>

<p><strong><strong class="example">示例&nbsp;2:</strong></strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0277.Find%20the%20Celebrity/images/g2.jpg" style="width: 224px; height: 145px;" />
<pre>
<strong>输入: </strong>graph = [[1,0,1],[1,1,0],[0,1,1]]
<strong>输出: </strong>-1
<strong>解释: </strong>没有 “名人”
</pre>

<p><strong>&nbsp;</strong></p>
<strong> </strong>

<p><strong><strong>提示：</strong></strong></p>
<strong> </strong>

<ul>
    <li><code>n == graph.length == graph[i].length</code></li>
    <li><code>2 &lt;= n &lt;= 100</code></li>
    <li><code>graph[i][j]</code> 是 <code>0</code> 或 <code>1</code></li>
    <li><code>graph[i][i] == 1</code></li>
</ul>
<strong> </strong>

<p><strong>&nbsp;</strong></p>
<strong> </strong>

<p><strong><strong>进阶：</strong></strong>如果允许调用 API <code>knows</code> 的最大次数为 <code>3 * n</code> ，你可以设计一个不超过最大调用次数的解决方案吗？</p>
<strong> </strong>

<ol>
</ol>
<strong> </strong>

## 解题思路

**双遍候选淘汰**

若 a 认识 b，a 就不可能是名人；否则 b 不可能是名人。一次查询可淘汰一个候选。

## 解题过程

先线性扫描保留唯一可能的人，再逐一验证其他人都认识他且他不认识其他人。任一条件失败就返回 -1。

## TypeScript 答案

```ts
function solution(knows: (a: number, b: number) => boolean): (n: number) => number {
    return (n) => {
        let c = 0;
        for (let i = 1; i < n; i++) if (knows(c, i)) c = i;
        for (let i = 0; i < n; i++) if (i !== c && (knows(c, i) || !knows(i, c))) return -1;
        return c;
    };
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0277.Find%20the%20Celebrity/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
