# 1079. 活字印刷

计数 · 中等　|　[力扣原题](https://leetcode.cn/problems/letter-tile-possibilities/)　|　[返回本类目录](../README.md)

## 题目

<p>你有一套活字字模&nbsp;<code>tiles</code>，其中每个字模上都刻有一个字母&nbsp;<code>tiles[i]</code>。返回你可以印出的非空字母序列的数目。</p>

<p><strong>注意：</strong>本题中，每个活字字模只能使用一次。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>"AAB"
<strong>输出：</strong>8
<strong>解释：</strong>可能的序列为 "A", "B", "AA", "AB", "BA", "AAB", "ABA", "BAA"。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>"AAABBC"
<strong>输出：</strong>188
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>"V"
<strong>输出：</strong>1</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= tiles.length &lt;= 7</code></li>
    <li><code>tiles</code> 由大写英文字母组成</li>
</ul>

## 解题思路

**计数 + 回溯**

不同序列由字母的可重排列组成， $n\le 7$，全排列规模可接受，但相同字母会重复计数。应按剩余次数搜索而非按位置。

$\textit{dfs}(\textit{cnt})$ 枚举当前还剩正数的字母，选用一次后递归，每次选用都对应一个非空序列。

回溯加减计数，入口对整袋字母的频次调用一次。

## 解题过程

我们先用一个哈希表或数组 $\textit{cnt}$ 统计每个字母出现的次数。

接下来定义一个函数 $\textit{dfs}(\textit{cnt})$，表示当前剩余字母的计数为 $\textit{cnt}$ 时，能够组成的不同序列的个数。

在 $\textit{dfs}$ 中，我们枚举 $\textit{cnt}$ 中每个大于 $0$ 的值 $\textit{cnt}[i]$，将 $\textit{cnt}[i]$ 减 $1$ 表示使用了这个字母，序列个数加 $1$，然后进行下一层搜索，在搜索结束后，累加返回的序列个数，然后将 $\textit{cnt}[i]$ 加 $1$。最后返回序列个数。

时间复杂度 $O(nn!)$，空间复杂度 $O(n)$。其中 $n$ 为字母种类数。

## TypeScript 答案

```ts
function numTilePossibilities(tiles: string): number {
    const cnt: number[] = new Array(26).fill(0);
    for (const c of tiles) {
        ++cnt[c.charCodeAt(0) - 'A'.charCodeAt(0)];
    }
    const dfs = (cnt: number[]): number => {
        let res = 0;
        for (let i = 0; i < 26; ++i) {
            if (cnt[i] > 0) {
                ++res;
                --cnt[i];
                res += dfs(cnt);
                ++cnt[i];
            }
        }
        return res;
    };
    return dfs(cnt);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1079.Letter%20Tile%20Possibilities/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
