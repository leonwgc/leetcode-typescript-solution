# 面试题 08.06. 汉诺塔问题

递归 · 简单　|　[力扣原题](https://leetcode.cn/problems/hanota-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>在经典汉诺塔问题中，有 3 根柱子及 N 个不同大小的穿孔圆盘，盘子可以滑入任意一根柱子。一开始，所有盘子自上而下按升序依次套在第一根柱子上(即每一个盘子只能放在更大的盘子上面)。移动圆盘时受到以下限制:<br>
(1) 每次只能移动一个盘子;<br>
(2) 盘子只能从柱子顶端滑出移到下一根柱子;<br>
(3) 盘子只能叠在比它大的盘子上。</p>
<p>请编写程序，用栈将所有盘子从第一根柱子移到最后一根柱子。</p>
<p>你需要原地修改栈。</p>
<p><strong>示例1:</strong></p>
<pre><strong> 输入</strong>：A = [2, 1, 0], B = [], C = []
<strong> 输出</strong>：C = [2, 1, 0]
</pre>
<p><strong>示例2:</strong></p>
<pre><strong> 输入</strong>：A = [1, 0], B = [], C = []
<strong> 输出</strong>：C = [1, 0]
</pre>
<p><strong>提示:</strong></p>
<ol>
    <li>A中盘子的数目不大于14个。</li>
</ol>

## 解题思路

**递归**

三柱汉诺塔：一次只动一个盘，大盘不能压小盘。直接模拟每一步合法移动需要搜索，状态数为 $3^n$。

最优策略唯一：先把 $n-1$ 个移到辅助柱，再把最大盘移到目标，最后把 $n-1$ 个移到目标。

$\textit{dfs}(n,a,b,c)$ 按该次序递归； $n=1$ 时一次 `pop`/`append`。总步数 $2^n-1$，与经典结论一致。

## 解题过程

我们设计一个函数 $\textit{dfs}(n, a, b, c)$，表示将 $n$ 个盘子从 $a$ 移动到 $c$，其中 $b$ 为辅助柱子。

我们先将 $n - 1$ 个盘子从 $a$ 移动到 $b$，然后将第 $n$ 个盘子从 $a$ 移动到 $c$，最后将 $n - 1$ 个盘子从 $b$ 移动到 $c$。

时间复杂度 $O(2^n)$，空间复杂度 $O(n)$。其中 $n$ 是盘子的数目。

## TypeScript 答案

```ts
/**
 Do not return anything, modify C in-place instead.
 */
function hanota(A: number[], B: number[], C: number[]): void {
    const dfs = (n: number, a: number[], b: number[], c: number[]) => {
        if (n < 1) {
            return;
        }
        if (n === 1) {
            c.push(a.pop()!);
            return;
        }
        dfs(n - 1, a, c, b);
        c.push(a.pop()!);
        dfs(n - 1, b, a, c);
    };
    dfs(A.length, A, B, C);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/08.06.Hanota/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
