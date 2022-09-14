# 創建New organization

[My organization](https://github.com/orgs/SWtest10527/dashboard)

## pytest 測試工具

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

## 在owner情況下開分支

<font color=blue>->為執行後結果</font>
```python
git branch  -> *main #目前在main分支
git checkout -b logFactorial #創建logFactorial分支並進入
git branch  -> *logFactorial main #目前在logFactorial分支
```

異動之後

```python
#factorial.py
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

pytest測試成功後

```python
#test_factorial.py
from factorial import *

def test_factorial():
    assert factorial(5) == 120

def test_logFactorial():
    assert factorial(5) == round(math.exp(logFactorial(5)))
```

```python
git add *.py
git commit -m "logGFactorial pass"
git checkout main  #切回main分支 (logFactorial分支下異動會消失)
git merge logFactorial  #合併logFactorial分支下異動
git push origin main  #回推上傳
```

## 在非owner的情況下

模擬他人要異動organization裡資料的情況

先開新資料夾clone下來

異動後

```python
git buanch  -> main
git checkout -b simplifyFactorial
git push origin simplifyFactorial
fit add *.py 
git commit -m "名字隨意"
git push origin simplifyFectorial
```

這個時候owner的github會出現「***simplifyFactorial*** had recent pushes less than a minute ago    <font color=green>Compare &pull request</font>」  按他

<font color=green>Create pull request</font>  再按他

<font color=green>Merge pull request</font>  還有他

<font color=green>Confirm merge</font>  合併完成

[Git工作流程](https://www.ruanyifeng.com/blog/2015/12/git-workflow.html)