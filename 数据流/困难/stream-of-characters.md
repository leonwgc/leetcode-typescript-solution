# 1032. 字符流

数据流 · 困难　|　[力扣原题](https://leetcode.cn/problems/stream-of-characters/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个算法：接收一个字符流，并检查这些字符的后缀是否是字符串数组 <code>words</code> 中的一个字符串。</p>

<p>例如，<code>words = ["abc", "xyz"]</code> 且字符流中逐个依次加入 4 个字符 <code>'a'</code>、<code>'x'</code>、<code>'y'</code> 和 <code>'z'</code> ，你所设计的算法应当可以检测到&nbsp;<code>"axyz"</code> 的后缀 <code>"xyz"</code> 与&nbsp;<code>words</code> 中的字符串 <code>"xyz"</code> 匹配。</p>

<p>按下述要求实现 <code>StreamChecker</code> 类：</p>

<ul>
    <li><code>StreamChecker(String[] words)</code> ：构造函数，用字符串数组&nbsp;<code>words</code> 初始化数据结构。</li>
    <li><code>boolean query(char letter)</code>：从字符流中接收一个新字符，如果字符流中的任一非空后缀能匹配 <code>words</code> 中的某一字符串，返回 <code>true</code> ；否则，返回 <code>false</code>。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["StreamChecker", "query", "query", "query", "query", "query", "query", "query", "query", "query", "query", "query", "query"]
[[["cd", "f", "kl"]], ["a"], ["b"], ["c"], ["d"], ["e"], ["f"], ["g"], ["h"], ["i"], ["j"], ["k"], ["l"]]
<strong>输出：</strong>
[null, false, false, false, true, false, true, false, false, false, false, false, true]

<strong>解释：</strong>
StreamChecker streamChecker = new StreamChecker(["cd", "f", "kl"]);
streamChecker.query("a"); // 返回 False
streamChecker.query("b"); // 返回 False
streamChecker.query("c"); // 返回n False
streamChecker.query("d"); // 返回 True ，因为 'cd' 在 words 中
streamChecker.query("e"); // 返回 False
streamChecker.query("f"); // 返回 True ，因为 'f' 在 words 中
streamChecker.query("g"); // 返回 False
streamChecker.query("h"); // 返回 False
streamChecker.query("i"); // 返回 False
streamChecker.query("j"); // 返回 False
streamChecker.query("k"); // 返回 False
streamChecker.query("l"); // 返回 True ，因为 'kl' 在 words 中
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= words.length &lt;= 2000</code></li>
    <li><code>1 &lt;= words[i].length &lt;= 200</code></li>
    <li><code>words[i]</code> 由小写英文字母组成</li>
    <li><code>letter</code> 是一个小写英文字母</li>
    <li>最多调用查询 <code>4 * 10<sup>4</sup></code> 次</li>
</ul>

## 解题思路

**反向字典树**

新字符抵达后，只需判断最新字符组成的某个后缀是否是词。逆序插入字典后，后缀查询变成前缀遍历。

## 解题过程

维护长度不超过最长词的环形缓冲。每次从最新字符向过去沿树下降，遇到终点即成功，遇到不存在的边即失败。

## TypeScript 答案

```ts
class WordNode {
    children = new Map<string, WordNode>();
    end = false;
}
class StreamChecker {
    private root = new WordNode();
    private buffer: string[];
    private total = 0;
    constructor(words: string[]) {
        this.buffer = Array(Math.max(...words.map((w) => w.length)));
        for (const w of words) {
            let n = this.root;
            for (let i = w.length - 1; i >= 0; i--) {
                const c = w[i];
                if (!n.children.has(c)) n.children.set(c, new WordNode());
                n = n.children.get(c)!;
            }
            n.end = true;
        }
    }
    query(letter: string): boolean {
        const size = this.buffer.length;
        this.buffer[this.total++ % size] = letter;
        let n = this.root;
        for (let d = 1; d <= Math.min(this.total, size); d++) {
            const child = n.children.get(this.buffer[(this.total - d) % size]);
            if (!child) return false;
            if (child.end) return true;
            n = child;
        }
        return false;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1032.Stream%20of%20Characters/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
