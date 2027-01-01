# AtCoder Beginner Contest 446
> <u>**[AtCoder Beginner Contest 446](https://atcoder.jp/contests/abc446)**</u>


## F - Reachable Set 2

- 遍历 k 从 1 到 N，考虑分别维护 `vis2=从 1 只通过 1~k 之间的边能到达的连通块集合` 和 `vis1=vis2连通块+该连通块的邻居集合`
- 遍历到 k 时，如果 k 在 vis1 中
	-  k 属于连通块，将 k 添加到 vis2 中，
	- 进行 bfs 遍历，扩充连通块，并同时扩充 vis1
	- 如果连通块大小为 k，即代表有效，vis1 中多出的邻居即是要删除的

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
    u,v = LSII()
    g[u].append(v)
res = [-1]*n
vis1 = {0}
vis2 = {0}
for u in range(n):
    if u in vis1:
        sk = [u]
        vis2.add(u)
        for x in sk:
            for y in g[x]:
                vis1.add(y)
                if y<u and y not in vis2:
                    vis2.add(y)
                    sk.append(y)
    if len(vis2)==u+1:
        res[u] = len(vis1)-len(vis2)
print(*res,sep='\n')
```
552 ms

