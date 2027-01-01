# Codeforces Round 1135 (Div. 2)
> <u>**[Codeforces Round 1135 (Div. 2)](https://codeforces.com/contest/2285)**</u>


## E. Seek the Truth

- 先令 S={0}，再添加 x=0，设 `N=(1<<n)-1`
	- 若返回 1，说明 f(x)=0，k=1
		- 再添加 x=N，S 变为 {0,c}，二分查询即可得到 c
	- 否则，S 变为 {0,c}，二分查询即可得到 c
		- 若 c<N，再添加 x=N，查询 S 中是否有N，即得到 k
		- 若 c=N，再添加 x=1，看 S 是否变大，即得到 k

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

def init(a):
    print(a,flush=1)

def add(x):
    print('I',x,flush=1)
    return II()

def ask(y):
    print('Q',y,flush=1)
    return II()

def ans(k,c):
    print('A',k,c,flush=1)

def main():
    def find():
        res = 0
        for i in range(n-1,-1,-1):
            if ask(res|1<<i):
                res |= 1<<i
        return res
    
    n = II()
    N = (1<<n)-1
    init(0)
    i = add(0)
    if i==1:
        add(N)
        ans(1,find())
        return
    c = find()
    if c==N:
        k = 2 if add(1)==i else 3
        ans(k,c)
        return
    add(N)
    k = 2 if ask(N) else 3
    ans(k,c)

for _ in range(II()):
    main()
```
1171 ms
