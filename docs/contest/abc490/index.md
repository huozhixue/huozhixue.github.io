# AtCoder Goods Programming Contest (AtCoder Beginner Contest 490)
> <u>**[AtCoder Goods Programming Contest (AtCoder Beginner Contest 490)](https://atcoder.jp/contests/abc490)**</u>

## [E - Buying in Bulk, Little by Little](https://atcoder.jp/contests/abc490/tasks/abc490_e)

- 列 `i` 最后为空说明它恰好被选了 `Ai` 次，且操作顺序无关，等价于求覆盖每个位置 `i` 恰好 `Ai` 次、长度不超过 `K` 的区间的最少个数
- 从左到右扫描，维护当前仍在延伸的区间，按起点分组存进 deque（旧 → 新）：
	- 起点 `≤ i-K` 的区间已无法继续延伸，必须结束
	- 活跃数 `> Ai` 时优先结束起点最旧的（剩余寿命最短，起点新的能延伸更远）；活跃数 `< Ai` 时只能在 `i` 新开区间，答案加上缺口

```python []
import sys
from itertools import *
from collections import *
from heapq import *
from bisect import *
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]
fmin = lambda x,y: x if x<y else y
fmax = lambda x,y: x if x>y else y

n,k = LII()
A = LII()
q = deque()                                                   
s = 0                                                    
res = 0
for i,a in enumerate(A):
    while q and q[0][0]<=i-k:
        s -= q.popleft()[1]
    if s>a:        
        while s>a:
            if q[0][1]<=s-a:
                s -= q.popleft()[1]
            else:
                q[0][1] -= s-a
                s = a
    else:                                      
        q.append([i,a-s])
        res += a-s
        s = a
print(res)
```
133 ms

## [F - Circular Lights](https://atcoder.jp/contests/abc490/tasks/abc490_f)

- 设 `xi` 为从灯 `i` 开始操作的次数，只需考虑 `0 ≤ xi < 8`（多按 8 次等于没按），令 `di = (Bi-Ai) % 8`
- 灯 `i` 被影响 `Wi = xi + x[i-1] + ... + x[i-K+1] ≡ di`，相邻作差得 `xi - x[i-K] ≡ ci = di - d[i-1] (mod 8)`
- 按 `mod g = gcd(N,K)` 将下标分成 `g` 条长为 `N/g` 的链，沿链递推可写成 `xi ≡ a + pi (mod 8)`，a 是每条链起点的自由变量；绕链一圈若不自洽则无解
- 差分只保证了相邻 `Wi` 的差，还需某个 `Wi ≡ di`，为了方便，考虑令 `W[k-1] ≡ d[k-1]`
- 对每条链枚举 `a ∈ [0,8)` 计算 t 为对 `W[k-1]` 的贡献，s 为操作次数，dp 递推，最后取 `dp[d[k-1]]` 即为所求

```python []
import sys
from itertools import *
from collections import *
from heapq import *
from bisect import *
from math import gcd
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]
fmin = lambda x,y: x if x<y else y
fmax = lambda x,y: x if x>y else y

inf = 10**10
n,k = LII()
A = LII()
B = LII()
D = [(B[i]-A[i])%8 for i in range(n)]
C = [(D[i]-D[(i-1)%n])%8 for i in range(n)]
g = gcd(n,k)
p = [0]*n
for i in range(g):
    for _ in range(n//g):
        j = (i+k)%n
        p[j] = (p[i]+C[j])%8
        i = j
    if p[i]!=0:
        exit(print(-1))
dp = [inf]*8
dp[0] = 0
for i in range(g):
    ndp = [inf]*8
    for a in range(8):
        t,s = 0,0
        for j in range(i,n,g):
            x = (a+p[j])%8
            s += x
            if j<k:
                t += x
        for b in range(8):
            c = (t+b)%8
            ndp[c] = min(ndp[c],s+dp[b])
    dp = ndp
res = dp[D[k-1]]
print(res if res<inf else -1)
```
209 ms

## [G - Line of 8 Colors](https://atcoder.jp/contests/abc490/tasks/abc490_g)

- 固定颜色从左到右的排列。同色不交叉最优：颜色 `c` 的 `nc` 人按坐标升序排在 `[lc, lc+nc-1]`，令 `y[c][j] = X[c][j]-j`，代价为 `Σ|y[c][j]-lc|`
- 设 `Pc` 为前面颜色的总人数，`uc = lc-Pc`，则区间不重叠等价于 `u1 ≤ u2 ≤ ... ≤ uK`，即 L1 损失下的保序回归（PAV）
- PAV：每个颜色先作为一个块入栈，若栈顶两块中位数（偶数取较大者）逆序就合并。由于 `y[c]` 单调不减，块内所有值来自至多 8 条有序数组，用值二分求上中位数、前缀和求代价，均 `O(K log N)`
- 颜色数 `K ≤ 8`，DFS 枚举 `K!` 种排列并回滚栈；前处理 `O(N log N)`，总复杂度 `O(N log N + K!·K log N log X)`

```python []
import sys
from itertools import *
from collections import *
from heapq import *
from bisect import *
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]
fmin = lambda x,y: x if x<y else y
fmax = lambda x,y: x if x>y else y

n = II()
by = {}
for _ in range(n):
    x,c = LII()
    by.setdefault(c,[]).append(x)
cs = sorted(by)
K = len(cs)
Y,PS,N,smed,scost = [],[],[],[],[]
for c in cs:
    v = sorted(by[c]); m = len(v)
    y = [v[j]-j for j in range(m)]
    ps = [0]
    for a in y: ps.append(ps[-1]+a)
    med = y[m//2]
    cost = med*(m//2) - ps[m//2] + (ps[m]-ps[m//2]) - med*(m-m//2)
    Y.append(y); PS.append(ps); N.append(m)
    smed.append(med); scost.append(cost)

INF = 10**30
ans = INF
P = [0]*(K+1)
perm = [0]*K
used = [False]*K

def merge(l,m,r,ml,mr):
    arr = [(Y[perm[j]], P[j], N[perm[j]], PS[perm[j]]) for j in range(l,r+1)]
    k = sum(t[2] for t in arr)//2
    lo,hi = (ml,mr) if ml < mr else (mr,ml)
    while lo < hi:
        mid = (lo+hi)//2
        cnt = 0
        for a,sh,_,_ in arr:
            cnt += bisect_right(a, mid+sh)
        if cnt >= k+1: hi = mid
        else: lo = mid+1
    med = lo
    cost = 0
    for a,sh,m,ps in arr:
        v = med+sh
        c = bisect_right(a, v)
        s = ps[m]; sl = ps[c]
        cost += v*c - sl + (s-sl) - v*(m-c)
    return (l,r,med,cost)

def dfs(k,tot,st):
    global ans
    if k == K:
        ans = fmin(ans, sum(b[3] for b in st))
        return
    for c in range(K):
        if used[c]: continue
        used[c] = True
        perm[k] = c
        P[k+1] = tot + N[c]
        ns = st + [(k,k,smed[c]-tot,scost[c])]
        while len(ns) >= 2 and ns[-2][2] > ns[-1][2]:
            b2 = ns.pop(); b1 = ns.pop()
            ns.append(merge(b1[0], b1[1], b2[1], b1[2], b2[2]))
        dfs(k+1, P[k+1], ns)
        used[c] = False

dfs(0,0,[])
print(ans)
```
