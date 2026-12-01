# 239. 滑动窗口最大值

单调队列 · 困难　|　[力扣原题](https://leetcode.cn/problems/sliding-window-maximum/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>，有一个大小为&nbsp;<code>k</code><em>&nbsp;</em>的滑动窗口从数组的最左侧移动到数组的最右侧。你只可以看到在滑动窗口内的 <code>k</code>&nbsp;个数字。滑动窗口每次只向右移动一位。</p>

<p>返回 <em>滑动窗口中的最大值 </em>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<b>输入：</b>nums = [1,3,-1,-3,5,3,6,7], k = 3
<b>输出：</b>[3,3,5,5,6,7]
<b>解释：</b>
滑动窗口的位置                最大值
---------------               -----
[1  3  -1] -3  5  3  6  7       <strong>3</strong>
 1 [3  -1  -3] 5  3  6  7       <strong>3</strong>
 1  3 [-1  -3  5] 3  6  7      <strong> 5</strong>
 1  3  -1 [-3  5  3] 6  7       <strong>5</strong>
 1  3  -1  -3 [5  3  6] 7       <strong>6</strong>
 1  3  -1  -3  5 [3  6  7]      <strong>7</strong>
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<b>输入：</b>nums = [1], k = 1
<b>输出：</b>[1]
</pre>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>-10<sup>4</sup>&nbsp;&lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
    <li><code>1 &lt;= k &lt;= nums.length</code></li>
</ul>

## 解题思路

**单调队列**

队列保存候选最大值的下标，队首到队尾的值递减。较小且更早的元素不可能成为未来的窗口最大值。

## 解题过程

右端每前进一步，先移出过期队首，再弹出所有不大于新数的队尾。窗口形成后读队首；用下标游标让队首删除保持常数时间。

## TypeScript 答案

```ts
function maxSlidingWindow(nums: number[], k: number): number[] {
    const deque: number[] = [],
        answer: number[] = [];
    let head = 0;
    for (let r = 0; r < nums.length; r++) {
        while (head < deque.length && deque[head] <= r - k) head++;
        while (head < deque.length && nums[deque[deque.length - 1]] <= nums[r]) deque.pop();
        deque.push(r);
        if (r + 1 >= k) answer.push(nums[deque[head]]);
    }
    return answer;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0239.Sliding%20Window%20Maximum/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
