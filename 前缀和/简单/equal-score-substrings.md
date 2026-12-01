# 3707. 相等子字符串分数

前缀和 · 简单　|　[力扣原题](https://leetcode.cn/problems/equal-score-substrings/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由小写英文字母组成的字符串 <code>s</code>。</p>

<p>一个字符串的&nbsp;<strong>得分&nbsp;</strong>是其字符在字母表中的位置之和，其中 <code>'a' = 1</code>，<code>'b' = 2</code>，...，<code>'z' = 26</code>。</p>

<p>请你判断是否存在一个下标&nbsp;<code>i</code>，使得该字符串可以被拆分成两个&nbsp;<strong>非空子字符串</strong> <code>s[0..i]</code> 和 <code>s[(i + 1)..(n - 1)]</code>，且它们的得分&nbsp;<strong>相等&nbsp;</strong>。</p>

<p>如果存在这样的拆分，则返回 <code>true</code>，否则返回 <code>false</code>。</p>

<p>一个&nbsp;<strong>子字符串&nbsp;</strong>是字符串中&nbsp;<strong>非空&nbsp;</strong>的连续字符序列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">s = "adcb"</span></p>

<p><strong>输出:</strong> <span class="example-io">true</span></p>

<p><strong>解释:</strong></p>

<p>在下标&nbsp;<code>i = 1</code> 处拆分：</p>

<ul>
    <li>左子字符串 = <code>s[0..1] = "ad"</code>，得分 =&nbsp;<code>1 + 4 = 5</code></li>
    <li>右子字符串 = <code>s[2..3] = "cb"</code>，得分 = <code>3 + 2 = 5</code></li>
</ul>

<p>两个子字符串的得分相等，因此输出为 <code>true</code>。</p>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">s = "bace"</span></p>

<p><strong>输出:</strong> <span class="example-io">false</span></p>

<p><strong>解释:​​​​​​</strong></p>

<p>没有拆分能产生相等的得分，因此输出为 <code>false</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>2 &lt;= s.length &lt;= 100</code></li>
    <li><code>s</code> 由小写英文字母组成。</li>
</ul>

## 解题思路

**前缀和**

拆分点只有 $n-1$ 个，但每次重算左右得分会重复扫描。字母得分是前缀可加的，先求总分作为右段，再从左往右把当前字母从右段移到左段，相等即成功。

## 解题过程

我们先计算字符串的总得分，记为 $r$。然后我们从左到右遍历前 $n-1$ 个字符，计算前缀得分 $l$，并更新后缀得分 $r$。如果在某个位置 $i$，前缀得分 $l$ 等于后缀得分 $r$，则说明存在一个下标 $i$ 可以将字符串拆分成两个得分相等的子字符串，返回 $\textit{true}$。如果遍历结束后仍未找到这样的下标，返回 $\textit{false}$。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 是字符串的长度。

## TypeScript 答案

```ts
function scoreBalance(s: string): boolean {
    let [l, r] = [0, 0];
    for (const c of s) {
        const x = c.charCodeAt(0) - 96;
        r += x;
    }
    for (let i = 0; i < s.length - 1; ++i) {
        const x = s[i].charCodeAt(0) - 96;
        l += x;
        r -= x;
        if (l === r) {
            return true;
        }
    }
    return false;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3700-3799/3707.Equal%20Score%20Substrings/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
