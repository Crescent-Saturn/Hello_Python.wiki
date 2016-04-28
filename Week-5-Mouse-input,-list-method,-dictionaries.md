###Mouse input
***
Definition:  
```python
def click(pos): 
frame = simplegui.create_frame("Mouse selection", WIDTH, HEIGHT)  
frame.set_mouseclick_handler(click)
```
###List
***
Python内置的一种数据类型—列表。
```python
a=[9,8,7,6,5,4]  
a[0]==9, a[-1]==4  #每个列表的位置元素从0开始，最后一个索引是-1
a[-2] == 5, a[-3] == 6        #同理倒数第2个，第3个。。。
```
添加元素到末尾，用`append()`:
```python
a.append(2) => a == [9,8,7,6,5,4,2]
```
插入元素到指定位置，用`insert(ind,cont)`
```python
a.insert(1,1) 
=> a == [9,1,8,7,6,5,4,2]
```
删除末尾的元素，用`pop()`:
```python
a.pop()
=> a == [9,1,8,7,6,5,4]
```
列表中的复制与参考：
```python
b=a # 复制
c=list(a)  #参考
a[1]=3
=> b[1]==3, c[1]==1  # a 改变了 b 也会跟着变，而 c 不会
```

###Dictionaries
字典及定义（相当于函数的映射）
***
```python
Dict = {`a`:1,`b`:2,`c`:3} # a, b, c 为keys, 而1，2，3为对应值
```
调用方法为：  
`Dict['a'] == 1`
同样也可以用`pop(key)`删除

dictionaries与list的区别：  
dict:  
    1. 查找和插入的速度极快，不会随着key的增加而变慢；  
    2. 需要占用大量的内存，内存浪费多。  
list:  
    1. 查找和插入的时间随着元素的增加而增加；  
    2. 占用空间小，浪费内存很少。

**注意**： dict的key是**不可变对象**

###Iteration
常用for..in循环，依次把list中每个元素迭代出来
***
```python
for n in range(100)
=> n == 1,2,..100 
```