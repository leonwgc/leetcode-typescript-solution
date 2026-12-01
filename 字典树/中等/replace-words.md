# 648. 单词替换

字典树 · 中等　|　[力扣原题](https://leetcode.cn/problems/replace-words/)　|　[返回本类目录](../README.md)

## 题目

<p>在英语中，我们有一个叫做&nbsp;<strong>词根</strong>(root) 的概念，可以词根&nbsp;<strong>后面&nbsp;</strong>添加其他一些词组成另一个较长的单词——我们称这个词为 <strong>衍生词</strong>&nbsp;(<strong>derivative</strong>)。例如，词根&nbsp;<code>help</code>，跟随着 <strong>继承</strong>词&nbsp;<code>"ful"</code>，可以形成新的单词&nbsp;<code>"helpful"</code>。</p>

<p>现在，给定一个由许多&nbsp;<strong>词根&nbsp;</strong>组成的词典 <code>dictionary</code> 和一个用空格分隔单词形成的句子 <code>sentence</code>。你需要将句子中的所有&nbsp;<strong>衍生词&nbsp;</strong>用&nbsp;<strong>词根&nbsp;</strong>替换掉。如果&nbsp;<strong>衍生词&nbsp;</strong>有许多可以形成它的&nbsp;<strong>词根</strong>，则用&nbsp;<strong>最短&nbsp;</strong>的 <strong>词根</strong> 替换它。</p>

<p>你需要输出替换之后的句子。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>dictionary = ["cat","bat","rat"], sentence = "the cattle was rattled by the battery"
<strong>输出：</strong>"the cat was rat by the bat"
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>dictionary = ["a","b","c"], sentence = "aadsfasf absbs bbab cadsfafs"
<strong>输出：</strong>"a a b c"
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= dictionary.length&nbsp;&lt;= 1000</code></li>
    <li><code>1 &lt;= dictionary[i].length &lt;= 100</code></li>
    <li><code>dictionary[i]</code>&nbsp;仅由小写字母组成。</li>
    <li><code>1 &lt;= sentence.length &lt;= 10<sup>6</sup></code></li>
    <li><code>sentence</code>&nbsp;仅由小写字母和空格组成。</li>
    <li><code>sentence</code> 中单词的总量在范围 <code>[1, 1000]</code> 内。</li>
    <li><code>sentence</code> 中每个单词的长度在范围 <code>[1, 1000]</code> 内。</li>
    <li><code>sentence</code> 中单词之间由一个空格隔开。</li>
    <li><code>sentence</code>&nbsp;没有前导或尾随空格。</li>
</ul>

<p>&nbsp;</p>

## 解题思路

**前缀树**

句子中每个词要用词典里最短词根替换。对每个词扫描全部词根是 $O(\sum|\textit{dict}||\textit{word}|)$。

词根插入字典树，沿单词往下走，第一次碰到 $\textit{is\_end}$ 即最短词根。所有词共享前缀比较。

## 解题过程

我们可以使用前缀树来存储词典中的所有词根。定义前缀树节点类 $\textit{Trie}$，其中包含一个长度为 $26$ 的数组 $\textit{children}$ 来存储子节点，以及一个布尔变量 $\textit{is\_end}$ 来标记是否为一个完整的词根。

对于每个词根，我们将其插入前缀树中。对于句子中的每个单词，我们在前缀树中搜索其最短的词根，如果找到了，则替换该单词，否则保持不变。

时间复杂度 $O(n|w| + L)$，空间复杂度 $O(n|w|)$。其中 $n$ 和 $|w|$ 分别是词典中词根的数量和平均长度，而 $L$ 是句子中单词的总长度。

## TypeScript 答案

```ts
class Trie {
    children: Array<Trie | null>;
    isEnd: boolean;

    constructor() {
        this.children = new Array(26).fill(null);
        this.isEnd = false;
    }

    insert(w: string): void {
        let node: Trie = this;
        for (const c of w) {
            const idx = c.charCodeAt(0) - 97;
            if (!node.children[idx]) {
                node.children[idx] = new Trie();
            }
            node = node.children[idx]!;
        }
        node.isEnd = true;
    }

    search(w: string): string {
        let node: Trie = this;
        for (let i = 0; i < w.length; i++) {
            const idx = w.charCodeAt(i) - 97;
            if (!node.children[idx]) {
                return w;
            }
            node = node.children[idx]!;
            if (node.isEnd) {
                return w.slice(0, i + 1);
            }
        }
        return w;
    }
}

function replaceWords(dictionary: string[], sentence: string): string {
    const trie = new Trie();
    for (const w of dictionary) {
        trie.insert(w);
    }

    return sentence
        .split(' ')
        .map(w => trie.search(w))
        .join(' ');
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0648.Replace%20Words/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
