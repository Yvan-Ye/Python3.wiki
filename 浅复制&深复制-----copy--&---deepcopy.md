import copy

a=[1,2,3]
b=a
id(a)
id(b)
同一块存储，共同改变

c=copy.copy(a)
第一层列表是不共用同一块，第二层列表是共用同一块内存
d=copy.deepcopy(a)
完全不共用内存，只是复制值

