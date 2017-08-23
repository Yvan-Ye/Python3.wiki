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
