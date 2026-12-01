# 3597. 分割字符串

字符串 · 中等　|　[力扣原题](https://leetcode.cn/problems/partition-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串 <code>s</code>，按照以下步骤将其分割为 <strong>互不相同的段&nbsp;</strong>：</p>

<ul>
    <li>从下标&nbsp;0 开始构建一个段。</li>
    <li>逐字符扩展当前段，直到该段之前未曾出现过。</li>
    <li>只要当前段是唯一的，就将其加入段列表，标记为已经出现过，并从下一个下标开始构建新的段。</li>
    <li>重复上述步骤，直到处理完整个字符串 <code>s</code>。</li>
</ul>

<p>返回字符串数组 <code>segments</code>，其中 <code>segments[i]</code> 表示创建的第 <code>i</code> 段。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "abbccccd"</span></p>

<p><strong>输出：</strong> <span class="example-io">["a","b","bc","c","cc","d"]</span></p>

<p><strong>解释：</strong></p>

<table style="border: 1px solid black;">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">下标</th>
            <th style="border: 1px solid black;">添加后的段</th>
            <th style="border: 1px solid black;">已经出现过的段</th>
            <th style="border: 1px solid black;">当前段是否已经出现过？</th>
            <th style="border: 1px solid black;">新段</th>
            <th style="border: 1px solid black;">更新后已经出现过的段</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">[]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">"b"</td>
            <td style="border: 1px solid black;">["a"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "b"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">"b"</td>
            <td style="border: 1px solid black;">["a", "b"]</td>
            <td style="border: 1px solid black;">是</td>
            <td style="border: 1px solid black;">"b"</td>
            <td style="border: 1px solid black;">["a", "b"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">"bc"</td>
            <td style="border: 1px solid black;">["a", "b"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "b", "bc"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">4</td>
            <td style="border: 1px solid black;">"c"</td>
            <td style="border: 1px solid black;">["a", "b", "bc"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">5</td>
            <td style="border: 1px solid black;">"c"</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c"]</td>
            <td style="border: 1px solid black;">是</td>
            <td style="border: 1px solid black;">"c"</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">6</td>
            <td style="border: 1px solid black;">"cc"</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c", "cc"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">7</td>
            <td style="border: 1px solid black;">"d"</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c", "cc"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "b", "bc", "c", "cc", "d"]</td>
        </tr>
    </tbody>
</table>

<p>因此，最终输出为 <code>["a", "b", "bc", "c", "cc", "d"]</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">s = "aaaa"</span></p>

<p><strong>输出：</strong> <span class="example-io">["a","aa"]</span></p>

<p><strong>解释：</strong></p>

<table style="border: 1px solid black;">
    <tbody>
        <tr>
            <th style="border: 1px solid black;">下标</th>
            <th style="border: 1px solid black;">添加后的段</th>
            <th style="border: 1px solid black;">已经出现过的段</th>
            <th style="border: 1px solid black;">当前段是否已经出现过？</th>
            <th style="border: 1px solid black;">新段</th>
            <th style="border: 1px solid black;">更新后已经出现过的段</th>
        </tr>
        <tr>
            <td style="border: 1px solid black;">0</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">[]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">1</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">["a"]</td>
            <td style="border: 1px solid black;">是</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">["a"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">2</td>
            <td style="border: 1px solid black;">"aa"</td>
            <td style="border: 1px solid black;">["a"]</td>
            <td style="border: 1px solid black;">否</td>
            <td style="border: 1px solid black;">""</td>
            <td style="border: 1px solid black;">["a", "aa"]</td>
        </tr>
        <tr>
            <td style="border: 1px solid black;">3</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">["a", "aa"]</td>
            <td style="border: 1px solid black;">是</td>
            <td style="border: 1px solid black;">"a"</td>
            <td style="border: 1px solid black;">["a", "aa"]</td>
        </tr>
    </tbody>
</table>

<p>因此，最终输出为 <code>["a", "aa"]</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 10<sup>5</sup></code></li>
    <li><code>s</code> 仅包含小写英文字母。</li>
</ul>

## 解题思路

**字符串哈希 + 哈希表 + 模拟**

方法一用整段字符串做哈希表键，比较与拷贝随段长增加。将判重改为多项式字符串哈希后，子串哈希 $O(1)$，查找与插入也是期望常数。

双指针表示当前段 $[l,r]$，扩展 $r$ 并查询哈希；未出现则切下该段。总时间降为线性，逻辑仍是同一贪心切分。

## 解题过程

我们可以使用字符串哈希来加速段的查找。具体地，我们可以为每个段计算一个哈希值，并将其存储在一个哈希表中。这样，我们就可以在常数时间内判断一个段是否已经出现过。

具体地，我们首先根据字符串 $s$ 创建一个字符串哈希类 $\textit{Hashing}$，该类支持计算字符串的哈希值。然后，我们遍历字符串 $s$，用两个指针 $l$ 和 $r$ 来表示当前段的起始和结束位置（下标从 $1$ 开始）。每次扩展 $r$，我们计算当前段的哈希值 $x$，如果该哈希值不在哈希表中，则将其加入结果列表，并将其哈希值标记为已经出现过。否则，我们继续扩展 $r$，直到找到一个新的段。

遍历结束后，返回结果列表即可。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是字符串 $s$ 的长度。

## TypeScript 答案

```ts
class Hashing {
    private p: bigint[];
    private h: bigint[];
    private mod: bigint;

    constructor(s: string, base: bigint = 13331n, mod: bigint = 998244353n) {
        const n = s.length;
        this.mod = mod;
        this.p = new Array<bigint>(n + 1).fill(1n);
        this.h = new Array<bigint>(n + 1).fill(0n);
        for (let i = 1; i <= n; i++) {
            this.p[i] = (this.p[i - 1] * base) % mod;
            this.h[i] = (this.h[i - 1] * base + BigInt(s.charCodeAt(i - 1))) % mod;
        }
    }

    query(l: number, r: number): bigint {
        return (this.h[r] - ((this.h[l - 1] * this.p[r - l + 1]) % this.mod) + this.mod) % this.mod;
    }
}

function partitionString(s: string): string[] {
    const n = s.length;
    const hashing = new Hashing(s);
    const vis = new Set<string>();
    const ans: string[] = [];
    let l = 1;
    for (let r = 1; r <= n; r++) {
        const x = hashing.query(l, r).toString();
        if (!vis.has(x)) {
            vis.add(x);
            ans.push(s.slice(l - 1, r));
            l = r + 1;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3597.Partition%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
