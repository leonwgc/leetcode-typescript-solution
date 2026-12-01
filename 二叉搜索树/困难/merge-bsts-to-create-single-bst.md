# 1932. 合并多棵二叉搜索树

二叉搜索树 · 困难　|　[力扣原题](https://leetcode.cn/problems/merge-bsts-to-create-single-bst/)　|　[返回本类目录](../README.md)

## 题目

<p>给你 <code>n</code> 个 <strong>二叉搜索树的根节点</strong> ，存储在数组 <code>trees</code> 中（<strong>下标从 0 开始</strong>），对应 <code>n</code> 棵不同的二叉搜索树。<code>trees</code> 中的每棵二叉搜索树 <strong>最多有 3 个节点</strong> ，且不存在值相同的两个根节点。在一步操作中，将会完成下述步骤：</p>

<ul>
    <li>选择两个 <strong>不同的</strong> 下标 <code>i</code> 和 <code>j</code> ，要求满足在&nbsp;<code>trees[i]</code> 中的某个 <strong>叶节点</strong> 的值等于&nbsp;<code>trees[j]</code> 的 <strong>根节点的值</strong> 。</li>
    <li>用&nbsp;<code>trees[j]</code> 替换 <code>trees[i]</code> 中的那个叶节点。</li>
    <li>从 <code>trees</code> 中移除 <code>trees[j]</code> 。</li>
</ul>

<p>如果在执行 <code>n - 1</code> 次操作后，能形成一棵有效的二叉搜索树，则返回结果二叉树的 <strong>根节点</strong> ；如果无法构造一棵有效的二叉搜索树<em>，</em>返回<em> </em><code>null</code> 。</p>

<p>二叉搜索树是一种二叉树，且树中每个节点均满足下述属性：</p>

<ul>
    <li>任意节点的左子树中的值都 <strong>严格小于</strong>&nbsp;此节点的值。</li>
    <li>任意节点的右子树中的值都 <strong>严格大于</strong>&nbsp;此节点的值。</li>
</ul>

<p>叶节点是不含子节点的节点。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/d1.png" />
<pre>
<strong>输入：</strong>trees = [[2,1],[3,2,5],[5,4]]
<strong>输出：</strong>[3,2,5,1,null,4]
<strong>解释：</strong>
第一步操作中，选出 i=1 和 j=0 ，并将 trees[0] 合并到 trees[1] 中。
删除 trees[0] ，trees = [[3,2,5,1],[5,4]] 。
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/diagram.png" />
在第二步操作中，选出 i=0 和 j=1 ，将 trees[1] 合并到 trees[0] 中。
删除 trees[1] ，trees = [[3,2,5,1,null,4]] 。
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/diagram-2.png" />
结果树如上图所示，为一棵有效的二叉搜索树，所以返回该树的根节点。</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/d2.png" />
<pre>
<strong>输入：</strong>trees = [[5,3,8],[3,2,6]]
<strong>输出：</strong>[]
<strong>解释：</strong>
选出 i=0 和 j=1 ，然后将 trees[1] 合并到 trees[0] 中。
删除 trees[1] ，trees = [[5,3,8,2,6]] 。
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/diagram-3.png" />
结果树如上图所示。仅能执行一次有效的操作，但结果树不是一棵有效的二叉搜索树，所以返回 null 。
</pre>

<p><strong>示例 3：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/images/d3.png" />
<pre>
<strong>输入：</strong>trees = [[5,4],[3]]
<strong>输出：</strong>[]
<strong>解释：</strong>无法执行任何操作。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == trees.length</code></li>
    <li><code>1 &lt;= n &lt;= 5 * 10<sup>4</sup></code></li>
    <li>每棵树中节点数目在范围 <code>[1, 3]</code> 内。</li>
    <li>输入数据的每个节点可能有子节点但不存在子节点的子节点</li>
    <li><code>trees</code> 中不存在两棵树根节点值相同的情况。</li>
    <li>输入中的所有树都是 <strong>有效的二叉树搜索树</strong> 。</li>
    <li><code>1 &lt;= TreeNode.val &lt;= 5 * 10<sup>4</sup></code>.</li>
</ul>

## 解题思路

**按根值嫁接与范围验证**

每次只能把一棵树的根合并到其他树中的同值叶子。最终根必须是唯一没有出现在其他叶子中的根值。

## 解题过程

建立根值映射并选最终根。遍历时在同值叶子处嫁接，用祖先传下的开区间验证整棵树，最后要求所有子树都被使用。

## TypeScript 答案

```ts
function canMerge(trees: TreeNode[]): TreeNode | null {
    const roots = new Map(trees.map((t) => [t.val, t])),
        leaves = new Set<number>();
    for (const t of trees) {
        if (t.left) leaves.add(t.left.val);
        if (t.right) leaves.add(t.right.val);
    }
    const starts = trees.filter((t) => !leaves.has(t.val));
    if (starts.length !== 1) return null;
    const root = starts[0];
    roots.delete(root.val);
    const stack: [TreeNode, number, number][] = [[root, -Infinity, Infinity]];
    while (stack.length) {
        const [t, lo, hi] = stack.pop()!;
        if (t.val <= lo || t.val >= hi) return null;
        const graft = roots.get(t.val);
        if (!t.left && !t.right && graft) {
            t.left = graft.left;
            t.right = graft.right;
            roots.delete(t.val);
        }
        if (t.left) stack.push([t.left, lo, t.val]);
        if (t.right) stack.push([t.right, t.val, hi]);
    }
    return roots.size ? null : root;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1900-1999/1932.Merge%20BSTs%20to%20Create%20Single%20BST/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
