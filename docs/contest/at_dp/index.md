# Educational DP Contest
> <u>**[Educational DP Contest](https://atcoder.jp/contests/dp)**</u>


## V - Subtree

- 典型的换根 dp
- 注意本题的模数 M 不一定是质数，所以不能用逆元
	- 考虑维护 u 的子树的前缀积和后缀积，达到除法的效果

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

n,M = LII()
g = [[] for _ in range(n)]
for _ in range(n-1):
    u,v = LSII()
    g[u].append(v)
    g[v].append(u)
order = []
fa = [-1]*n
sk = [0]
while sk:
    u = sk.pop()
    order.append(u)
    g[u] = [v for v in g[u] if v!=fa[u]]
    for v in g[u]:
        fa[v] = u
        sk.append(v)
f = [1]*n
for u in order[::-1]:
    for v in g[u]:
        f[u] *= 1+f[v]
        f[u] %= M
dp = f[:]
up = [0]*n
for u in order:
    A = [1+f[v] for v in g[u]]
    m = len(A)
    L,R = [1]*(m+1),[1]*(m+1)
    for i in range(m):
        L[i+1] = L[i]*A[i]%M
    for i in range(m-1,-1,-1):
        R[i] = R[i+1]*A[i]%M
    for i,v in enumerate(g[u]):
        up[v] = L[i]*R[i+1]*(up[u]+1)%M
        dp[v] = (up[v]+1)*f[v]%M
print(*dp,sep='\n')
```
313 ms
