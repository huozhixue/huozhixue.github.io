# Educational DP Contest
> <u>**[Educational DP Contest](https://atcoder.jp/contests/dp)**</u>


#### V - Subtree

- 典型的换根 dp
- 注意本题的模数 M 不一定是质数，所以不能用逆元
	- 考虑维护 u 的子树的前缀积和后缀积，达到除法的效果

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]

n,M = LII()
g = [[] for _ in range(n)]
for _ in range(n-1):
    u,v = LSII()
    g[u].append(v)
    g[v].append(u)
order = []
fa = [-1]*n
sk = [0]
while sk:
    u = sk.pop()
    order.append(u)
    g[u] = [v for v in g[u] if v!=fa[u]]
    for v in g[u]:
        fa[v] = u
        sk.append(v)
f = [1]*n
for u in order[::-1]:
    for v in g[u]:
        f[u] *= 1+f[v]
        f[u] %= M
dp = f[:]
up = [0]*n
for u in order:
    A = [1+f[v] for v in g[u]]
    m = len(A)
    L,R = [1]*(m+1),[1]*(m+1)
    for i in range(m):
        L[i+1] = L[i]*A[i]%M
    for i in range(m-1,-1,-1):
        R[i] = R[i+1]*A[i]%M
    for i,v in enumerate(g[u]):
        up[v] = L[i]*R[i+1]*(up[u]+1)%M
        dp[v] = (up[v]+1)*f[v]%M
print(*dp,sep='\n')
```
313 ms

#### W - Intervals

- 遍历位置 i，只考虑 [0,i] 之间的区间，维护 f[j] 代表最后一个 1 在 j 时的最大分数
	- 遍历到位置 i 时，先不考虑新加入的区间，f[i] 即是 max(f[:i])
	- 再考虑新加入的区间 [l,r,a]，只对 f[l:r+1] 有影响，区间都加 a
- 因此，需要处理 区间加、区间最大值，用线段树即可

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))

class Seg:
    def __init__(self,op,e,v,comp,id):     # v 是长度 n 或数组 A
        self.op = op                       # op 需满足结合律
        self.e = e                         # e 需为单位元，满足 op(e,x)=op(x,e)=x
        v = [e]*v if isinstance(v,int) else v
        self.comp = comp                   # comp 将操作 f 应用到 t 和 lz 上
        self.id = id                       # id 为懒标记的单位元
        self.n = len(v)
        self.L = (self.n-1).bit_length()
        self.N = 1<<self.L
        self.t = [e for _ in range(self.N*2)]
        self.lz = [id for _ in range(self.N*2)]
        for i in range(self.n):  self.t[self.N+i] = v[i]
        for i in range(self.N-1,0,-1):   self._pull(i)

    def _pull(self,i):
        self.t[i] = self.op(self.t[i*2],self.t[i*2+1])

    def _apply_node(self,i,f):    
        self.t[i],self.lz[i] = self.comp(self.t[i],self.lz[i],f)        

    def _push(self,i):
        if self.lz[i]!=self.id:
            self._apply_node(i*2,self.lz[i])
            self._apply_node(i*2+1,self.lz[i])
            self.lz[i] = self.id

    def set(self,i,x):
        i += self.N
        for j in range(self.L,0,-1):  
            self._push(i>>j)  
        self.t[i] = x
        for _ in range(self.L):
            i >>= 1
            self._pull(i)

    def get(self,i):
        i += self.N
        for j in range(self.L,0,-1):
            self._push(i>>j)
        return self.t[i]    
       
    def apply(self,l,r,f):                  # 闭区间 [l,r]
        l,r = l+self.N,r+self.N+1
        for j in range(self.L,0,-1):  
            if l>>j<<j!=l:  self._push(l>>j)
            if r>>j<<j!=r:  self._push((r-1)>>j) 
        a,b = l,r
        while a<b:  
            if a&1: self._apply_node(a,f); a += 1
            if b&1: self._apply_node(b^1,f)  
            a,b = a>>1,b>>1  
        for j in range(1,self.L+1):
            if l>>j<<j!=l:  self._pull(l>>j)
            if r>>j<<j!=r:  self._pull((r-1)>>j)
   
    def prod(self,l,r):                     # 闭区间 [l,r]
        l,r = l+self.N,r+self.N+1
        for j in range(self.L,0,-1):  
            if l>>j<<j!=l:  self._push(l>>j)
            if r>>j<<j!=r:  self._push((r-1)>>j) 
        ls,rs = self.e,self.e
        while l<r:  
            if l&1: ls = self.op(ls,self.t[l]); l += 1
            if r&1: rs = self.op(self.t[r^1],rs)
            l,r = l>>1,r>>1  
        return self.op(ls,rs)
         
n,m = LII()
g = [[] for _ in range(n+1)]
for _ in range(m):
    l,r,a = LII()
    g[r-1].append((l-1,a))
seg = Seg(max,0,n,lambda t,lz,f:(t+f,lz+f),0)
for r in range(n):
    seg.set(r,seg.t[1])
    for l,a in g[r]:
        seg.apply(l,r,a)
print(max(0,seg.t[1]))
```
510 ms


#### X - Tower

- 典型的贪心
	- 考虑一种摆法，i 在 j 上方，什么条件下可以交换
	- 解不等式可知 wi+si>=wj+sj 时可以交换
	- 因此可以只考虑 wi+si 递增的摆法
- 维护 f[w] 代表上方总重量<=w 时的最大价值，即可递推

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))

n = II()
A = [LII() for _ in range(n)]
ids = sorted(range(n),key=lambda i:A[i][0]+A[i][1])
N = max(p[1] for p in A)+1
f = [0]*N
res = 0
for id in ids:
    w,s,v = A[id]
    for i in range(s,-1,-1):
        res = max(res,f[i]+v)
        if i+w<N:
            f[i+w] = max(f[i+w],f[i]+v)
print(res)
```
125 ms

#### Y - Grid 2

- 令 f[i] 代表到达第 i 个障碍 (ri,ci) 的无障碍路径数，可以用容斥递推
	- 先计算所有的路径数，由组合可知为 C(ri-1+ci-1,ri-1)
	- 再减去经过障碍的路径数，可以按经过的第一个障碍分类
	- 设经过的第一个障碍是 j，该类路径数即为 f[j] * C(ri-rj+ci-cj,ri-rj)
- 因此把障碍按 r 排序，再递推计算即可

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))

mod = 10**9+7
N = 2*10**5+1
fac, inv = [1]*N, [1]*N
for i in range(1,N):
    fac[i] = fac[i-1]*i%mod
inv[-1] = pow(fac[-1],-1,mod)
for i in range(N-2,0,-1):
    inv[i] = inv[i+1]*(i+1)%mod

def comb(m,n):
    return fac[m]*inv[n]%mod*inv[m-n]%mod if m>=n>=0 else 0

m,n,k = LII()
A = [LII() for _ in range(k)]+[[m,n]]
A.sort()
f = [0]*(k+1)
for i,(r,c) in enumerate(A):
    f[i] = comb(r-1+c-1,r-1)
    for j in range(i):
        r2,c2 = A[j]
        f[i] -= f[j]*comb(r-r2+c-c2,r-r2)
        f[i] %= mod
print(f[-1])
```
165 ms

#### Z - Frog 3

##### 凸包优化
- 典型的斜率优化问题
- 由于插入的斜率单调减，查询的 x 单调增，所以可以用简单的队列形式

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]

class MonotoneCHT:                  # mod=min/max: 插入斜率 m 单调减/增，查询 x 单调递增
    __slots__ = ("dq","head","sign")
    def __init__(self,mode="min"):
        self.dq = []
        self.head = 0
        self.sign = 1 if mode=="min" else -1

    @staticmethod
    def _val(line,x):
        return line[0]*x+line[1]

    @staticmethod
    def _bad(l1,l2,l3):
        return (l3[1]-l1[1])*(l1[0]-l2[0])<=(l2[1]-l1[1])*(l1[0]-l3[0])

    def add(self,m,b):
        m *= self.sign; b *= self.sign          # max 模式取反后当作 min 做
        line = (m, b)
        while len(self.dq)-self.head>=2 and self._bad(self.dq[-2],self.dq[-1],line):
            self.dq.pop()
        self.dq.append(line)

    def query(self,x):
        dq = self.dq
        while len(dq)-self.head>=2 and self._val(dq[self.head],x)>=self._val(dq[self.head+1],x):
            self.head += 1
        return self.sign*self._val(dq[self.head],x)

n,c = LII()
A = LII()
f = [0]*n
cht = MonotoneCHT()
cht.add(-2*A[0],A[0]*A[0])
for i in range(1,n):
    f[i] = cht.query(A[i])+A[i]*A[i]+c
    cht.add(-2*A[i],f[i]+A[i]*A[i])
print(f[-1])
```
151 ms

##### 四边形不等式优化

- 区间代价函数 w 满足四边形不等式，所以也可以用 larsch 优化

```python []
import sys
input = lambda: sys.stdin.readline().rstrip()
def II(base=10): return int(input(),base)
def LII(): return list(map(int,input().split()))
def LSII(): return [int(x)-1 for x in input().split()]

def larsch(w,f,mode="min"):        # f[i]=min{0<=j<i}w(j,i)
    if mode=="max":
        larsch(lambda j,i:-w(j,i),f)
        f[:] = [-x for x in f]
        return 
    n = len(f)
    opt = [-1]*n
    opt[0] = 0
    if n<=1:
        return 
    
    def upd(j,i):
        v = w(j,i)
        if opt[i]==-1 or v<f[i]:
            opt[i] = j
            f[i] = v

    def solve(l,r):
        if l>=r:
            return
        mid = (l+r+1)>>1
        lim = opt[r] if opt[r]<mid else mid-1
        for j in range(opt[l],lim+1):
            upd(j,mid)
        if mid<r:
            solve(l,mid)
        for j in range(l,mid):
            upd(j,r)
        if l<mid:
            solve(mid,r)

    upd(0,n-1)
    solve(0,n-1)

n,c = LII()
A = LII()
f = [0]*n
larsch(lambda j,i:f[j]+(A[j]-A[i])*(A[j]-A[i])+c,f)
print(f[-1])
```
230 ms