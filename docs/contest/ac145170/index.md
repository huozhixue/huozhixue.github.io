# 牛客小白月赛142
> <u>**[牛客小白月赛142](https://ac.nowcoder.com/acm/contest/145170)**</u>

##  [F   邻色换径](https://ac.nowcoder.com/acm/contest/145170/F)

- 交换同色没有意义，假设交换了 u 和 u 的异色邻居 v，考虑经过 u 的最长路径
	- 设 u 颜色 c
	- 交换后能和 u 连接的邻居必然是颜色 c^1，且不能是 v
	- 从中选两个能最长延伸的邻居，即是经过 u 的最长路径
	- 于是要求每个节点 v 以 v 为端点的最长路径
- 求每个节点为端点的最长路径，即是典型的换根 dp，这个过程中还能求出不交换时的最长路径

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

def main():
    n = II()
    s = input()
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
            if s[u]==s[v]:
                f[u] = max(f[u],1+f[v])
    res = 0
    up = [1]*n
    dp = f[:]
    for u in order:
        A = [f[v] for v in g[u] if s[v]==s[u]]
        a,b = nlargest(2,A+[0,0])
        res = max(res,a+b+1)
        for v in g[u]:
            if s[v]==s[u]:
                c = b if f[v]==a else a
                up[v] = max(2+c,1+up[u])
                dp[v] = max(dp[v],up[v])
    for u in range(n):
        A = [dp[v] for v in g[u] if s[v]!=s[u]]
        if fa[u]!=-1 and s[u]!=s[fa[u]]:
            A.append(dp[fa[u]])
        A.sort()
        if len(A)==2:
            res = max(res,A[-1]+1)
        if len(A)>2:
            res = max(res,A[-1]+A[-2]+1)
    print(res)

for _ in range(II()):
    main()
```
1116 ms
