# 212. 单词搜索 II

字典树 · 困难　|　[力扣原题](https://leetcode.cn/problems/word-search-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个&nbsp;<code>m x n</code> 二维字符网格&nbsp;<code>board</code><strong>&nbsp;</strong>和一个单词（字符串）列表 <code>words</code>，&nbsp;<em>返回所有二维网格上的单词</em>&nbsp;。</p>

<p>单词必须按照字母顺序，通过 <strong>相邻的单元格</strong> 内的字母构成，其中“相邻”单元格是那些水平相邻或垂直相邻的单元格。同一个单元格内的字母在一个单词中不允许被重复使用。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0212.Word%20Search%20II/images/search1.jpg" />
<pre>
<strong>输入：</strong>board = [["o","a","a","n"],["e","t","a","e"],["i","h","k","r"],["i","f","l","v"]], words = ["oath","pea","eat","rain"]
<strong>输出：</strong>["eat","oath"]
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0212.Word%20Search%20II/images/search2.jpg" />
<pre>
<strong>输入：</strong>board = [["a","b"],["c","d"]], words = ["abcb"]
<strong>输出：</strong>[]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>m == board.length</code></li>
    <li><code>n == board[i].length</code></li>
    <li><code>1 &lt;= m, n &lt;= 12</code></li>
    <li><code>board[i][j]</code> 是一个小写英文字母</li>
    <li><code>1 &lt;= words.length &lt;= 3 * 10<sup>4</sup></code></li>
    <li><code>1 &lt;= words[i].length &lt;= 10</code></li>
    <li><code>words[i]</code> 由小写英文字母组成</li>
    <li><code>words</code> 中的所有字符串互不相同</li>
</ul>

## 解题思路

**前缀树 + DFS**

对每个单词在棋盘上单独 DFS，会在相同前缀上重复搜索。先把 $\textit{words}$ 建成前缀树，即可在格子扩展时同步走树并剪枝。

从每个格子出发，沿树上存在的边四向搜索；走到词尾则记录答案，并将 $\textit{ref}$ 置为 $-1$ 以免重复输出。

## 解题过程

我们首先将 $\textit{words}$ 中的单词构建成前缀树，前缀树的每个节点包含一个长度为 $26$ 的数组 `children`，表示该节点的子节点，数组的下标表示子节点对应的字符，数组的值表示子节点的引用。同时，每个节点还包含一个整数 $\textit{ref}$，表示该节点对应的单词在 $\textit{words}$ 中的引用，如果该节点不是单词的结尾，则 $\textit{ref}$ 的值为 $-1$。

接下来，我们对于 `board` 中的每个单元格，从该单元格出发，进行深度优先搜索，搜索过程中，如果当前单词不是前缀树中的单词，则剪枝，如果当前单词是前缀树中的单词，则将该单词加入答案，并将该单词在前缀树中的引用置为 $-1$，表示该单词已经被找到，不需要再次搜索。

最后，我们将答案返回即可。

时间复杂度 $O(mn 3^{l-1})$，空间复杂度 $O(kl)$。其中 $m$ 和 $n$ 分别是 $\textit{board}$ 的行数和列数。而 $l$ 和 $k$ 分别是 $\textit{words}$ 中的单词的平均长度和单词的个数。

## TypeScript 答案

```ts
class Trie {
    children: Trie[];
    ref: number;

    constructor() {
        this.children = new Array(26);
        this.ref = -1;
    }

    insert(w: string, ref: number): void {
        let node: Trie = this;
        for (let i = 0; i < w.length; i++) {
            const c = w.charCodeAt(i) - 97;
            if (node.children[c] == null) {
                node.children[c] = new Trie();
            }
            node = node.children[c];
        }
        node.ref = ref;
    }
}

function findWords(board: string[][], words: string[]): string[] {
    const tree = new Trie();
    for (let i = 0; i < words.length; ++i) {
        tree.insert(words[i], i);
    }
    const m = board.length;
    const n = board[0].length;
    const ans: string[] = [];
    const dirs: number[] = [-1, 0, 1, 0, -1];
    const dfs = (node: Trie, i: number, j: number) => {
        const idx = board[i][j].charCodeAt(0) - 97;
        if (node.children[idx] == null) {
            return;
        }
        node = node.children[idx];
        if (node.ref != -1) {
            ans.push(words[node.ref]);
            node.ref = -1;
        }
        const c = board[i][j];
        board[i][j] = '#';
        for (let k = 0; k < 4; ++k) {
            const x = i + dirs[k];
            const y = j + dirs[k + 1];
            if (x >= 0 && x < m && y >= 0 && y < n && board[x][y] != '#') {
                dfs(node, x, y);
            }
        }
        board[i][j] = c;
    };
    for (let i = 0; i < m; ++i) {
        for (let j = 0; j < n; ++j) {
            dfs(tree, i, j);
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0212.Word%20Search%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
