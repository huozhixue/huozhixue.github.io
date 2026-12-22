# 2060：同源字符串检测（2803 分）
> <u>**[力扣第 265 场周赛第 4 题](https://leetcode.cn/problems/check-if-an-original-string-exists-given-two-encoded-strings/)**</u>

## 题目

<p>原字符串由小写字母组成，可以按下述步骤编码：</p>

<ul>
<li>任意将其 <strong>分割</strong> 为由若干 <strong>非空</strong> 子字符串组成的一个 <strong>序列</strong> 。</li>
<li>任意选择序列中的一些元素（也可能不选择），然后将这些元素替换为元素各自的长度（作为一个数字型的字符串）。</li>
<li>重新 <strong>顺次连接</strong> 序列，得到编码后的字符串。</li>
</ul>

<p>例如，编码 <code>"abcdefghijklmnop"</code> 的一种方法可以描述为：</p>

<ul>
<li>将原字符串分割得到一个序列：<code>["ab", "cdefghijklmn", "o", "p"]</code> 。</li>
<li>选出其中第二个和第三个元素并分别替换为它们自身的长度。序列变为 <code>["ab", "12", "1", "p"]</code> 。</li>
<li>重新顺次连接序列中的元素，得到编码后的字符串：<code>"ab121p"</code> 。</li>
</ul>

<p>给你两个编码后的字符串 <code>s1</code> 和 <code>s2</code> ，由小写英文字母和数字 <code>1-9</code> 组成。如果存在能够同时编码得到 <code>s1</code> 和 <code>s2</code> 原字符串，返回 <code>true</code> ；否则，返回 <code>false</code>。</p>

<p><strong>注意：</strong>生成的测试用例满足 <code>s1</code> 和 <code>s2</code> 中连续数字数不超过 <code>3</code> 。</p>



<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>s1 = "internationalization", s2 = "i18n"
<strong>输出：</strong>true
<strong>解释：</strong>"internationalization" 可以作为原字符串
- "internationalization"
-&gt; 分割：      ["internationalization"]
-&gt; 不替换任何元素
-&gt; 连接：      "internationalization"，得到 s1
- "internationalization"
-&gt; 分割：      ["i", "nternationalizatio", "n"]
-&gt; 替换：      ["i", "18",                 "n"]
-&gt; 连接：      "i18n"，得到 s2
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>s1 = "l123e", s2 = "44"
<strong>输出：</strong>true
<strong>解释：</strong>"leetcode" 可以作为原字符串
- "leetcode"
-&gt; 分割：       ["l", "e", "et", "cod", "e"]
-&gt; 替换：       ["l", "1", "2",  "3",   "e"]
-&gt; 连接：       "l123e"，得到 s1
- "leetcode"
-&gt; 分割：       ["leet", "code"]
-&gt; 替换：       ["4",    "4"]
-&gt; 连接：       "44"，得到 s2
</pre>

<p><strong>示例 3：</strong></p>

<pre><strong>输入：</strong>s1 = "a5b", s2 = "c5b"
<strong>输出：</strong>false
<strong>解释：</strong>不存在这样的原字符串
- 编码为 s1 的字符串必须以字母 'a' 开头
- 编码为 s2 的字符串必须以字母 'c' 开头
</pre>

<p><strong>示例 4：</strong></p>

<pre><strong>输入：</strong>s1 = "112s", s2 = "g841"
<strong>输出：</strong>true
<strong>解释：</strong>"gaaaaaaaaaaaas" 可以作为原字符串
- "gaaaaaaaaaaaas"
-&gt; 分割：       ["g", "aaaaaaaaaaaa", "s"]
-&gt; 替换：       ["1", "12",           "s"]
-&gt; 连接：       "112s"，得到 s1
- "gaaaaaaaaaaaas"
-&gt; 分割：       ["g", "aaaaaaaa", "aaaa", "s"]
-&gt; 替换：       ["g", "8",        "4",    "1"]
-&gt; 连接         "g841"，得到 s2
</pre>

<p><strong>示例 5：</strong></p>

<pre><strong>输入：</strong>s1 = "ab", s2 = "a2"
<strong>输出：</strong>false
<strong>解释：</strong>不存在这样的原字符串
- 编码为 s1 的字符串由两个字母组成
- 编码为 s2 的字符串由三个字母组成
</pre>



<p><strong>提示：</strong></p>

<ul>
<li><code>1 &lt;= s1.length, s2.length &lt;= 40</code></li>
<li><code>s1</code> 和 <code>s2</code> 仅由数字 <code>1-9</code> 和小写英文字母组成</li>
<li><code>s1</code> 和 <code>s2</code> 中连续数字数不超过 <code>3</code></li>
</ul>


**相似问题：**
- [0408：有效单词缩写](/leetcode/0408)
- [1662：检查两个字符串数组是否相等（1217 分）](/leetcode/1662)


## 分析

### #1
- 考虑怎么递归
	- 假如 s1[-1] 和 s2[-1] 都为字符
		- 如果相等，转为匹配 s1[:-1] 和 s2[:-1]
		- 如果不等，不匹配
	- 假如 s1[-1] 为数字，遍历 k 满足 s1[k:] 都为数字，转为匹配 s1[:k] 和 s2，且 s1 结尾多了 int(s1[k:] ) 个通配符
	- 同理，假如 s2[-1] 为数字，遍历 k 满足 s2[k:] 都为数字，转为匹配 s1 和 s2[:k]，且 s2 结尾多了 int(s2[k:] ) 个通配符
- 用 d 代表 s1 和 s2 结尾的通配符之差，d 为正代表 s1 结尾还有 d 个通配符，d 为负代表 s2 结尾还有 -d 个通配符
- 令 f(i,j) 为匹配 s1[i:] 和 s2[j:] 的合法 d 的集合，即可递推，最后判断 0 是否在 f(0,0) 中即可
	- 注意，当 s1[i] 为字符时，f(i+1,j) 集合中 d>=0 是不合法的，因为此时 s1 结尾多了字符而不是通配符，不符合定义
	- 同理，当 s2[i] 为字符时，f(i+1,j) 集合中 d<=0 是不合法的

```python []
class Solution:
    def possiblyEquals(self, s1: str, s2: str) -> bool:
        m,n = len(s1),len(s2)
        f = [[set() for _ in range(n+1)] for _ in range(m+1)]
        for i in range(m,-1,-1):
            for j in range(n,-1,-1):
                if i==m and j==n:
                    f[i][j].add(0)
                    continue
                if i<m:
                    if s1[i].isdigit():
                        k = i
                        x = 0
                        while k<m and s1[k].isdigit():
                            x = x*10+int(s1[k])
                            for v in f[k+1][j]:
                                f[i][j].add(v+x)
                            k += 1
                    else:
                        for v in f[i+1][j]:
                            if v<0:
                                f[i][j].add(v+1)
                if j<n:
                    if s2[j].isdigit():
                        x = 0
                        k = j
                        while k<n and s2[k].isdigit():
                            x = x*10+int(s2[k])
                            for v in f[i][k+1]:
                                f[i][j].add(v-x)
                            k += 1
                    else:
                        for v in f[i][j+1]:
                            if v>0:
                                f[i][j].add(v-1)
                if i<m and j<n and s1[i]==s2[j]:
                    if 0 in f[i+1][j+1]:
                        f[i][j].add(0)
        return 0 in f[0][0]
```
664 ms

### #2

- 注意连续数字不超过 3， d 的范围为 [-999,999]，那么将 d 统一加 1000 转为正数，这里的集合递推就可以用位运算优化了
- 用状态压缩 u 代表集合
	- u 的元素都加 x 即是 u << x
	- 只要 u 中<1000 的元素即是 u&((1<<1000)-1)
	- 只有 u 中>1000 的元素即是 u>>1001<<1001

## 解答

```python []
N = 1000
class Solution:
    def possiblyEquals(self, s1: str, s2: str) -> bool:
        n,m = len(s1),len(s2)
        f = [[0]*(m+1) for _ in range(n+1)]
        for i in range(n,-1,-1):
            for j in range(m,-1,-1):
                if i==n and j==m:
                    f[i][j] |= 1<<N
                    continue
                if i<n:
                    if s1[i].isdigit():
                        k = i
                        x = 0
                        while k<n and s1[k].isdigit():
                            x = x*10+int(s1[k])
                            f[i][j] |= f[k+1][j]<<x
                            k += 1
                    else:
                        f[i][j] |= (f[i+1][j]&((1<<N)-1))<<1
                if j<m:
                    if s2[j].isdigit():
                        x = 0
                        k = j
                        while k<m and s2[k].isdigit():
                            x = x*10+int(s2[k])
                            f[i][j] |= f[i][k+1]>>x
                            k += 1
                    else:
                        f[i][j] |= f[i][j+1]>>(N+1)<<N
                if i<n and j<m and s1[i]==s2[j] and f[i+1][j+1]&1<<N:
                    f[i][j] |= 1<<N
        return bool(f[0][0]&1<<N)
```
160 ms