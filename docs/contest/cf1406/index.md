# Codeforces Round 670 (Div. 2)
> <u>**[Codeforces Round 670 (Div. 2)](https://codeforces.com/contest/1406)**</u>


## E. Deleting Numbers

- 1e5 以内的质数有 9592 个，考虑从质数入手
- 对于较小的质数 a，可以先操作 B a，在依次操作 A a,A a^2, A,a^3 ，得到 x 包含 a 的幂数
- 对于较大的质数 a>isqrt(n)，x 最多有一个这样的质数因数，考虑分块
	- 先 A 1 得到还剩下的数
	- 每一批 100 个质数操作 B，记录应该删除的数
	- 再 A 1 得到还剩下的数，若少删了，说明要找的质数在这批 100 个中
	- 对这一批依次操作 A，即可找到该因数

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

def ask1(a):
    print('A',a,flush=1)
    return II()

def ask2(a):
    print('B',a,flush=1)
    return II()

def ans(a):
    print('C',a,flush=1)

n = II()
f = [1]*(n+1)
A,B = [],[]
for i in range(2,n+1):
    if f[i]:
        for j in range(i*i,n+1,i):
            f[j] = 0
        (A if i*i<=n else B).append(i)
x = 1
for a in A:
    ask2(a)
    b = a
    while x*b<=n and ask2(b):
        b *= a
    x *= b//a
s = ask1(1)
l = 0
for i,b in enumerate(B):
    s -= ask2(b)
    if (i+1)%100==0 or i+1==len(B):
        if ask1(1)!=s:
            for j in range(l,i+1):
                if ask2(B[j]):
                    x *= B[j]
                    exit(ans(x))
        l = i+1
ans(x)
```
218 ms