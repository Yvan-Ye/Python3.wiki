a=[1,2,3]
b=[3,4,5]
zip(a,b)
list(zip(a,b))


for i,j in zip(a,b):
   print(i/2,j*2)



list(zip(a,a,b))

def fun1(x,y):
   return(x+y)


fun2=lambda x,y: x+y


map(fun1,[2],[1])

list(map(fun1,[2,4],[1,8]))