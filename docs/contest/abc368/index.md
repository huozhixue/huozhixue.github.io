# Hitachi Vantara Programming Contest 2024（AtCoder Beginner Contest 368）
> <u>**[Hitachi Vantara Programming Contest 2024（AtCoder Beginner Contest 368）](https://atcoder.jp/contests/abc368)**</u>


## G - Add and Multiply Queries

- 题目保证查询最大值不超过 10^18，因此 B[l+1,r] 中大于 1 的个数不会超过 60 个
- 因此，遍历大于 1 的 B[i]，在这里比较 +A[i] 和 * B[i] 哪种更大，其它地方都累加 A[i]
- A 需要维护区间和，B 需要找第一个大于 1 的位置，分别用两个线段树即可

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

class Seg:
    def __init__(self,op,e,v):      # v 是长度 n 或数组 A
        self.op = op                # op 需满足结合律
        self.e = e                  # e 需为单位元，满足 op(e,x)=op(x,e)=x
        v = [e]*v if isinstance(v,int) else v    
        self.n = len(v)
        self.L = (self.n-1) .bit_length()
        self.N = 1<<self.L        
        self.t = [e for _ in range(self.N*2)]
        for i in range(self.n):
            self.t[self.N+i] = v[i]
        for i in range(self.N-1,0,-1):
            self._pull(i)

    def _pull(self,i):
        self.t[i] = self.op(self.t[i*2],self.t[i*2+1])

    def set(self,i,x):
        i += self.N
        self.t[i] = x
        for _ in range(self.L):
            i >>= 1
            self._pull(i)

    def get(self,i):
        return self.t[i+self.N]
    
    def prod(self,l,r):             # 闭区间 [l,r] 的信息
        l,r = l+self.N,r+self.N+1
        ls,rs = self.e,self.e
        while l<r:  
            if l&1: ls = self.op(ls,self.t[l]); l += 1
            if r&1: rs = self.op(self.t[r^1],rs)  
            l,r = l>>1,r>>1  
        return self.op(ls,rs)
    
    def find_first(self,l,f):       # 返回第一个 r 使 f(prod(l,r)) 为 True，要求 f 单调
        i = l+self.N
        ls = self.e
        while True:
            while not i&1:
                i >>= 1
            tmp = self.op(ls,self.t[i])
            if f(tmp):
                while i<self.N:
                    i <<= 1
                    tmp2 = self.op(ls,self.t[i])
                    if not f(tmp2):
                        ls = tmp2
                        i += 1
                return i-self.N
            if i&(i+1)==0:
                return self.n
            ls = tmp
            i += 1

n = II()
A = LII()
B = LII()
seg1 = Seg(int.__add__,0,A)
seg2 = Seg(max,0,B)
for _ in range(II()):
    p = LII()
    if p[0]==3:
        l,r = p[1]-1,p[2]-1
        v = 0
        i = l
        while True:
            j = seg2.find_first(i,lambda x:x>1)
            if j>r:
                v += seg1.prod(i,r)
                break
            v += seg1.prod(i,j-1)
            v = max(v+seg1.get(j),v*seg2.get(j))
            i = j+1
        print(v)
    else:
        i,x = p[1]-1,p[2]
        (seg1 if p[0]==1 else seg2).set(i,x)
```
1330 ms


