# Codeforces Round 746 (Div. 2)
> <u>**[Codeforces Round 746 (Div. 2)](https://codeforces.com/contest/1592)**</u>


## D. Hemose in ICPC ?

- 即是找最大的边，考虑对边集合进行二分
- 为了方便，先预处理点的 dfs 序数组，再二分数组即可找到最大的边的端点 u
- 取 u 和  fa[u] 即是最大边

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

def ask(A):
    print('?',len(A),*[a+1 for a in A],flush=1)
    return II()

def ans(a,b):
    print('!',a+1,b+1,flush=1)

n = II()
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
ma = ask(order)
x = n-1
l,r = 1,n-1
while l<=r:
    mid = (l+r)//2
    if ask(order[:mid+1])==ma:
        x = mid
        r = mid-1
    else:
        l = mid+1
u = order[x]
ans(u,fa[u])
```
125 ms

## E. Bored Bakry

- 位运算的题一般先考虑能否按位遍历
- 假设子数组 `A[l,r]` 是在第 i 位满足 `A[l]&A[l+1]&...A[r]>A[l]^A[l+1]^...A[r]`
	- 那么 `A[l,r]` 的第 i 位必然都是 1，且长度为偶数
	- 同时，i 位以前要满足 `A[l,r]` 的异或为 0
	- 统一一下，即是在连续 1 的区间中，找前 i 位的异或为 0 的子数组
	- 可以通过维护前缀异或的哈希表快速找到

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
A = LII()
N = max(A).bit_length()
res = 0
for i in range(N):
    mp = {0:-1}
    s = 0
    for j,a in enumerate(A):
        a >>= i
        s ^= a
        if not a&1:
            mp = {}
        if s in mp:
            res = max(res,j-mp[s])
        else:
            mp[s] = j
print(res)
```
1234 ms