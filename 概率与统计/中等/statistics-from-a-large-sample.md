# 1093. 大样本统计

概率与统计 · 中等　|　[力扣原题](https://leetcode.cn/problems/statistics-from-a-large-sample/)　|　[返回本类目录](../README.md)

## 题目

<p>我们对&nbsp;<code>0</code>&nbsp;到&nbsp;<code>255</code>&nbsp;之间的整数进行采样，并将结果存储在数组&nbsp;<code>count</code>&nbsp;中：<code>count[k]</code>&nbsp;就是整数&nbsp;<code>k</code> 在样本中出现的次数。</p>

<p>计算以下统计数据:</p>

<ul>
    <li><code>minimum</code>&nbsp;：样本中的最小元素。</li>
    <li><code>maximum</code>&nbsp;：样品中的最大元素。</li>
    <li><code>mean</code>&nbsp;：样本的平均值，计算为所有元素的总和除以元素总数。</li>
    <li><code>median</code>&nbsp;：
    <ul>
        <li>如果样本的元素个数是奇数，那么一旦样本排序后，中位数 <code>median</code> 就是中间的元素。</li>
        <li>如果样本中有偶数个元素，那么中位数<code>median</code> 就是样本排序后中间两个元素的平均值。</li>
    </ul>
    </li>
    <li><code>mode</code>&nbsp;：样本中出现次数最多的数字。保众数是 <strong>唯一</strong> 的。</li>
</ul>

<p>以浮点数数组的形式返回样本的统计信息<em>&nbsp;</em><code>[minimum, maximum, mean, median, mode]</code>&nbsp;。与真实答案误差在<em>&nbsp;</em><code>10<sup>-5</sup></code><em>&nbsp;</em>内的答案都可以通过。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>count = [0,1,3,4,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]
<strong>输出：</strong>[1.00000,3.00000,2.37500,2.50000,3.00000]
<strong>解释：</strong>用count表示的样本为[1,2,2,2,3,3,3,3]。
最小值和最大值分别为1和3。
均值是(1+2+2+2+3+3+3+3) / 8 = 19 / 8 = 2.375。
因为样本的大小是偶数，所以中位数是中间两个元素2和3的平均值，也就是2.5。
众数为3，因为它在样本中出现的次数最多。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>count = [0,4,3,2,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]
<strong>输出：</strong>[1.00000,4.00000,2.18182,2.00000,1.00000]
<strong>解释：</strong>用count表示的样本为[1,1,1,1,2,2,3,3,3,4,4]。
最小值为1，最大值为4。
平均数是(1+1+1+1+2+2+2+3+3+4+4)/ 11 = 24 / 11 = 2.18181818…(为了显示，输出显示了整数2.18182)。
因为样本的大小是奇数，所以中值是中间元素2。
众数为1，因为它在样本中出现的次数最多。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>count.length == 256</code></li>
    <li><code>0 &lt;= count[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= sum(count) &lt;= 10<sup>9</sup></code></li>
    <li>&nbsp;<code>count</code>&nbsp;的众数是 <strong>唯一</strong> 的</li>
</ul>

## 解题思路

**模拟**

样本以 $0..255$ 的频次给出，总数可达 $10^9$，不能展开。最小、最大、和、众数都可以在扫频次数组时得到；中位数则要按累计频次定位第 $k$ 个元素。

一遍扫描更新 $mi,mx,s,\textit{cnt}$ 以及频次最大的 $\textit{mode}$。`find(i)` 沿 $\textit{count}$ 累加直到达到第 $i$ 个样本。

总数为奇数取正中一个，偶数取中间两个的平均，再与均值 $s/\textit{cnt}$ 一起返回。

## 解题过程

我们直接根据题目描述模拟即可，定义以下变量：

- 变量 $mi$ 表示最小值；
- 变量 $mx$ 表示最大值；
- 变量 $s$ 表示总和；
- 变量 $\textit{cnt}$ 表示总个数；
- 变量 $\textit{mode}$ 表示众数。

我们遍历数组 $\textit{count}$，对于当前遍历到的数字 $\textit{count}[k]$，如果 $\textit{count}[k] \gt 0$，那么我们做以下更新操作：

- 更新 $mi = \min(mi, k)$；
- 更新 $mx = \max(mx, k)$；
- 更新 $s = s + k \times \textit{count}[k]$；
- 更新 $\textit{cnt} = \textit{cnt} + \textit{count}[k]$；
- 如果 $\textit{count}[k] \gt \textit{count}[\textit{mode}]$，那么更新 $\textit{mode} = k$。

遍历结束后，我们再根据 $\textit{cnt}$ 的奇偶性来计算中位数 $\textit{median}$，如果 $\textit{cnt}$ 是奇数，那么中位数就是第 $\lfloor \frac{\textit{cnt}}{2} \rfloor + 1$ 个数字，如果 $\textit{cnt}$ 是偶数，那么中位数就是第 $\lfloor \frac{\textit{cnt}}{2} \rfloor$ 和第 $\lfloor \frac{\textit{cnt}}{2} \rfloor + 1$ 个数字的平均值。

> 这里我们通过一个简单的辅助函数 $\textit{find}(i)$ 来找到第 $i$ 个数字，具体实现可以参考下面的代码。

最后，我们将 $mi, mx, \frac{s}{\textit{cnt}}, \textit{median}, \textit{mode}$ 放入答案数组中返回即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 是数组 $\textit{count}$ 的长度。

## TypeScript 答案

```ts
function sampleStats(count: number[]): number[] {
    const find = (i: number): number => {
        for (let k = 0, t = 0; ; ++k) {
            t += count[k];
            if (t >= i) {
                return k;
            }
        }
    };
    let mi = 1 << 30;
    let mx = -1;
    let [s, cnt, mode] = [0, 0, 0];
    for (let k = 0; k < count.length; ++k) {
        if (count[k] > 0) {
            mi = Math.min(mi, k);
            mx = Math.max(mx, k);
            s += k * count[k];
            cnt += count[k];
            if (count[k] > count[mode]) {
                mode = k;
            }
        }
    }
    const median =
        cnt % 2 === 1 ? find((cnt >> 1) + 1) : (find(cnt >> 1) + find((cnt >> 1) + 1)) / 2;
    return [mi, mx, s / cnt, median, mode];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1093.Statistics%20from%20a%20Large%20Sample/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
