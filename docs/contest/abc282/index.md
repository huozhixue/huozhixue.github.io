# HHKB Programming Contest 2022 Winter(AtCoder Beginner Contest 282)
> <u>**[HHKB Programming Contest 2022 Winter(AtCoder Beginner Contest 282)](https://atcoder.jp/contests/abc282)**</u>


## Ex - Min + Sum

- 采用 cdq 分治，递归处理跨过左右部分的子数组
- 当最小值处于左半部分时，固定最小值和左半的 B 和，可以二分查找满足条件的右端点
- 同理，遍历右半部分，可以二分查找满足条件的左端点数量
- 为了避免重复统计，值相同时，认为左半的更小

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

n,s = LII()
A = LII()
B = LII()
def solve(l,r):
    if l==r:
        return int(A[l]+B[l]<=s)
    mid = (l+r)//2
    res = 0
    m = r-mid
    P = [B[mid+1]]
    for i in range(mid+2,r+1):
        P.append(P[-1]+B[i])
    mi = A[mid]
    t,j = 0,0
    for i in range(mid,l-1,-1):
        t += B[i]
        mi = min(mi,A[i])
        while j<m and A[mid+1+j]>=mi:
            j += 1
        res += min(j,bisect_right(P,s-t-mi))
    m = mid-l+1
    P = [B[mid]]
    for i in range(mid-1,l-1,-1):
        P.append(P[-1]+B[i])
    mi = A[mid+1]
    t,j = 0,0
    for i in range(mid+1,r+1):
        t += B[i]
        mi = min(mi,A[i])
        while j<m and A[mid-j]>mi:
            j += 1
        res += min(j,bisect_right(P,s-t-mi))
    return res+solve(l,mid)+solve(mid+1,r)
print(solve(0,n-1))
```
755 ms


