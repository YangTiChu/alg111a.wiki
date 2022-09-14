創建New organization
[My organization](https://github.com/orgs/SWtest10527/dashboard)

pytest 測試工具

創建factorial.py和test_factorial.py

```python
# factorial.py
def factorial(n):
    r=1
    for i in range(1,n+1):
        r *= i
    return r

if __name__ == '__main__':
    print('factorial(10)=',factorial(10))
```

```python
#test_factorial
def test_factorial():
    assert factorial(5) == 120
```

利用pytest測試成功後上傳

```python
git add factorial.py test_factorial.py
git commit -m "add test_factorial.py"
git push origin main
```

在owner情況下開分支

<font color=blue>->為執行後結果</font>
```python
git branch  -> *main #目前在main分支
git checkout -b logFactorial #創建logFactorial分支並進入
git branch  -> *logFactorial main #目前在logFactorial分支
```

```python
import math

def factorial(n):
    r=1
    for i in range(1,n+1):
        r *= i
    return r

def logFactorial(n):
    r=0
    for i in range(1,n+1):
        r+=math.log(i)
    return r

if __name__ == '__main__':
    print('factorial(10)=',factorial(10))
    print('logFactorial(10)=',logFactorial(10))
    print('exp(logFactorial(10))=',math.exp(logFactorial(10)))
    assert round(math.exp(logFactorial(10)))==factorial(10)
```

```python
from factorial import *

def test_factorial():
    assert factorial(5) == 120

def test_logFactorial():
    assert factorial(5) == round(math.exp(logFactorial(5)))
```

[Git工作流程](https://www.ruanyifeng.com/blog/2015/12/git-workflow.html)