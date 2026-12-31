# Codeforces Round 1093 (Div. 1)
> <u>**[Codeforces Round 1093 (Div. 1)](https://codeforces.com/contest/2219)**</u>


## B2. Unique Values (Hard version)

- 先不考虑出现三次的元素 x，那么查询集合的结果必然和集合长度的奇偶一致
- 再考虑包含 x 的情况
	- 含有 1/2 个 x，奇偶性依然一致
	- 含有 3 个 x，奇偶性不一致
- 因此，二分出第一个下标 r 使得 `[0,r]` 包含 3 个 x，r 即是最后一个 x 的下标
- 同理，二分出第一个下标 r2 使得 `[0,r2] U [r]` 包含 3 个 x，r2 即是 x 的第二个下标。同理可得 x 的第一个下标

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

def ans(x,y,z):
    print('!',x+1,y+1,z+1,flush=1)

def main():
    def find(l,r,B):
        res = r
        while l<=r:
            mid = (l+r)//2
            A = list(range(0,mid+1))+B
            if ask(A)&1!=len(A)&1:
                res = mid
                r = mid-1
            else:
                l = mid+1
        return res

    n = II()*2+1
    p3 = find(2,n-1,[])
    p2 = find(1,p3-1,[p3])
    p1 = find(0,p2-1,[p2,p3])
    ans(p1,p2,p3)

for _ in range(II()):
    main()
```
265 ms
