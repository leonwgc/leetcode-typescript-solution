# 1438. 绝对差不超过限制的最长连续子数组

滑动窗口 · 中等　|　[力扣原题](https://leetcode.cn/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>limit</code>。</p>

<p>请你返回&nbsp;<strong>最长非空子数组&nbsp;</strong>的长度，要求该&nbsp;<strong>子数组&nbsp;</strong>中&nbsp;<strong>任意两个元素&nbsp;</strong>之间的差的&nbsp;<strong>绝对值&nbsp;</strong>都&nbsp;<strong>小于或等于</strong> <code>limit</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [8,2,4,7], limit = 4</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>检查所有子数组，计算每个子数组中任意两个元素之间的最大绝对差：<br />
<code>[8]</code> 的最大绝对差为 <code>|8-8| = 0 &lt;= 4</code>。<br />
<code>[8,2]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[8,2,4]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[8,2,4,7]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[2]</code> 的最大绝对差为 <code>|2-2| = 0 &lt;= 4</code>。<br />
<code>[2,4]</code> 的最大绝对差为 <code>|4-2| = 2 &lt;= 4</code>。<br />
<code>[2,4,7]</code> 的最大绝对差为 <code>|7-2| = 5 &gt; 4</code>。注意，元素对 <code>(2, 7)</code> 并不相邻，但仍然需要进行比较。<br />
<code>[4]</code> 的最大绝对差为 <code>|4-4| = 0 &lt;= 4</code>。<br />
<code>[4,7]</code> 的最大绝对差为 <code>|7-4| = 3 &lt;= 4</code>。<br />
<code>[7]</code> 的最大绝对差为 <code>|7-7| = 0 &lt;= 4</code>。<br />
因此，最长子数组的长度为 2。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [10,1,2,4,7,2], limit = 5</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>子数组 <code>[2,4,7,2]</code> 满足条件，因为其中任意两个元素之间的绝对差都不超过 <code>5</code>，最大绝对差为 <code>|7-2| = 5</code>。</p>

<p>该子数组无法向左扩展，因为 <code>[1,2,4,7,2]</code> 包含元素对 <code>(1, 7)</code>，其绝对差为 <code>|7-1| = 6 &gt; 5</code>。因此，最长子数组的长度为 4。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [4,2,2,2,4,4,2,2], limit = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<p>由于 <code>limit = 0</code>，子数组中任意两个元素都必须相等，因此只有由相同元素连续组成的子数组才满足条件。</p>

<p>满足条件的最长子数组为 <code>[2,2,2]</code>，长度为 3。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= limit &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**二分查找 + 滑动窗口**

方法一对每个右端点动态收缩，长度本身具有单调性：若存在长为 $\textit{mid}$ 的合法段，则更短的也存在。可二分长度，再用两个单调队列检查是否有窗口满足差值约束。

时间仍为 $O(n \log n)$，把「求最长」改成了判定问题。

## 解题过程

我们注意到，如果一个长度为 $k$ 的子数组满足条件，那么长度 $k' < k$ 的子数组也满足条件，这存在着单调性，因此，我们可以使用二分查找，找到最长的满足条件的子数组。

我们定义二分查找的左边界 $l = 0$，右边界 $r = n$。对于每个 $\textit{mid} = \frac{l + r + 1}{2}$，我们检查是否存在一个长度为 $\textit{mid}$ 的子数组满足条件。如果存在，我们更新 $l = \textit{mid}$，否则更新 $r = \textit{mid} - 1$。那么问题转换为数组中是否存在一个长度为 $\textit{mid}$ 的子数组满足条件，这其实是求滑动窗口中的最大值和最小值的差值不超过 $\textit{limit}$。我们可以用两个单调队列分别维护窗口内的最大值和最小值。

时间复杂度 $O(n \log n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function longestSubarray(nums: number[], limit: number): number {
    const n = nums.length;
    let [l, r] = [0, n];
    const check = (k: number): boolean => {
        const minq = new Deque<number>();
        const maxq = new Deque<number>();
        for (let i = 0; i < n; ++i) {
            while (!minq.isEmpty() && i - minq.frontValue()! + 1 > k) {
                minq.popFront();
            }
            while (!maxq.isEmpty() && i - maxq.frontValue()! + 1 > k) {
                maxq.popFront();
            }
            while (!minq.isEmpty() && nums[minq.backValue()!] >= nums[i]) {
                minq.popBack();
            }
            while (!maxq.isEmpty() && nums[maxq.backValue()!] <= nums[i]) {
                maxq.popBack();
            }
            minq.pushBack(i);
            maxq.pushBack(i);
            if (i >= k - 1 && nums[maxq.frontValue()!] - nums[minq.frontValue()!] <= limit) {
                return true;
            }
        }
        return false;
    };
    while (l < r) {
        const mid = (l + r + 1) >> 1;
        if (check(mid)) {
            l = mid;
        } else {
            r = mid - 1;
        }
    }
    return l;
}

class Node<T> {
    value: T;
    next: Node<T> | null;
    prev: Node<T> | null;

    constructor(value: T) {
        this.value = value;
        this.next = null;
        this.prev = null;
    }
}

class Deque<T> {
    private front: Node<T> | null;
    private back: Node<T> | null;
    private size: number;

    constructor() {
        this.front = null;
        this.back = null;
        this.size = 0;
    }

    pushFront(val: T): void {
        const newNode = new Node(val);
        if (this.isEmpty()) {
            this.front = newNode;
            this.back = newNode;
        } else {
            newNode.next = this.front;
            this.front!.prev = newNode;
            this.front = newNode;
        }
        this.size++;
    }

    pushBack(val: T): void {
        const newNode = new Node(val);
        if (this.isEmpty()) {
            this.front = newNode;
            this.back = newNode;
        } else {
            newNode.prev = this.back;
            this.back!.next = newNode;
            this.back = newNode;
        }
        this.size++;
    }

    popFront(): T | undefined {
        if (this.isEmpty()) {
            return undefined;
        }
        const value = this.front!.value;
        this.front = this.front!.next;
        if (this.front !== null) {
            this.front.prev = null;
        } else {
            this.back = null;
        }
        this.size--;
        return value;
    }

    popBack(): T | undefined {
        if (this.isEmpty()) {
            return undefined;
        }
        const value = this.back!.value;
        this.back = this.back!.prev;
        if (this.back !== null) {
            this.back.next = null;
        } else {
            this.front = null;
        }
        this.size--;
        return value;
    }

    frontValue(): T | undefined {
        return this.front?.value;
    }

    backValue(): T | undefined {
        return this.back?.value;
    }

    getSize(): number {
        return this.size;
    }

    isEmpty(): boolean {
        return this.size === 0;
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1400-1499/1438.Longest%20Continuous%20Subarray%20With%20Absolute%20Diff%20Less%20Than%20or%20Equal%20to%20Limit/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
