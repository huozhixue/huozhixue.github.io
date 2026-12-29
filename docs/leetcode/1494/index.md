# 1494：并行课程 II（2081 分）
> <u>**[力扣第 29 场双周赛第 4 题](https://leetcode.cn/problems/parallel-courses-ii/)**</u>

## 题目

<p>给你一个整数 <code>n</code> 表示某所大学里课程的数目，编号为 <code>1</code> 到 <code>n</code> ，数组 <code>relations</code> 中， <code>relations[i] = [x<sub>i</sub>, y<sub>i</sub>]</code>  表示一个先修课的关系，也就是课程 <code>x<sub>i</sub></code> 必须在课程 <code>y<sub>i</sub></code><sub> </sub>之前上。同时你还有一个整数 <code>k</code> 。</p>

<p>在一个学期中，你 <strong>最多</strong> 可以同时上 <code>k</code> 门课，前提是这些课的先修课在之前的学期里已经上过了。</p>

<p>请你返回上完所有课最少需要多少个学期。题目保证一定存在一种上完所有课的方式。</p>



<p><strong>示例 1：</strong></p>

<p><strong><img alt="" src="https://assets.leetcode-cn.com/aliyun-lc-upload/uploads/2020/06/27/leetcode_parallel_courses_1.png" style="height: 164px; width: 300px;" /></strong></p>

<pre>
<strong>输入：</strong>n = 4, relations = [[2,1],[3,1],[1,4]], k = 2
<strong>输出：</strong>3
<strong>解释：</strong>上图展示了题目输入的图。在第一个学期中，我们可以上课程 2 和课程 3 。然后第二个学期上课程 1 ，第三个学期上课程 4 。
</pre>

<p><strong>示例 2：</strong></p>

<p><strong><img alt="" src="https://assets.leetcode-cn.com/aliyun-lc-upload/uploads/2020/06/27/leetcode_parallel_courses_2.png" style="height: 234px; width: 300px;" /></strong></p>

<pre>
<strong>输入：</strong>n = 5, relations = [[2,1],[3,1],[4,1],[1,5]], k = 2
<strong>输出：</strong>4
<strong>解释：</strong>上图展示了题目输入的图。一个最优方案是：第一学期上课程 2 和 3，第二学期上课程 4 ，第三学期上课程 1 ，第四学期上课程 5 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 11, relations = [], k = 2
<strong>输出：</strong>6
</pre>



<p><strong>提示：</strong></p>

<ul>
<li><code>1 &lt;= n &lt;= 15</code></li>
<li><code>1 &lt;= k &lt;= n</code></li>
<li><code>0 &lt;= relations.length &lt;= n * (n-1) / 2</code></li>
<li><code>relations[i].length == 2</code></li>
<li><code>1 &lt;= x<sub>i</sub>, y<sub>i</sub> &lt;= n</code></li>
<li><code>x<sub>i</sub> != y<sub>i</sub></code></li>
<li>所有先修关系都是不同的，也就是说 <code>relations[i] != relations[j]</code> 。</li>
<li>题目输入的图是个有向无环图。</li>
</ul>


**相似问题：**
- [1136：并行课程（1710 分）](/leetcode/1136)


## 分析

- n 很小，考虑按集合状态递归
- 设当前状态 u，在剩下的课程里选至多 k 个，每个课程 i 必须满足 i 的先修课都在 u 中
- 于是预处理所有课程的先修课集合 D，从剩下的有效课程选不超过 k 个的集合，递归即可
- 显然多选更优，因此只考虑 min(k,剩下的有效课程个数) 个元素的集合

## 解答


```python []
class Solution:
    def minNumberOfSemesters(self, n: int, relations: List[List[int]], k: int) -> int:
        @cache
        def dfs(u):
            if u==(1<<n)-1:
                return 0
            A = [1<<i for i in range(n) if not u>>i&1 and u&D[i]==D[i]]
            k2 = min(k,len(A))
            return 1+min(dfs(u|sum(sub)) for sub in combinations(A,k2))
        
        D = [0]*n
        for x,y in relations:
            D[y-1] |= 1<<(x-1)
        return dfs(0)
```
1494 ms