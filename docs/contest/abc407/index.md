# AtCoder Beginner Contest 407
> <u>**[AtCoder Beginner Contest 407](https://atcoder.jp/contests/abc407)**</u>


## F - Sums of Sliding Window Maximum

- 容易用单调栈找到每个 A[i] 的影响范围 (l,r)，令 a=i-l，b=r-i
	- 假如 a>b，交换 a、b，那么
	- 长度为 1~a 的子数组，分别有 1~a 个
	- 长度为 a~b 的子数组，分别有 a 个
	- 长度为 b~a+b-1 的子数组，分别有 a~1 个
- 这种区间加等差数列的，可以用两个差分数组维护，最后合并统计即可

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

inf = 10**8
n = II()
A = LII()

def upd(x,a,b):
    a,b = sorted([a,b])
    fk[1] += x
    fk[a] -= x
    fb[a] += a*x
    fb[b] -= a*x
    fk[b] -= x
    fk[a+b] += x
    fb[b] += (a+b)*x
    fb[a+b] -= (a+b)*x

fk = [0]*(n+2)
fb = [0]*(n+2)
sk = []
for i,x in enumerate(A+[inf]):
    while sk and A[sk[-1]]<=x:
        j = sk.pop()
        l = sk[-1] if sk else -1
        upd(A[j],j-l,i-j)
    sk.append(i)
for i in range(1,n+1):
    fk[i] += fk[i-1]
    fb[i] += fb[i-1]
for i in range(1,n+1):
    print(i*fk[i]+fb[i])
```
242 ms


