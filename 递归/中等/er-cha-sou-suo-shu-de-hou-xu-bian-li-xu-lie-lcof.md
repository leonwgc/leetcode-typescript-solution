# LCR 152. 验证二叉搜索树的后序遍历序列

递归 · 中等　|　[力扣原题](https://leetcode.cn/problems/er-cha-sou-suo-shu-de-hou-xu-bian-li-xu-lie-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>请实现一个函数来判断整数数组 <code>postorder</code> 是否为二叉搜索树的后序遍历结果。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://pic.leetcode.cn/1706665328-rfvWhs-%E6%88%AA%E5%B1%8F2024-01-31%2009.41.48.png" style="width: 300px; height: 279px;" /></p>

<pre>
<strong>输入: </strong>postorder = [4,9,6,5,8]
<strong>输出: </strong>false
<strong>解释：</strong>从上图可以看出这不是一颗二叉搜索树
</pre>

<p><strong>示例 2：</strong></p>

<p><img alt="" src="https://pic.leetcode.cn/1694762510-vVpTic-%E5%89%91%E6%8C%8733.png" /></p>

<pre>
<strong>输入: </strong>postorder = [4,6,5,9,8]
<strong>输出: </strong>true
<strong>解释：</strong>可构建的二叉搜索树如上图
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>数组长度 &lt;= 1000</code></li>
    <li><code>postorder</code> 中无重复数字</li>
</ul>

<p>&nbsp;</p>

## 解题思路

**显式栈**

后序末元为根，其左段应小于根、右段应大于根。数组长度可以到 $1000$。递增序列里第一个不小于根的位置总在根的前一位，第一次调用就是 $\textit{dfs}(l, r-1)$，深度等于 $n$，会超出默认递归上限。

左右两段是否合法互不依赖调用顺序，只要两段都检查过即可。

因此把待查区间放进显式栈。弹出 $[l, r]$ 后找到第一个不小于根的位置 $i$，右段若出现小于根的值就失败，否则把右段 $[i, r-1]$ 和左段 $[l, i-1]$ 压栈。空区间直接跳过。

## 解题过程

后序遍历的最后一个元素为根节点，根据二叉搜索树的性质，根节点左边的元素都小于根节点，根节点右边的元素都大于根节点。因此，我们找到第一个大于等于根节点的位置 $i$，那么 $[i, r)$ 中的元素都应该大于等于根节点，否则返回 `false`。

左右区间放进显式栈继续检查，而不是递归。初始区间是 $[0, n - 1]$。栈空时返回 `true`。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 为数组长度。

## TypeScript 答案

```ts
function verifyTreeOrder(postorder: number[]): boolean {
    const stk: number[][] = [[0, postorder.length - 1]];
    while (stk.length) {
        const [l, r] = stk.pop()!;
        if (l >= r) {
            continue;
        }
        const v = postorder[r];
        let i = l;
        while (i < r && postorder[i] < v) {
            ++i;
        }
        for (let j = i; j < r; ++j) {
            if (postorder[j] < v) {
                return false;
            }
        }
        stk.push([i, r - 1]);
        stk.push([l, i - 1]);
    }
    return true;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9833.%20%E4%BA%8C%E5%8F%89%E6%90%9C%E7%B4%A2%E6%A0%91%E7%9A%84%E5%90%8E%E5%BA%8F%E9%81%8D%E5%8E%86%E5%BA%8F%E5%88%97/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
