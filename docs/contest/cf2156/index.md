# Codeforces Round 1061 (Div. 2)
> <u>**[Codeforces Round 1061 (Div. 2)](https://codeforces.com/contest/2156)**</u>


## D. Find the Last Number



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

def ask(i,x):
    print('?',i+1,x,flush=1)
    return II()

def ans(x):
    print('!',x,flush=1)

def main():
    n = II()
    N = n.bit_length()
    x = 0
    A = list(range(n-1))
    for i in range(N):
        B = [ask(j,1<<i) for j in A]
        q,r = divmod(n,1<<(i+1))
        s = q+(r>=(x|1<<i))
        b = 0 if sum(B)==s else 1
        x |= b<<i
        A = [j for j,b2 in zip(A,B) if b2==b]
    ans(x)

for _ in range(II()):
    main()
```
562 ms