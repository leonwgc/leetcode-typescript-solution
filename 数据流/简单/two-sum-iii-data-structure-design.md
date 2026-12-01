# 170. 两数之和 III - 数据结构设计

数据流 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/two-sum-iii-data-structure-design/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一个接收整数流的数据结构，该数据结构支持检查是否存在两数之和等于特定值。</p>

<p>实现 <code>TwoSum</code> 类：</p>

<ul>
    <li><code>TwoSum()</code> 使用空数组初始化 <code>TwoSum</code> 对象</li>
    <li><code>void add(int number)</code> 向数据结构添加一个数 <code>number</code></li>
    <li><code>boolean find(int value)</code> 寻找数据结构中是否存在一对整数，使得两数之和与给定的值相等。如果存在，返回 <code>true</code> ；否则，返回 <code>false</code> 。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
["TwoSum", "add", "add", "add", "find", "find"]
[[], [1], [3], [5], [4], [7]]
<strong>输出：</strong>
[null, null, null, null, true, false]

<strong>解释：</strong>
TwoSum twoSum = new TwoSum();
twoSum.add(1);   // [] --&gt; [1]
twoSum.add(3);   // [1] --&gt; [1,3]
twoSum.add(5);   // [1,3] --&gt; [1,3,5]
twoSum.find(4);  // 1 + 3 = 4，返回 true
twoSum.find(7);  // 没有两个整数加起来等于 7 ，返回 false</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>-10<sup>5</sup> &lt;= number &lt;= 10<sup>5</sup></code></li>
    <li><code>-2<sup>31</sup> &lt;= value &lt;= 2<sup>31</sup> - 1</code></li>
    <li>最多调用 <code>10<sup>4</sup></code> 次 <code>add</code> 和 <code>find</code></li>
</ul>

## 解题思路

**哈希表**

要支持随时加数，并查询是否存在和为给定值的两数。最多 $10^4$ 次调用。若每次 $\textit{find}$ 都排序再双指针，加数会打乱顺序。用哈希表记下每个数的出现次数： $\textit{add}$ 为 $O(1)$； $\textit{find}$ 枚举 $x$ 查 $\textit{value}-x$，注意 $x$ 与 $\textit{value}-x$ 相同时次数至少为 $2$。

## 解题过程

我们用哈希表 `cnt` 存储数字出现的次数。

调用 $\textit{add}$ 方法时，将数字 `number` 的出现次数加一。

调用 $\textit{find}$ 方法时，遍历哈希表 `cnt`，对于每个键 `x`，判断 `value - x` 是否也是哈希表 `cnt` 的键，如果是，判断 `x` 是否等于 `value - x`，如果不等，说明找到了一对和为 $\textit{value}$ 的数字，返回 `true`；如果等，判断 `x` 的出现次数是否大于 `1`，如果大于 `1`，说明找到了一对和为 $\textit{value}$ 的数字，返回 `true`；如果小于等于 `1`，说明没有找到一对和为 $\textit{value}$ 的数字，继续遍历哈希表 `cnt`，如果遍历结束都没有找到，返回 `false`。

时间复杂度：

- $\textit{add}$ 方法的时间复杂度为 $O(1)$；
- $\textit{find}$ 方法的时间复杂度为 $O(n)$。

空间复杂度 $O(n)$。其中 $n$ 为哈希表 $\textit{cnt}$ 的大小。

## TypeScript 答案

```ts
class TwoSum {
    private cnt: Map<number, number> = new Map();
    constructor() {}

    add(number: number): void {
        this.cnt.set(number, (this.cnt.get(number) || 0) + 1);
    }

    find(value: number): boolean {
        for (const [x, v] of this.cnt) {
            const y = value - x;
            if (this.cnt.has(y) && (x !== y || v > 1)) {
                return true;
            }
        }
        return false;
    }
}

/**
 * Your TwoSum object will be instantiated and called as such:
 * var obj = new TwoSum()
 * obj.add(number)
 * var param_2 = obj.find(value)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0170.Two%20Sum%20III%20-%20Data%20structure%20design/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
