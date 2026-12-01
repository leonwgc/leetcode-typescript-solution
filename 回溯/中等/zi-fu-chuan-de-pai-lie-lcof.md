# LCR 157. 套餐内商品的排列顺序

回溯 · 中等　|　[力扣原题](https://leetcode.cn/problems/zi-fu-chuan-de-pai-lie-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>某店铺将用于组成套餐的商品记作字符串 <code>goods</code>，其中 <code>goods[i]</code> 表示对应商品。请返回该套餐内所含商品的 <strong>全部排列方式</strong> 。</p>

<p>返回结果 <strong>无顺序要求</strong>，但不能含有重复的元素。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>goods = "agew"
<strong>输出：</strong>["aegw","aewg","agew","agwe","aweg","awge","eagw","eawg","egaw","egwa","ewag","ewga","gaew","gawe","geaw","gewa","gwae","gwea","waeg","wage","weag","wega","wgae","wgea"]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= goods.length &lt;= 8</code></li>
</ul>

<p>&nbsp;</p>

## 解题思路

**回溯 + 哈希表**

求全部排列且须去重， $n$ 不大，回溯可接受。在位置 $i$ 从后缀中选未用过的字符交换进来，同层用集合避免相同字符重复作为候选。

填到末位则加入答案，回溯时换回。

## 解题过程

我们设计一个函数 $\textit{dfs}(i)$，表示当前排列到了第 $i$ 个位置，我们需要在第 $i$ 个位置上填入一个字符，这个字符可以从 $s[i..n-1]$ 中任意选择。

函数 $\textit{dfs}(i)$ 的执行过程如下：

- 如果 $i = n-1$，说明当前排列已经填满，将当前排列加入答案，返回。
- 否则，我们需要在 $s[i..n-1]$ 中选择一个字符填入第 $i$ 个位置，我们可以使用哈希表记录哪些字符已经被填过，从而避免重复填入相同的字符。
- 在 $s[i..n-1]$ 中选择一个字符填入第 $i$ 个位置，然后递归执行函数 $\textit{dfs}(i+1)$，即填入第 $i+1$ 个位置。
- 回溯，撤销选择，即将第 $i$ 个位置的字符填回原位。

我们在主函数中调用函数 $\textit{dfs}(0)$，即从第 0 个位置开始填入字符。最后返回答案数组即可。

时间复杂度 $O(n!n)$，空间复杂度 $O(n)$。其中 $n$ 是字符串 $s$ 的长度。需要进行 $n!$ 次排列，每次排列需要 $O(n)$ 的时间复制字符串。

## TypeScript 答案

```ts
function goodsOrder(s: string): string[] {
    const n = s.length;
    const cs = s.split('');
    const set = new Set<string>();
    const dfs = (i: number) => {
        if (i === n) {
            set.add(cs.join(''));
            return;
        }
        dfs(i + 1);
        for (let j = i + 1; j < n; j++) {
            [cs[i], cs[j]] = [cs[j], cs[i]];
            dfs(i + 1);
            [cs[i], cs[j]] = [cs[j], cs[i]];
        }
    };
    dfs(0);
    return [...set];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9838.%20%E5%AD%97%E7%AC%A6%E4%B8%B2%E7%9A%84%E6%8E%92%E5%88%97/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
