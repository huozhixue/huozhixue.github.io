# Codeforces Round 1117 (Div. 2)
> <u>**|[Codeforces Round 1117 (Div. 2)](https://codeforces.com/contest/2257)|
> |---|**</u>


## D. Bermuda Rectangle

- 所有矩形组成阶梯状图形，设 A 为 s 的因子有序集合，则每个阶梯的底为 `A[i-1]~A[i]`，高为 `s//A[i]`
- 对于一组 x,y，先找到 x 对应的阶梯 i
	- 如果 i 的高>=y，则 `x*y`  全部被包含，返回即可
	- 否则，找到第一个高 <y 的阶梯 j，图形分为三部分
		- `[0,j-1]` ，高都为 y，面积为 `A[j-1]*y`
		- `[j,i-1]`，完整阶梯，预处理阶梯面积的前缀和，即可快速得到
		- i，底为 `A[i-1]~x`，面积 `s//A[i]*(x-A[i-1])`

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
from math import isqrt
  
def main():
    s,q = LII()
    A = []
    for x in range(1,isqrt(s)+1):
        if s%x==0:
            for y in {x,s//x}:
                A.append(y)
    A.sort()
    p = [0,s]
    for a,b in pairwise(A):
        p.append(p[-1]+s//b*(b-a))

    def cal(x,y):
        i = bisect_left(A,x)
        if s//A[i]>=y:
            return x*y
        j = bisect_left(A,True,key=lambda a:s//a<y)
        res = A[j-1]*y+p[i]-p[j]+s//A[i]*(x-A[i-1])
        return res
  
    for _ in range(q):
        x,y = LII()
        print(cal(x,y))
  
for _ in range(II()):
    main()
```
562 ms
