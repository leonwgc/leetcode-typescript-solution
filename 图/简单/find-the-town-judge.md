# 997. 找到小镇的法官

图 · 简单　|　[力扣原题](https://leetcode.cn/problems/find-the-town-judge/)　|　[返回本类目录](../README.md)

## 题目

<p>小镇里有 <code>n</code> 个人，按从 <code>1</code> 到 <code>n</code> 的顺序编号。传言称，这些人中有一个暗地里是小镇法官。</p>

<p>如果小镇法官真的存在，那么：</p>

<ol>
    <li>小镇法官不会信任任何人。</li>
    <li>每个人（除了小镇法官）都信任这位小镇法官。</li>
    <li>只有一个人同时满足属性 <strong>1</strong> 和属性 <strong>2</strong> 。</li>
</ol>

<p>给你一个数组 <code>trust</code> ，其中 <code>trust[i] = [a<sub>i</sub>, b<sub>i</sub>]</code> 表示编号为 <code>a<sub>i</sub></code> 的人信任编号为 <code>b<sub>i</sub></code> 的人。</p>

<p>如果小镇法官存在并且可以确定他的身份，请返回该法官的编号；否则，返回 <code>-1</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 2, trust = [[1,2]]
<strong>输出：</strong>2
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 3, trust = [[1,3],[2,3]]
<strong>输出：</strong>3
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 3, trust = [[1,3],[2,3],[3,1]]
<strong>输出：</strong>-1
</pre>

&nbsp;

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 1000</code></li>
    <li><code>0 &lt;= trust.length &lt;= 10<sup>4</sup></code></li>
    <li><code>trust[i].length == 2</code></li>
    <li><code>trust</code> 中的所有<code>trust[i] = [a<sub>i</sub>, b<sub>i</sub>]</code> <strong>互不相同</strong></li>
    <li><code>a<sub>i</sub> != b<sub>i</sub></code></li>
    <li><code>1 &lt;= a<sub>i</sub>, b<sub>i</sub> &lt;= n</code></li>
</ul>

## 解题思路

**计数**

法官不信任任何人且被其余 $n-1$ 人信任。建图找入度 $n-1$、出度 $0$ 的点即可。两次数组分别统计信任与被信任次数，一次扫描 $\textit{trust}$ 后检查每个编号。

## 解题过程

我们创建两个长度为 $n + 1$ 的数组 $\textit{cnt1}$ 和 $\textit{cnt2}$，分别表示每个人信任的人数和被信任的人数。

接下来，我们遍历数组 $\textit{trust}$，对于每一项 $[a_i, b_i]$，我们将 $\textit{cnt1}[a_i]$ 和 $\textit{cnt2}[b_i]$ 分别加 $1$。

最后，我们在 $[1,..n]$ 范围内枚举每个人 $i$，如果 $\textit{cnt1}[i] = 0$ 且 $\textit{cnt2}[i] = n - 1$，则说明 $i$ 是小镇法官，返回 $i$ 即可。否则遍历结束后，返回 $-1$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{trust}$ 的长度。

## TypeScript 答案

```ts
function findJudge(n: number, trust: number[][]): number {
    const cnt1: number[] = new Array(n + 1).fill(0);
    const cnt2: number[] = new Array(n + 1).fill(0);
    for (const [a, b] of trust) {
        ++cnt1[a];
        ++cnt2[b];
    }
    for (let i = 1; i <= n; ++i) {
        if (cnt1[i] === 0 && cnt2[i] === n - 1) {
            return i;
        }
    }
    return -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0900-0999/0997.Find%20the%20Town%20Judge/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
