# 606. 根据二叉树创建字符串

二叉树 · 中等　|　[力扣原题](https://leetcode.cn/problems/construct-string-from-binary-tree/)　|　[返回本类目录](../README.md)

## 题目

<p>给定二叉树的根节点 <code>root</code>，你的任务是按照一组特定的格式规则创建该树的字符串表示。该表示应基于二叉树的前序遍历，并且必须遵循以下规则：</p>

<ul>
    <li>
    <p><strong>节点表示</strong>：树中的每个节点都应使用其整数值表示。</p>
    </li>
    <li>
    <p><strong>子节点的括号表示</strong>：如果一个节点至少有一个子节点（左子节点或右子节点），则其子节点应使用括号表示。具体来说：</p>
    <ul>
        <li>如果一个节点存在左子节点，则应将左子节点的表示放在括号中，并紧跟在当前节点的值之后。</li>
        <li>如果一个节点存在右子节点，则也应将右子节点的表示放在括号中。右子节点对应的括号应位于左子节点对应括号之后。</li>
    </ul>
    </li>
    <li>
    <p><strong>省略空括号</strong>：最终的树字符串表示中，应省略所有空括号对（即 <code>()</code>），但有一种特殊情况除外：当一个节点存在右子节点但不存在左子节点时，必须保留一对空括号，以表示左子节点缺失。这样可以保证字符串表示与原二叉树结构之间的一一对应关系。</p>

    <p>总而言之，当一个节点只有左子节点或者没有任何子节点时，应省略空括号对。但是，当一个节点只有右子节点而没有左子节点时，必须在右子节点的表示之前添加一对空括号，以准确表示树的结构。</p>
    </li>

</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0600-0699/0606.Construct%20String%20from%20Binary%20Tree/images/cons1-tree.jpg" style="padding: 10px; background: #fff; border-radius: .5rem;" />
<pre>
<strong>输入：</strong> root = [1,2,3,4]
<strong>输出：</strong> "1(2(4))(3)"
<strong>解释：</strong> 原本需要表示为 "1(2(4)())(3()())"，但需要省略所有空括号对。因此最终得到 "1(2(4))(3)"。
</pre>

<p><strong class="example">示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0600-0699/0606.Construct%20String%20from%20Binary%20Tree/images/cons2-tree.jpg" style="padding: 10px; background: #fff; border-radius: .5rem;" />
<pre>
<strong>输入：</strong> root = [1,2,3,null,4]
<strong>输出：</strong> "1(2()(4))(3)"
<strong>解释：</strong> 与第一个示例基本相同，不同之处在于 <code>2</code> 后面的 <code>()</code> 是必须保留的，因为它表示节点 <code>2</code> 不存在左子节点，但存在右子节点。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>树中节点的数量范围为 <code>[1, 10<sup>4</sup>]</code>。</li>
    <li><code>-1000 &lt;= Node.val &lt;= 1000</code></li>
</ul>

## 解题思路

**显式栈前序遍历**

把二叉树写成带括号的前序字符串，递归按三种情形输出即可：叶子只写值，没有右孩子时只包左子树，否则左右都包。较短的树上这样是对的。

结点个数可达 $10^4$。左链使这次前序按结点个数递归，调用栈会溢出。先拼出子树字符串再接回父结点，还会把同一段字符复制多次。

写出顺序已经由前序和空括号规则决定，并不需要子树先返回一整段字符串。

因此用一个缓冲区和显式栈。进入结点时写入当前值；不是叶子就写下左括号，压入结束标记和左孩子。左子树结束后补右括号，有右孩子时再包一层。叶子只留下值，只有右孩子时左侧是一对空括号。

## 解题过程

我们用显式栈按前序把结点写入同一个字符串。进入结点时先写值。若左右都空，该结点结束。否则先写左括号，压入“左子树已结束”的标记，再压入左孩子。标记弹出时补上右括号；若右孩子存在，再写左括号并压入右孩子和对应的结束标记。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为二叉树的结点个数。

## TypeScript 答案

```ts
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function tree2str(root: TreeNode | null): string {
    const parts: string[] = [];
    const stk: [TreeNode | null, number][] = [[root, 0]];
    while (stk.length) {
        const [node, state] = stk.pop()!;
        if (state === 0) {
            if (!node) {
                continue;
            }
            parts.push(`${node.val}`);
            if (!node.left && !node.right) {
                continue;
            }
            parts.push('(');
            stk.push([node, 1]);
            stk.push([node.left, 0]);
            continue;
        }
        if (state === 1) {
            parts.push(')');
            if (node && node.right) {
                parts.push('(');
                stk.push([node, 2]);
                stk.push([node.right, 0]);
            }
            continue;
        }
        parts.push(')');
    }
    return parts.join('');
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0606.Construct%20String%20from%20Binary%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
