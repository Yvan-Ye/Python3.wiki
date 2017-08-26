import threading

def thread_job():
  print('this is an added thread,number is %s' % threading.current_thread())

def main():
  added_thread=threading.Thread(target=thread_job)
  added_thread.start()
  print(threading.active_count())
  print(threading.enumerate())
  print(threading.current_thread())

if _name_=='_main_':
  main()


----------------------------------------------------------------------------------------------------------------
import threading
import time
def thread_job():
  print('t1 start\n')
  for i in range(10):
     time.sleep(0.1)
  print('t1 finish\n')

def t2_job():
  print('t2 start\n')
  print('t2 finished\n')
def main():
  added_thread= threading.Thread(target=thread_job, name='t1')
  thread2= threading.Thread(target=t2_job,name= 't2')
  added_thread.start()
  thread2.start()
  thread2.join()
  print('all done')

if _name_=='_main_':
  main()


--------------------------------------------------------------------------------------------------------------------------
import threading
import time
from queue import Queue

def job(l,q):
	for i in range(len(l)):
		l[i] = l[i]**2
	q.put(l)

def multithreading():
	q = Queue()
	threads = []
	data = [[1,2,3],[3,4,5],[5,6,7]]
	for i in range(3):
		t = threading.Thread(target= job, args=(data[i],q))
 		t.start()
		threads.append(t)
	for thread in threads:
		thread.join()
	results =[]
	for _ in range(3):
		results.append(q.get())
	print(results)

if _name_ == '_main_' :
	multithreading()








