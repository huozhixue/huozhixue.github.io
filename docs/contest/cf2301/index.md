# Good Bye 2026
> <u>**[Good Bye 2026](https://codeforces.com/contest/2301)**</u>


## C. Learning Bitwise Operations

- 典型的贪心，从高到低枚举二进制位，如果可以使该位代价为 0，则固定下来
- 要使某位代价为 0，需要满足取的 k 个数在该位都为 1/0
- 要使固定的几位代价都为 0，需要 k 个数在这几位都相同
- 因此，用 mask 代表固定的位置集合，用哈希表将元素按这几位分组，判断最大的组是否>=k 即可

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

N = 20
def main():
    n,k = LII()
    A = LII()
    mask = 0
    for i in range(N-1,-1,-1):
        nxt = mask|1<<i
        ct = defaultdict(int)
        for a in A:
            ct[a&nxt] += 1
        if max(ct.values())>=k:
            mask = nxt
    print((1<<N)-1-mask)

for _ in range(II()):
    main()
```
421 ms

## D. Blackboards

- 实际操作后发现，连续取 A 的元素 `[a1,a2,...,ai]`，相当于直接拿最后一个 ai
- 再考虑 A 的块接一个 B 的块 `[a1,a2,...,ai,b1,b2,...,bj]`，相当于 `ai*2+bj`
- 再考虑多个块， 发现结果就等于 `2*sum(块尾元素)-最后一个数`
- 因此，遍历 A 的块数 i 和 B 的块数 j（满足 abs(i-j)<=1），贪心地取 A 的最大的 i 个数和 B 的最大的 j 个数，即可求解
- 注意 i=j 时，最后一个数选 min(ai,bj)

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

inf = 10**16
def main():
    n,m = LII()
    A = LII()
    B = LII()
    A.sort(reverse=True)
    B.sort(reverse=True)
    pa = [0]+list(accumulate(A))
    pb = [0]+list(accumulate(B))
    res = -inf
    for i in range(1,n+1):
        for j in [i-1,i,i+1]:
            if 1<=j<=m:
                s = 2*(pa[i]+pb[j])
                s -= A[i-1] if i>j else B[j-1] if j>i else min(A[i-1],B[j-1])
                res = max(res,s)
    print(res)

for _ in range(II()):
    main()
```
265 ms
## E. Mooclear War

- 显然最后都会变为 ma=max(A)，每秒相当于从 ma 往外扩散，让相邻的都加 1
- 这就类似于求最短路的过程，从 u 到 v 的代价是 `max(d[u]+1,ma-A[v])`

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

inf = 10**16
def main():
    n,m = LII()
    A = LII()                                       
    g = [[] for _ in range(n)]
    for _ in range(m):
        u,v = LSII()
        g[u].append(v)
        g[v].append(u)
    ma = max(A)
    B = [ma-a for a in A]   
    pq = []                      
    d = [inf]*n
    for u in range(n):
        if B[u]==0:
            heappush(pq,(0,u))
            d[u] = 0
    while pq:
        w,u = heappop(pq)
        if w>d[u]: 
            continue
        for v in g[u]:
            nw = max(B[v],w+1)
            if nw<d[v]:
                d[v] = nw
                heappush(pq,(nw,v))      
    print(max(d))

for _ in range(II()):
    main()
```
734 ms

## F. Prefix Pandemonium

- 先模拟选择值的过程
	- 看作有 n 个队列，每个队列至少有一个元素，且互不相同，初始有 P(m,n) 种方式
	- 接下来考虑最小的队尾
		- 要么这个队已经结束了，移除后重新考虑最小的队尾
		- 要么增加一个元素，且不能和其它队尾相等
	- 注意到队尾的最小值和最大值之差必然小于 m，因此，增加元素时，能选择的数量即是 `m-其它还剩下的队列个数`
- 令 f(i,j) 代表已经选了 i 个元素，还剩下 j 个队列时的方案数，即可递推
	- `f(i,j) = f(i,j+1)+f(i-1,j)*(m-j+1)`
- 还可以用滚动数组优化为一维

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

mod = 998244353
def main():
    n,k,m = LII()
    s = 1
    for i in range(n):
        s = s*(m-i)%mod
    f = [s]*(n+1)
    for _ in range(k-n):
        f[n] = f[n]*(m-n+1)%mod
        for i in range(n-1,0,-1):
            f[i] = f[i]*(m-i+1)+f[i+1]
            f[i] %= mod
    print(f[1])

for _ in range(II()):
    main()
```
93 ms