# 3279. 活塞占据的最大总区域

模拟 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/maximum-total-area-occupied-by-pistons/)　|　[返回本类目录](../README.md)

## 题目

<p>一台旧车的引擎中有一些活塞，我们想要计算活塞 <strong>下方</strong> 的 <strong>最大</strong> 区域。</p>

<p>给定：</p>

<ul>
    <li>一个整数&nbsp;<code>height</code>，表示活塞 <strong>最大</strong> 可到达的高度。</li>
    <li>一个整数数组&nbsp;<code>positions</code>，其中&nbsp;<code>positions[i]</code>&nbsp;是活塞&nbsp;<code>i</code>&nbsp;的当前位置，等于其 <strong>下方</strong>&nbsp;的当前区域。</li>
    <li>一个字符串&nbsp;<code>directions</code>，其中&nbsp;<code>directions[i]</code>&nbsp;是活塞&nbsp;<code>i</code>&nbsp;的当前移动方向，<code>'U'</code> 表示向上，<code>'D'</code> 表示向下。</li>
</ul>

<p>每一秒：</p>

<ul>
    <li>每个活塞向它的当前方向移动 1 单位。即如果方向向上，<code>positions[i]</code> 增加 1。</li>
    <li>如果一个活塞到达了其中一个终点，即&nbsp;<code>positions[i] == 0</code> 或&nbsp;<code>positions[i] == height</code>，它的方向将会改变。</li>
</ul>

<p>返回所有活塞下方的最大可能区域。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">height = 5, positions = [2,5], directions = "UD"</span></p>

<p><span class="example-io"><b>输出：</b>7</span></p>

<p><strong>解释：</strong></p>

<p>当前活塞的位置下方区域最大。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">height = 6, positions = [0,0,6,3], directions = "UUDU"</span></p>

<p><span class="example-io"><b>输出：</b>15</span></p>

<p><strong>解释：</strong></p>

<p>三秒后，活塞将会位于&nbsp;<code>[3, 3, 3, 6]</code>，此时下方区域最大。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= height &lt;= 10<sup>6</sup></code></li>
    <li><code>1 &lt;= positions.length == directions.length &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= positions[i] &lt;= height</code></li>
    <li><code>directions[i]</code>&nbsp;为&nbsp;<code>'U'</code>&nbsp;或&nbsp;<code>'D'</code>。</li>
</ul>

## 解题思路

活塞在 $[0,\textit{height}]$ 内匀速往返，面积是位置之和随时间的折线。 $n\le 10^5$、 $\textit{height}\le 10^6$，不能枚举每一秒。速度只在碰到端点时变号，事件点有限。

## 解题过程

初始面积为位置和，净速度为向上个数减向下个数。在「撞顶/撞底」时刻把对应活塞的速度贡献 $\pm 2$ 写入差分数。按时间排序扫事件，段内面积按匀速更新并取最大。

## TypeScript 答案

```ts
function maxArea(height: number, positions: number[], directions: string): number {
    const delta = new Map<number, number>();
    let diff = 0;
    let res = 0;
    for (let i = 0; i < positions.length; i++) {
        const pos = positions[i];
        const dir = directions[i];
        res += pos;
        if (dir === 'U') {
            diff++;
            delta.set(height - pos, (delta.get(height - pos) ?? 0) - 2);
            delta.set(height * 2 - pos, (delta.get(height * 2 - pos) ?? 0) + 2);
        } else {
            diff--;
            delta.set(pos, (delta.get(pos) ?? 0) + 2);
            delta.set(height + pos, (delta.get(height + pos) ?? 0) - 2);
        }
    }
    let ans = res;
    let pre = 0;
    const keys = [...delta.keys()].sort((a, b) => a - b);
    for (const cur of keys) {
        res += (cur - pre) * diff;
        pre = cur;
        diff += delta.get(cur)!;
        ans = Math.max(ans, res);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3200-3299/3279.Maximum%20Total%20Area%20Occupied%20by%20Pistons/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
