# 模組化

紅黑樹 red-black tree 
(2^n-1)能排滿，穩定且有效率

---

while迴圈跑得比較長
for迴圈跑得比較短

---

函數
要用數學描述物件導向須將物件狀態外部化  (才能用數學描述)
例 inc(x) -> inc(state) state=x

(´･ω･`)? 回去查傻子

D:\Algorithm\alg\00c-modularize\04-inherit\inherit.py

[__init__和self](https://pixnashpython.pixnet.net/blog/post/28850806-%E3%80%90python%E5%9F%BA%E7%A4%8E%E3%80%91%E4%BB%80%E9%BA%BC%E6%98%AFself%3F%E4%BB%80%E9%BA%BC%E6%98%AF__init__%3F%EF%BC%9A%E7%9C%8B%E5%AE%8C)

[super()](https://www.runoob.com/python/python-func-super.html)

---

[設計模式](https://zh.m.wikipedia.org/zh-tw/%E8%AE%BE%E8%AE%A1%E6%A8%A1%E5%BC%8F_(%E8%AE%A1%E7%AE%97%E6%9C%BA))

---

查表法
能大大增進效率

---

用遞迴寫Cn取k C(n,k)

用查表法寫Cn取k C(n,k)

n!用log

```
import math
def logFactorial(n):
    r=0
    for i in range(1,n+1):
        r+=math.log(1)
    return r

def factorial(n):
    logf=logFactorial(n)
    return int(math.exp(logf))

def factorial(n):
    p = 1
    for i in range(n):
        p = p * (i+1)
    return p

print(factorial(10))


```


