# 牛客周赛 Round 175
> <u>**[牛客周赛 Round 175](https://ac.nowcoder.com/acm/contest/145627)**</u>

## E. 小红的字典序构造

- 从后往前看
	- 若 A[i]=B[i]，这里只能选这个值，记为 ban，前一个值不能等于它
	- 若 A[i]=B[i]=ban，无解
	- 若 A[i]/B[i]=ban，这里只能选 B[i]/A[i]，记为 ban
	- 否则，不管前一个值取什么都有解，ban 不存在
- 然后从前往后构造
	- 若 A[i]=B[i]，只能选它，记为 ban
	- 否则，记较小值为 a，较大值为 b
		- 若 a!=ban，则选 a
		- 若 a=ban，则选 b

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
B = LII()
ban = -1
for i in range(n-1,-1,-1):
    if A[i]==B[i]==ban:
        exit(print(-1))
    if A[i]==ban:
        A[i] = B[i]
    if B[i]==ban:
        B[i] = A[i]
    ban = A[i] if A[i]==B[i] else -1
res = []
ban = -1
for i in range(n):
    a,b = sorted([A[i],B[i]])
    ban = a if a!=ban else b
    res.append(ban)
print(*res)
```
328 ms
## F. 小红的子串

- 显然重复操作没有意义，记 op{i}=1/0 代表操作了 s{i,i+1}
- 考虑区间 [l,r]，要让其中的 s[i] 都变为 1，必须满足
	- op{i-1}^op{i}^s[i] = 1
	- 即 op{i}=op{i-1}^s[i]^1 
	- 因此，只要确定了 op{l-1}，后面的 op{l,r} 都确定了
- 令 op[0]=0，递推出此时的所有 op{i}，那么对区间 [l,r]
	- 记 s=sum(op{l-1,r})
	- 若 l=1，l-1 不能操作，操作数即 s
	- 若 r=n，r 不能操作，若此时 op{r}=0，操作数即 s，否则操作数为 r-l+1-s
	- 其它情况，可以两种方案取优，即 min(s,r-l+1-s)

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
s = input()
p = [0]*(n+1)
for i,c in enumerate(s):
    p[i+1] = p[i]^int(c)^1
res = n
s = 0
for i in range(n+1):
    s += p[i]
    if i>k:
        s -= p[i-k-1]
    if i==k:
        res = min(res,s)
    elif i==n:
        res = min(res,k+1-s if p[i] else s)
    elif i>k:
        res = min(res,s,k+1-s)
print(res)
```
153 ms

