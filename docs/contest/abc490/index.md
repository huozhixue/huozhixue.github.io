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

- 固定颜色从左到右的排列
	- 同色不交叉最优，故每个人的最终相对位置就确定了
	- 将每个人的坐标减去相对位置，问题即转化为将同种颜色的放到同一个坐标，并保证不同颜色的坐标符合给定的排列顺序
- 把每种颜色的集合看作一块，按给定的排列顺序入栈
	- 若栈顶两块的中位数逆序了，最优的方案是将它们拉到同一个位置，因此可以将它们合并，重新计算中位数
- 如果所有排列都暴力转化坐标+合并数组，时间不允许
	- 考虑不实际转化，而是记录颜色块的偏移量
	- 计算多个颜色块合并后的中位数，可以采用二分，因为每个颜色块都是有序的，注意偏移量即可
	- 计算出中位数后，再根据前缀和计算把合并块内所有人拉到中位数的代价即可
- 注意到顺序固定的多个颜色块，其中位数和代价是确定的（不考虑全局偏移量），可以用记忆化加速，注意保存的不是全局偏移量，栈中两块比较时要去掉偏移量的影响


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
from functools import cache

inf = 10**16
n = II()
B = [[] for _ in range(8)]
for _ in range(n):
    x,c = LII()
    B[c-1].append(x)
B = [A for A in B if A]
PS = []
for A in B:
    A.sort()
    p = [0]
    for i in range(len(A)):
        A[i] -= i 
        p.append(p[-1]+A[i])
    PS.append(p)

@cache
def cal(v):
    l,r = inf,-inf
    D = [0]
    for id in v:
        A = B[id]
        l,r = min(l,A[0]-D[-1]),max(r,A[-1]-D[-1])
        D.append(D[-1]+len(A))
    x = l
    while l<=r:
        mid = (l+r)//2
        s = 0
        for id,dt in zip(v,D):
            s += bisect_right(B[id],mid+dt)
        if s>=(D[-1]+1)//2:
            x = mid
            r = mid-1
        else:
            l = mid+1
    w = 0
    for id,dt in zip(v,D):
        y = x+dt
        p = PS[id]
        pos = bisect_right(B[id],y)
        w += y*pos-p[pos]
        w += p[-1]-p[pos]-y*(len(p)-1-pos)
    return x,w

res = inf
for ids in permutations(range(len(B))):
    sk = []
    for id in ids:
        v,sz = (id,),len(B[id])
        mid,w = cal(v)
        while sk and sk[-1][1]>mid-sk[-1][2]:
            v2,sz2,_,_ = sk.pop()
            v,sz = v2+v,sz2+sz
            mid,w = cal(v)
        sk.append((v,sz,mid,w))
    res = min(res,sum(a[-1] for a in sk))
print(res)
```
2600 ms
