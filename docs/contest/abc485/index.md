# AtCoder Beginner Contest 485
> <u>**[AtCoder Beginner Contest 485](https://atcoder.jp/contests/abc485)**</u>


## [E - Colorful Route](https://atcoder.jp/contests/abc485/tasks/abc485_e)

- 暴力遍历就是对 (节点u,上条边颜色c) 进行遍历
- 关键点是对于节点 u，只有使 (u,c) 最短的两种颜色有意义，因为只要有两种颜色，后面的路径无论怎样都有选择
- 因此，遍历时维护 u 的颜色集合，只考虑前两种即可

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

n,m = LII()
g = [[] for _ in range(n)]
for _ in range(m):
    u,v,c = LSII()
    g[u].append((v,c))
C = [[] for _ in range(n)]
C[0].append(-1)
sk = [(0,-1,0)]
for u,c,w in sk:
    if u==n-1:
        print(w)
        exit()
    for v,c2 in g[u]:
        if c2==c:
            continue
        if not C[v] or (len(C[v])==1 and c2!=C[v][0]):
            C[v].append(c2)
            sk.append((v,c2,w+1))
print(-1)
```
463 ms

