# 1405. 最长快乐字符串

堆（优先队列） · 中等　|　[力扣原题](https://leetcode.cn/problems/longest-happy-string/)　|　[返回本类目录](../README.md)

## 题目

<p>如果字符串中不含有任何 <code>&#39;aaa&#39;</code>，<code>&#39;bbb&#39;</code> 或 <code>&#39;ccc&#39;</code> 这样的字符串作为子串，那么该字符串就是一个「快乐字符串」。</p>

<p>给你三个整数 <code>a</code>，<code>b</code> ，<code>c</code>，请你返回 <strong>任意一个</strong> 满足下列全部条件的字符串 <code>s</code>：</p>

<ul>
    <li><code>s</code> 是一个尽可能长的快乐字符串。</li>
    <li><code>s</code> 中 <strong>最多</strong> 有<code>a</code> 个字母 <code>&#39;a&#39;</code>、<code>b</code>&nbsp;个字母 <code>&#39;b&#39;</code>、<code>c</code> 个字母 <code>&#39;c&#39;</code> 。</li>
    <li><code>s </code>中只含有 <code>&#39;a&#39;</code>、<code>&#39;b&#39;</code> 、<code>&#39;c&#39;</code> 三种字母。</li>
</ul>

<p>如果不存在这样的字符串 <code>s</code> ，请返回一个空字符串 <code>&quot;&quot;</code>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>a = 1, b = 1, c = 7
<strong>输出：</strong>&quot;ccaccbcc&quot;
<strong>解释：</strong>&quot;ccbccacc&quot; 也是一种正确答案。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>a = 2, b = 2, c = 1
<strong>输出：</strong>&quot;aabbc&quot;
</pre>

<p><strong>示例 3：</strong></p>

<pre><strong>输入：</strong>a = 7, b = 1, c = 0
<strong>输出：</strong>&quot;aabaa&quot;
<strong>解释：</strong>这是该测试用例的唯一正确答案。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= a, b, c &lt;= 100</code></li>
    <li><code>a + b + c &gt; 0</code></li>
</ul>

## 解题思路

**贪心 + 优先队列**

$a+b+c\le 300$，搜索所有合法串可以做，但最优解具有明确的局部规则：应尽量使用剩余次数最多的字母，同时禁止连续三个相同字符。

若当前结尾已是两个相同字母，则必须改用次多的字母打断。用大根堆按剩余次数取顶，不合法时改取堆中下一个，用完再将剩余次数压回。

当无法再放入任何字母而不破坏约束时停止，得到的即最长快乐字符串。

## 解题过程

贪心，优先选择剩余最多的字符，通过优先队列或排序，确保每次选到的字符都是剩余最多的（为了避免出现连续 3 个一样的字符，一些情况需要选择剩余第二多的字符）。

## TypeScript 答案

```ts
function longestDiverseString(a: number, b: number, c: number): string {
    const pq = new PriorityQueue<number[]>((a, b) => b[1] - a[1]);

    if (a > 0) pq.enqueue(['a'.charCodeAt(0), a]);
    if (b > 0) pq.enqueue(['b'.charCodeAt(0), b]);
    if (c > 0) pq.enqueue(['c'.charCodeAt(0), c]);

    const sb: number[] = [];

    while (!pq.isEmpty()) {
        const cur = pq.dequeue();
        const n = sb.length;

        if (n >= 2 && sb[n - 1] === cur[0] && sb[n - 2] === cur[0]) {
            if (pq.isEmpty()) break;

            const next = pq.dequeue();
            sb.push(next[0]);

            if (next[1] > 1) {
                next[1]--;
                pq.enqueue(next);
            }
            pq.enqueue(cur);
        } else {
            sb.push(cur[0]);
            if (cur[1] > 1) {
                cur[1]--;
                pq.enqueue(cur);
            }
        }
    }

    return String.fromCharCode(...sb);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1400-1499/1405.Longest%20Happy%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
