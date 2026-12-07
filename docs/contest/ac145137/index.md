# 牛客周赛 Round 173


> <u>**[牛客周赛 Round 173](https://ac.nowcoder.com/acm/contest/145137)**</u>

## F. 小红的swap
### 预处理+bfs

- 典型的多源 bfs，麻烦的是预处理连通性
- 可以把 'a' 和 'b' 分别考虑，判断 01 矩阵的连通性即可
- 考虑从 1 个 1 开始，不断在边界处增加 1，即可递推出所有连通的矩阵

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

p3 = [1]*12
for i in range(1,12):
    p3[i] = p3[i-1] * 3
N = p3[-1]*3

nb = [[] for _ in range(12)]
for i in range(12):
    if i>=4: nb[i].append(i-4)
    if i<8: nb[i].append(i+4)
    if i%4: nb[i].append(i-1)
    if i%4<3: nb[i].append(i+1)
# 预处理所有连通的位置集合
f = [0]*(1<<12)
f[0] = 1
for i in range(12):
    f[1<<i] = 1
for u in range(1,1<<12) :
    if f[u]:
        for i in range(12):
            if u>>i&1:
                for j in nb[i]:
                    f[u|1<<j] = 1

def gen(u):
    A = []
    for _ in range(12):
        u,r = divmod(u,3)
        A.append(r)
    return A
# 多源 BFS
d = [-1]*N
dq = []
for u in range(N):
    mka,mkb = 0,0
    for i,x in enumerate(gen(u)):
        if x==1:
            mka |= 1<<i
        elif x==2:
            mkb |= 1<<i
    if f[mka] and f[mkb]:
        d[u] = 0
        dq.append(u)
for u in dq:
    A = gen(u)
    for i in range(12):
        for j in nb[i]:
            v = u+(A[j]-A[i])*(p3[i]-p3[j])
            if d[v]==-1:
                d[v] = d[u]+1
                dq.append(v)

def main():
    u = 0
    for i in range(3):
        for j,c in enumerate(input()):
            c = 0 if c=='*' else 1 if c=='a' else 2
            u += c*p3[i*4+j]
    print(d[u])

for _ in range(II()):
    main()
```
1314 ms


