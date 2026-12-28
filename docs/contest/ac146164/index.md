# 牛客周赛 Round 176
> <u>**[牛客周赛 Round 176](https://ac.nowcoder.com/acm/contest/146164)**</u>

## F. qc的单词

- 先把字符串都保存在 trie 树中，并标记结尾处节点
- 每个操作等价于在树上移动，要求标记节点只经过一次
	- 如果非叶子节点 u 有标记，那么 u 往下移动后不能返回，因此
		- 若 u 有>=2 个子节点，无解
		- 否则，移动的终点必然在 u 子树中
	- 如果有多个这样的节点 u，它们必须在同一条链上，移动终点必须在链尾子树中
	- 如果没有这样的节点，任意一个叶子节点都可以作为终点
- 假设移动终点的 v 深度为 d，只有 v 到根的链上的边经过一次，其它边都经过两次，因此操作数为 2 * 总边数-d
- 要使操作数最少，即是找有效的最深的 v
	- 设 A 代表有标记的非叶子节点集合，有效的 v 必须满足 A 中都是 v 的祖先
	- 因此，遍历节点，维护节点到根的 A 元素个数，判断是否等于 len(A) 即可
	- 如果没有有效的 v，无解，否则取最深的即可 

```python []
import sys
from collections import *
from itertools import *
from heapq import *
from bisect import *
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]
fmin = lambda x,y: x if x<y else y
fmax = lambda x,y: x if x>y else y

n = II()
t = [{}]
E = [0]
for _ in range(n):
    u = 0
    for c in input():
        if c not in t[u]:
            t[u][c] = len(t)
            t.append({})
            E.append(0)
        u = t[u][c]
    E[u] = 1
N = len(t)
D = [0]*N
f = [0]*N
s = 0
for u in range(N):                
    if E[u] and len(t[u])>1:
        exit(print(-1))
    if E[u] and t[u]:
        f[u] += 1
        s += 1
    for c in t[u]:
        v = t[u][c]
        D[v] = D[u]+1
        f[v] += f[u]
res = [D[u] for u in range(N) if not t[u] and f[u]==s]
if not res:
    exit(print(-1))
print(2*(N-1)-max(res))
```
437 ms

