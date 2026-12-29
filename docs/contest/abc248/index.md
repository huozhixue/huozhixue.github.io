# UNIQUE VISION Programming Contest 2022（AtCoder Beginner Contest 248）
> <u>**[UNIQUE VISION Programming Contest 2022（AtCoder Beginner Contest 248）](https://atcoder.jp/contests/abc248)**</u>


## Ex - Beautiful Subsequences

- 采用 cdq 分治，递归处理跨过左右部分的子数组
- 关键点在于 P 是排列，元素各不相同，因此 `max(P[l,r])-min(P[l,r])>=r-l`，所以 `max(P[l,r])-min(P[l,r])` 只能取到 k+1 个值，可以依次枚举 `kk∈[0,k]`
- 为了方便，保存左半部分为 L，右半部分为 R
- 当最小值处于 L 时，对应的 R 范围为 `[0,j)`，按最大值在哪分为两块
	- `[0,j2)`，最大值也处于左半部分，对每个 kk，对应的 r 确定，判断是否处于 `[0,j2)` 即可
	- `[j2,j)`，最大值处于右半部分，对每个 kk，对应的  R[r]-r 确定，因此维护一个哈希表保存 R[r]-r 的个数即可，注意随 j2 和 j 的变化更新哈希表
- 假如 k 较大，对应的有效 R[r]-r 是一个范围，改为维护有序集合即可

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
A = LII()
def cal(L,R):
    res = 0
    j,j2 = 0,0
    ma,mi = L[0],L[0]
    rma = [0]*len(R)
    ct = defaultdict(int)
    for i,a in enumerate(L):
        ma,mi = max(ma,a),min(mi,a)
        while j<len(R) and R[j]>mi:
            rma[j] = max(rma[j-1],R[j])
            ct[rma[j]-j] += 1
            j += 1
        while j2<j and R[j2]<ma:
            ct[rma[j2]-j2] -= 1
            j2 += 1
        for kk in range(k+1):
            key = mi+i+1+kk
            res += 0<=ma-key<j2
            res += ct[key]
    return res
        
def solve(l,r):
    if l==r:
        return 1
    mid = (l+r)//2
    L = [A[i] for i in range(mid,l-1,-1)]
    R = [A[i] for i in range(mid+1,r+1)]
    return cal(L,R)+cal(R,L)+solve(l,mid)+solve(mid+1,r)
print(solve(0,n-1))
# ma-mi=i+j+1+kk
```
500 ms


