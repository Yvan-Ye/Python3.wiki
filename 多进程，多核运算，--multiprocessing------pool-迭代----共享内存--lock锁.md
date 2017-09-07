import multiprocessing as mp

def job(q):
  res = 0
  for i in range(1000):
    res += i+i**2+i**3
  q.put(res)

if _name_=='_main_':
  q=mp.Queue()
  p1=mp.Process(target=job,args=(q,))
  p2=mp.Process(target=job,args=(q,))
  p1.start()
  p2.start()
  p1.join()
  p2.join()
  res1 =q.get()
  res2=q.get()
  print(res1+res2)


----------------------------------------------------------pool------------------------------------------------------------
import multiprocessing as mp

def job(x):
  return x*x

def multicore():
  pool = mp.Pool()
  res = pool.map(job,range(10))
  print(res)
  res = pool.apply_async(job,(10,) )
  print(res.get())
  multi_res=[pool.apply_async(job,(i,) for i in range(10))
  print([res.get() for res in multi_res])

if __name__=='__main__':
  multicore()

--------------------------share memory ---------------------------------------------------------------------------------
import multiprocessing as mp

value =mp.Value('d',1)
array = mp.Array('i',[1,3,4])

-------------------------------lock-----------------------------------------------------------

import multiprocessing as mp
import time

def job(v,num,l):
  l.acquire()
  for _ in range (10):
    time,sleep(0.1)
    v.value +=num
    print(v.value)
  l.release()

def multicore():
  l =mp.Lock()
  v. mp.Value('i',0)
  p1=mp.Process(target=job,arg(v,1,l))
  p2=mp.Process(target=job,arg(v,3,l))
  p1.start()
  p2.start()
  p1.join()
  p2.join()

if __name__ == '__main__':
  multicore()



