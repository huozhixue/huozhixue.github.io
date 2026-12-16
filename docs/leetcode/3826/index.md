# 3826：最小分割分数（2345 分）
> <u>**[力扣第 175 场双周赛第 4 题](https://leetcode.cn/problems/minimum-partition-score/)**</u>

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>k</code>。</p>


<p>你的任务是将 <code>nums</code> 分割成 <strong>恰好</strong> <code>k</code> 个子数组，并返回所有有效分割方案中 <strong>最小可能的分数</strong>。</p>

<p>一个分割方案的 <strong>分数</strong> 是其所有子数组 <strong>值</strong> 的 <strong>总和</strong>。</p>

<p>子数组的 <strong>值</strong> 定义为 <code>sumArr * (sumArr + 1) / 2</code>，其中 <code>sumArr</code> 是该子数组元素的总和。</p>

<p><strong>子数组</strong> 是数组中连续的非空元素序列。</p>



<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [5,1,2,1], k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">25</span></p>

<p><strong>解释：</strong></p>

<ul>
<li>我们必须将数组分割成 <code>k = 2</code> 个子数组。一种最优方案是 <code>[5]</code> 和 <code>[1, 2, 1]</code>。</li>
<li>第一个子数组的 <code>sumArr = 5</code>，<code>value = 5 × 6 / 2 = 15</code>。</li>
<li>第二个子数组的 <code>sumArr = 1 + 2 + 1 = 4</code>，<code>value = 4 × 5 / 2 = 10</code>。</li>
<li>该分割方案的分数为 <code>15 + 10 = 25</code>，这是可能的最小分数。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,3,4], k = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">55</span></p>

<p><strong>解释：</strong></p>

<ul>
<li>由于必须分割成 <code>k = 1</code> 个子数组，所有元素都属于同一个子数组：<code>[1, 2, 3, 4]</code>。</li>
<li>该子数组的 <code>sumArr = 1 + 2 + 3 + 4 = 10</code>，<code>value = 10 × 11 / 2 = 55</code>。</li>
<li>该分割方案的分数为 55，这是可能的最小分数。</li>
</ul>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,1,1], k = 3</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<ul>
<li>我们必须将数组分割成 <code>k = 3</code> 个子数组。唯一的有效分割方案是 <code>[1], [1], [1]</code>。</li>
<li>每个子数组的 <code>sumArr = 1</code>，<code>value = 1 × 2 / 2 = 1</code>。</li>
<li>该分割方案的分数为 <code>1 + 1 + 1 = 3</code>，这是可能的最小分数。</li>
</ul>
</div>



<p><strong>提示：</strong></p>

<ul>
<li><code>1 &lt;= nums.length &lt;= 1000</code></li>
<li><code>1 &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
<li><code>1 &lt;= k &lt;= nums.length </code></li>
</ul>




## 分析

### #1  四边形不等式优化

- 参考：[四边形不等式优化](https://leetcode.cn/link/?target=https%3A%2F%2Foi.wiki%2Fdp%2Fopt%2Fquadrangle%2F)
- f(k,i) 代表 nums[:i+1] 刚好 k 个区间的最小值
- w(j,i) 代表转移时 f(k,i)←f(k−1,j)+w(j,i) (也可以加在一起作为 w(j,i))
- opt(k,i) 代表 f(k,i) 的最小最优决策点 j，即由 f(k-1,j) 转移最优
- 利用 opt⁡(k−1,i)≤opt⁡(k,i)≤opt⁡(k,i+1) 即可优化，简单高效

Python

```python
class Solution:
    def minPartitionScore(self, nums: List[int], k: int) -> int:
        def partition_dp(w,n,K):                # 至多 k 段的最优值
            f = [inf]*(n+1)
            f[0] = 0
            pt = [0]*(n+1)                      # 上一层每个 i 的最优 j
            for _ in range(K):
                nf = [inf]*(n+1)
                npt = [n]*(n+2)
                for i in range(n,-1,-1):
                    for j in range(pt[i],npt[i+1]+1):
                        v = f[j]+w(j,i)
                        if v<nf[i]:
                            nf[i] = v
                            npt[i] = j
                f = nf
                pt = npt
            return f[n]

        def w(i,j):
            s = p[j]-p[i]
            return s*(s+1)//2
            
        p = [0]+list(accumulate(nums))
        return partition_dp(w,len(nums),k)
```

4895 ms

### #2 通用的 LARSCH 算法

- 更通用的是简化 LARSCH 算法 ，当 𝑤(𝑗,𝑖) 需要动态计算，或者只支持移动访问时都能处理

Python

```python
class Solution:
    def minPartitionScore(self, nums: List[int], k: int) -> int:
        def w(i,j):
            s = p[j]-p[i]
            return s*(s+1)//2+f[i]

        def update(i,j):
            tmp = w(i,j)
            if tmp<nf[j]:
                nf[j] = tmp
                pt[j] = i

        # 递归求解区间 (l, r] 内的问题
        def dfs(l,r):
            mid = (l+r+1)//2
            for j in range(pt[l],pt[r]+1):
                update(j,mid)
            if mid<r:
                dfs(l,mid)
            for j in range(l+1,mid+1):
                update(j,r)
            if mid>l:
                dfs(mid,r)

        n = len(nums)
        p = [0]+list(accumulate(nums))
        f = [0]+[inf]*n
        for kk in range(k):
            nf = [inf]*(n+1)
            pt = [0]*(n+1)
            update(kk,kk)
            update(kk,n)
            dfs(kk,n)
            f = nf
        return f[-1]
```

18480 ms

### #3 结合 wqs 二分

- 参考： [wqs 二分](https://leetcode.cn/link/?target=https%3A%2F%2Foi.wiki%2Fdp%2Fopt%2Fwqs-binary-search%2F)
- 通用的简化 LARSCH 算法可以结合 wqs 二分，达到更优的时间

## 解答

```python []
class Solution:
    def minPartitionScore(self, nums: List[int], k: int) -> int:
        def larsch(w,f,mode="min"):        # f[i]=min{0<=j<i}w(j,i)
            if mode=="max":
                larsch(lambda j,i:-w(j,i),f)
                f[:] = [-x for x in f]
                return 
            n = len(f)
            opt = [-1]*n
            opt[0] = 0
            if n<=1:
                return 
            
            def upd(j,i):
                v = w(j,i)
                if opt[i]==-1 or v<f[i]:
                    opt[i] = j
                    f[i] = v

            def solve(l,r):
                if l>=r:
                    return
                mid = (l+r+1)>>1
                lim = opt[r] if opt[r]<mid else mid-1
                for j in range(opt[l],lim+1):
                    upd(j,mid)
                if mid<r:
                    solve(l,mid)
                for j in range(l,mid):
                    upd(j,r)
                if l<mid:
                    solve(mid,r)

            upd(0,n-1)
            solve(0,n-1)

        def wqs(ev,k,l,r):          # 选恰好 k 个的最大/小收益
            res = 0
            while l<=r:
                mid = (l+r)//2
                s,c = ev(mid)
                if c<=k:
                    res = s-k*mid   # 求最大/小值，对应的是 +- 
                    if c==k:
                        break
                    r = mid-1
                else:
                    l = mid+1
            return res

        def ev(x):                  # 额外代价x时，最大/小收益s及对应最小次数c。求最大/小收益是减去/加上代价
            def w(j,i):
                s = p[i]-p[j]
                t,c = f[j]
                return ((s+1)*s//2+t+x,c+1)
            f = [(0,0) for _ in range(n+1)]
            larsch(w,f)
            return f[-1]

        n = len(nums)
        p = [0]+list(accumulate(nums))
        s = p[-1]
        return wqs(ev,k,0,s*s+s)
```
2868 ms


