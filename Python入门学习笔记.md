# 以下是学习python的一些笔记

# 笔记来自于慕课网：Python入门（廖雪峰）

#-*-coding:utf-8-*-
#2-3 第一个Python程序
print'hello ,world'

#3-1 Python中数据类型
print'Learn python in imooc'
print 45678+0x12fd2
print 100<99
print 0xff==255

#3-2 print语句
print 'college','daily','Wiki'
print '100 + 200 =',100+200
print 'hello,python'
print 'hello,','python'
#print ‘hello world’# 哈哈哈哈哈哈

#3-4 python中什么是变量
#变量是用一个变量名表示，变量名必须是大小写英文、数字和下划线（_）的组合，且不能用数字开头
#-*-coding:utf-8-*-
a=10 #赋值a为10#
print a
#-*-coding:utf-8-*-
b=10 #赋值b为10
b=b+2 #计算时先计算语句的右边 b=10所以 10+2
print b

#-*-coding:utf-8-*-
b=10
b= 'iPhone X'
#b= 'iPhone x' #再次赋值b
print b

c='ABC'
d=c
c='DEF'
print d


#-*-coding:utf-8-*-
a = 'imooc' #'''a变为字符串'''
print a

#-*-coding:utf-8-*-
chinese='中文'
print chinese

#-*-coding:utf-8-*-
miao='🐱'
print miao

#等差数列前 1，4，7，10， 前100项的和
x1 = 1
d = 3
n = 100
x100 = x1 + n*d #计算第一百项数值
s = n*x1 +(n *(n-1)* d)/2 #等差数列前N项求和公式 Sn=n*x1+（n*（n-1）*d）／2
print x100
print s


#-*-coding:utf-8-*-
#python入门 3-5 定义字符串#
print "I'm OK"
print 'Learn "Python" in imooc'

print 'Bob said \"I\'m OK\".' #\表示转意 插入之后不代表字符串开始，而代表普通的意思

#\n 表示换行 \t 表示一个制表符  \ 表示 \ 字符本身 #

print 'Python was started in 1989 by "Guido".'
print 'Python is free and easy to Learn.'


#3-6 Python中raw字符串与多行字符串
print r'\(~_~)/ \(~_~)/'
print '\(~_~)/ \(~_~)/'


#print r'''...'''不能表示多行字符串，也不能表示包含'和 "的字符串

print'''Line 1 Line 2 Line 3'''

print'''Line 1
Line 2
Line 3'''

print 'Line 1\nLine 2\nLine 3'

print r'''Python is created by "Guido".
It is free and easy to learn.
Let's start learn Python in imooc!'''

print '\"To be, or not to be\":that is the question.\nwhether it\'s nobler in the mind to suffer.'
print r'''"To be, or not to be":that is the question.
whether it's nobler in the mind to suffer.'''

#3-7 Python中unicode字符串
# -*- coding: utf-8 -*-
print u'''静夜思
床前明月光，
疑是地上霜。
举头望明月，
低头思故乡。'''

#3-8 Python中整数和浮点数
print 1+2+3
print 4*5-6
print 7.5/8+2.1
print (1+2)*3
print (2.2+3.3)/(1.5*(9-0.3))

# -*- coding: utf-8 -*-
#整数和整数还是整数  浮点数和浮点数运算还是浮点数  浮点数和整数运算为浮点数

print 1+2.0 #结果为3.0
print 11/4 #结果为2
print 11%4 #求余数 结果为3
print 11.0/4
print 11/4.0
d s
# -*- coding: utf-8 -*-
print 2.5+10.0/4 #结果为5
print 2.5+10/4   #结果为4.5

#3-9 布尔运算（逻辑运算）
#与运算
True and True   # ==> True
True and False   # ==> False
False and True   # ==> False
False and False   # ==> False
#或运算
True or True   # ==> True
True or False   # ==> True
False or True   # ==> True
False or False   # ==> False
#非运算
not True   # ==> False
not False   # ==> True


a = True
print a and 'a=T' or 'a=F'


a = 'python'
print 'hello,', a or 'world'
b = ''
print 'hello,', b or 'world'
#根据短路法则 第一条为：hello python；第二条为：hello world

#4-1 Python创建list
Classmate=['Michael', 'Bob', 'Tracy']
print Classmate

empty_list = []
#空list

L = ['Michael', 100, True]
#我们完全可以在list中包含各种数据

#4-2 Python按照索引访问list
#索引从 0 开始，也就是说，第一个元素的索引是0，第二个元素的索引是1，以此类推。
L=['Adam', 'Lisa', 'Bart']
print L[0]
print L[1]
print L[2]
#print L[3]#越界

#4-3 Python之倒序访问list
print L[-1]
print L[-2]
print L[-3]
#print L[-4]#越界
# -1 这个索引来表示最后一个元素：

#4-4 Python之添加新元素
#append()为矩阵添加元素，但会把新的元素添加到 list 的尾部。
L = ['Adam', 'Lisa', 'Bart']
L.append('Paul')
print L
#结果['Adam', 'Lisa', 'Bart', 'Paul']

#insert(a,b)  它接受两个参数，第一个参数a是索引号，第二个参数b是待添加的新元素：
L = ['Adam', 'Lisa', 'Bart']
L.insert(0, 'Paul')
print L
#结果['Paul', 'Adam', 'Lisa', 'Bart']

#4-5 Python从list删除元素
#pop()为矩阵删除元素，但会把最后一个元素删除
L = ['Adam', 'Lisa', 'Bart', 'Paul']
L.pop()
'Paul'
print L
#pop()删掉最后一个，并且它还返回这个元素，所以我们执行 L.pop() 后，会打印出 'Paul'。
#如要删掉list中其中某一个，使用pop(a),a代表第n-1号元素

#test
L = ['Adam', 'Lisa', 'Bart', 'Paul']
L.pop()
print L

L = ['Adam', 'Lisa', 'Paul', 'Bart']
L.pop(2)
L.pop(2)
print L

#4-6 Python中替换元素
L = ['Adam', 'Lisa', 'Bart']
L[2] = 'Paul'  #或者L[-1] = 'Paul'
print L

t = ('Adam', 'Lisa', 'Bart')
#tuple用() list[]

 #tuple不能赋值，一旦创建不能修改。  t[0] = 'Paul' 会报错

#4-7 Python之创建tuple
t = (0,1,2,3,4,5,6,7,8,9)
print t

#4-8 Python之创建单元素tuple
#tuple为空
t = ()
print t

t = (1)
print t
#此时的()代表优先级 所以输出为数字1

t = (1,)
print t
#Python 规定，单元素 tuple 要多加一个逗号“,”

t = (1, 2, 3,)
print t
#多元素 tuple 加不加这个额外的“,”效果是一样的

t = ('Adam')
print t
t = ('Adam',)
print t



t = ('a', 'b', ['A', 'B'])
L = t[2]
print L

t = ('a', 'b', ['A', 'B'])
L = t[2]
L[0] = 'X'
L[1] = 'Y'
print t
#tuple虽然不能改变，但如tuple里有list，list是可以改变的

t = ('a', 'b', ('A', 'B'))
#此tuple 不能改变






age = 20
if age >= 18:
    print 'your age is', age
    print 'adult'
print 'END'
#Python代码的缩进规则。具有相同缩进的代码被视为代码块
# if 语句后接表达式，然后用:表示代码块开始。
#如果你在Python交互环境下敲代码，还要特别留意缩进，并且退出缩进需要多敲一行回车


if age < 18:
    print 'teenager'

if not age >= 18:
    print 'teenager'

if age >= 18:
    print 'adult'
else:
    print 'teenager'

#test
if age >= 18:
    print 'adult'
else:
    print 'teenager'


if age >= 18:
    print 'adult'
else:
    if age >= 6:
        print 'teenager'
    else:
        print 'kid'

#要避免嵌套结构的 if ... else ...，我们可以用 if ... 多个elif ... else ...
if age >= 18:
    print 'adult'
elif age >= 6:
    print 'teenager'
elif age >= 3:
    print 'kid'
else:
    print 'baby'

#test
score = 85
if score >=90:
    print 'excellent'
elif score >=80:
    print 'good'
elif score >=60:
    print 'passed'
else:
    print 'failed'

#for循环
L = ['Adam', 'Lisa', 'Bart']
for name in L:
    print name

L = [75, 92, 59, 68]
sum = 0.0
for score in L :
    sum=sum+score
print sum / 4

#while根据表达式判断循环是否结束
N = 10
x = 0
while x < N:
    print x
    x = x + 1

#test 利用while循环计算100以内奇数的和。
x=1
sum=0
while x < 100 and x%2!=0:
    sum=sum+x
    x = x + 1
print sum
#上面的写法 x=2时就终止啦
#下面正确
sum = 0
x = 1
while x < 100:
    sum=sum+x
    x = x + 2
print sum

#break停止语句
sum = 0
x = 1
while True:
    sum = sum + x
    x = x + 1
    if x > 100:
        break
print sum

#计算 1 + 2 + 4 + 8 + 16 + ... 的前20项的和
sum = 0
x = 1
n = 1
while True:
    sum=sum+x
    x=x*2
    n=n+1
    if n > 20:
       break
print sum

#统计平均数
L = [75, 98, 59, 81, 66, 43, 69, 85]
sum = 0.0
n = 0
for x in L:
    sum = sum + x
    n = n + 1
print sum / n

#及格平均数
L = [75, 98, 59, 81, 66, 43, 69, 85]
sum = 0.0
n = 0
for x in L:
    if x < 60:
        continue
    sum = sum + x
    n = n + 1
print sum / n


sum = 0
x = 0
while True:
    x = x + 1
    if x > 100:
        break
    if x % 2 == 0:
        continue
    sum = sum + x
print sum

#多重循 或 嵌套循环
for x in ['A', 'B', 'C']:
    for y in ['1', '2', '3']:
        print x + y

for x in [1,2,3,4,5,6,7,8,9]:
    for y in [1,2,3,4,5,6,7,8,9]:
        if  x<y:
            print x*10+y


d = {
    'Adam': 95,
    'Lisa': 85,
    'Bart': 59
}
len(d)
