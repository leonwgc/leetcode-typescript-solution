# 面试题 04.09. 二叉搜索树序列

二叉搜索树 · 困难　|　[力扣原题](https://leetcode.cn/problems/bst-sequences-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>从左向右遍历一个数组，通过不断将其中的元素插入树中可以逐步地生成一棵二叉搜索树。给定一个由不同节点组成的二叉树，输出所有可能生成此树的数组。</p>
<p><strong>示例:</strong><br>
给定如下二叉树</p>
<pre>        2
       / \
      1   3
</pre>
<p>返回:</p>
<pre>[
   [2,1,3],
   [2,3,1]
]
</pre>

## 解题思路

**回溯可选节点**

插入序列中每个节点只需晚于其父节点出现。可选集合由已输出节点的未输出子节点组成。

## 解题过程

每一步枚举一个可选节点加入路径，删除它并加入其孩子，递归生成后续排列。可选集合为空时保存路径，空树对应一条空序列。

## TypeScript 答案

```ts
function BSTSequences(root: TreeNode | null): number[][] {
    const result: number[][] = [],
        path: number[] = [];
    function walk(frontier: TreeNode[]): void {
        if (!frontier.length) {
            result.push([...path]);
            return;
        }
        for (let i = 0; i < frontier.length; i++) {
            const node = frontier[i],
                next = frontier.filter((_, j) => i !== j);
            if (node.left) next.push(node.left);
            if (node.right) next.push(node.right);
            path.push(node.val);
            walk(next);
            path.pop();
        }
    }
    walk(root ? [root] : []);
    return result;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/04.09.BST%20Sequences/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
