# 1622. 奇妙序列

数学 · 困难　|　[力扣原题](https://leetcode.cn/problems/fancy-sequence/)　|　[返回本类目录](../README.md)

## 题目

<p>请你实现三个 API <code>append</code>，<code>addAll</code> 和 <code>multAll</code> 来实现奇妙序列。</p>

<p>请实现 <code>Fancy</code> 类 ：</p>

<ul>
    <li><code>Fancy()</code> 初始化一个空序列对象。</li>
    <li><code>void append(val)</code> 将整数 <code>val</code> 添加在序列末尾。</li>
    <li><code>void addAll(inc)</code> 将所有序列中的现有数值都增加 <code>inc</code> 。</li>
    <li><code>void multAll(m)</code> 将序列中的所有现有数值都乘以整数 <code>m</code> 。</li>
    <li><code>int getIndex(idx)</code> 得到下标为 <code>idx</code> 处的数值（下标从 0 开始），并将结果对 <code>10<sup>9</sup> + 7</code> 取余。如果下标大于等于序列的长度，请返回 <code>-1</code> 。</li>
</ul>

<p> </p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["Fancy", "append", "addAll", "append", "multAll", "getIndex", "addAll", "append", "multAll", "getIndex", "getIndex", "getIndex"]
[[], [2], [3], [7], [2], [0], [3], [10], [2], [0], [1], [2]]
<strong>输出：</strong>
[null, null, null, null, null, 10, null, null, null, 26, 34, 20]

<strong>解释：</strong>
Fancy fancy = new Fancy();
fancy.append(2);   // 奇妙序列：[2]
fancy.addAll(3);   // 奇妙序列：[2+3] -> [5]
fancy.append(7);   // 奇妙序列：[5, 7]
fancy.multAll(2);  // 奇妙序列：[5*2, 7*2] -> [10, 14]
fancy.getIndex(0); // 返回 10
fancy.addAll(3);   // 奇妙序列：[10+3, 14+3] -> [13, 17]
fancy.append(10);  // 奇妙序列：[13, 17, 10]
fancy.multAll(2);  // 奇妙序列：[13*2, 17*2, 10*2] -> [26, 34, 20]
fancy.getIndex(0); // 返回 26
fancy.getIndex(1); // 返回 34
fancy.getIndex(2); // 返回 20
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= val, inc, m <= 100</code></li>
    <li><code>0 <= idx <= 10<sup>5</sup></code></li>
    <li>总共最多会有 <code>10<sup>5</sup></code> 次对 <code>append</code>，<code>addAll</code>，<code>multAll</code> 和 <code>getIndex</code> 的调用。</li>
</ul>

## 解题思路

**数学 + 乘法逆元**

方法一每次修改还要在线段树上走一层，复杂度是 $O(\log n)$。再看操作会发现：`addAll` 和 `multAll` 永远作用在「当前已经有的全部数」上，新 `append` 进来的数并不会被之前的加、乘改到。

也就是说，已经在序列里的数，之后经历的加和乘完全一样。我们不必给每个下标单独记一棵树上的标记，只要用两个全局变量记下「这些数接下来都要乘多少、再加多少」。数组里存的是还没做这些运算之前的值，查询时再乘上、加上即可。模数是质数，除法用费马小定理换成乘逆元。

## 解题过程

观察题目操作可以发现：每一次 `addAll` 和 `multAll` 都会作用到当时已经存在的所有数上，而之后新加入的数不受之前操作的影响。因此，对当前序列里的每个数，尚未作用到它身上的加、乘可以用两个全局变量来描述：先乘上 $a$，再加上 $b$。初始时 $a=1$， $b=0$。

我们在数组 $\textit{nums}$ 里存放的不是当前真实值，而是「还没乘 $a$、加上 $b$ 之前」的值，使得任意时刻都有：

$$
\text{真实值} = (a \times \textit{nums}[i] + b) \bmod (10^9+7)
$$

各操作对应如下：

- `append(val)`：这个新数还没有经历当前的 $a$ 和 $b$，所以要存一个 $x$，使得 $a \times x + b = \textit{val}$，即 $x = (\textit{val} - b) \times a^{-1}$；
- `addAll(inc)`：所有真实值都加上 $\textit{inc}$，只需把 $b$ 加上 $\textit{inc}$；
- `multAll(m)`：所有真实值都乘上 $m$，于是 $a$ 和 $b$ 都乘上 $m$；
- `getIndex(idx)`：下标越界返回 $-1$，否则返回 $a \times \textit{nums}[\textit{idx}] + b$。

其中 $a^{-1}$ 表示 $a$ 在模 $10^9+7$ 下的乘法逆元。模数是质数，由费马小定理有 $a^{-1} \equiv a^{\textit{MOD}-2} \pmod{\textit{MOD}}$。

除 $\textit{append}$ 中求逆元需要 $O(\log \textit{MOD})$ 外，其余操作的时间复杂度均为 $O(1)$。空间复杂度 $O(n)$。

## TypeScript 答案

```ts
class Fancy {
    private mod = BigInt(1e9 + 7);
    private nums: bigint[] = [];
    private a = 1n;
    private b = 0n;

    append(val: number): void {
        const x = (((BigInt(val) - this.b) % this.mod) + this.mod) % this.mod;
        this.nums.push((x * this.qpow(this.a, 1e9 + 5)) % this.mod);
    }

    addAll(inc: number): void {
        this.b = (this.b + BigInt(inc)) % this.mod;
    }

    multAll(m: number): void {
        this.a = (this.a * BigInt(m)) % this.mod;
        this.b = (this.b * BigInt(m)) % this.mod;
    }

    getIndex(idx: number): number {
        if (idx >= this.nums.length) {
            return -1;
        }
        return Number((this.a * this.nums[idx] + this.b) % this.mod);
    }

    private qpow(x: bigint, n: number): bigint {
        let res = 1n;
        while (n) {
            if (n & 1) {
                res = (res * x) % this.mod;
            }
            x = (x * x) % this.mod;
            n >>= 1;
        }
        return res;
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1622.Fancy%20Sequence/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
