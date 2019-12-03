# functools
## functools.partial
使用场景：

函数的partial应用
典型的，函数在执行时，要带上所有必要的参数进行调用。然后，有时参数可以在函数被调用之前提前获知。这种情况下，一个函数有一个或多个参数预先就能用上，以便函数能用更少的参数进行调用。

便于理解
```
import functools
def add(a, b):

return a + b

add(4, 2)

6

plus3 = functools.partial(add, 3)  // 带上add函数的必输参数的稳定值，形成新的function plus3, 当add的一个参数稳定是3的时候，plus3这边只需要提供另一个参数就OK了。


plus5 = functools.partial(add, 5)

plus3(4)

7

plus3(7)

10

plus5(10)

15
```
# logging
## logging.basicConfig
```
import logging

logFile = os.path.dirname(os.path.realpath(__file__)) + '/loadImage.log'  
-- 定义log的格式，以及logging的level，输出到logFile中。
logging.basicConfig(level=logging.INFO,
                    format='%(asctime)s %(name)-12s %(levelname)-8s %(message)s',
                    datefmt='%m-%d %H:%M', filename=logFile, filemode='w')
-- 定义输出到console的log的格式及log level
console = logging.StreamHandler()
console.setLevel(logging.INFO)
formatter = logging.Formatter('%(levelname)-8s %(message)s')
console.setFormatter(formatter)
logging.getLogger('').addHandler(console)
```

## log的基本使用规范：
reference: https://www.cnblogs.com/yyds/p/6901864.html

```
CRITICAL 50 当发生严重错误，导致应用程序不能继续运行时记录的信息

ERROR 40 由于一个更严重的问题导致某些功能不能正常运行时记录的信息

WARNING 30 当某些不期望的事情发生时记录的信息（如，磁盘可用空间较低），但是此时应用程序还是正常运行的

INFO 20  信息详细程度仅次于DEBUG，通常只记录关键节点信息，用于确认一切都是按照我们预期的那样进行工作

DEBUG 10 最详细的日志信息，典型应用场景是 问题诊断

NOTSET 0

logging 执行时输出大于等于设置的日志级别的日志信息，如设置日志级别是 INFO，则 INFO、WARNING、ERROR、CRITICAL 级别的日志都会输出。

开发应用程序或部署开发环境时，可以使用DEBUG或INFO级别的日志获取尽可能详细的日志信息来进行开发或部署调试；应用上线或部署生产环境时，应该使用WARNING或ERROR或CRITICAL级别的日志来降低机器的I/O压力和提高获取错误日志信息的效率。日志级别的指定通常都是在应用程序的配置文件中进行指定的。
```
# multiprocessing
## multiprocessing.pool
https://www.cnblogs.com/lxmhhy/p/6052167.html
real code in work: 使用进程池
```
 p = Pool(len(ImagesSet))
 downloading=partial(downloadImages, registryhost=parsed.sourceRegistry, organization=parsed.sourceOrgname, retry=3)
 p.map(downloading, ImagesSet) 
```

basic usage
```
#!/bin/env python
from multiprocessing import Process
import os
import time

def run_proc(name):
    time.sleep(3)
    print 'Run child process %s (%s)...' % (name, os.getpid())

if __name__=='__main__':
    print 'Parent process %s.' % os.getpid()
    processes = list()
    for i in range(5):
        p = Process(target=run_proc, args=('test',))
        print 'Process will start.'
        p.start()
        processes.append(p)
    
    for p in processes:
        p.join()
    print 'Process end.'
```

区别主要是 apply_async和 apply函数，前者是非阻塞的，后者是阻塞。可以看出运行时间相差的倍数正是进程池数量

阻塞版本：
阻塞的含义： 
阻塞是进程在等待某种资源,但是不能马上得到，必须等待别的进程释放资源才能继续，属于被动无法得到时间片，内核就切换其它进程运行。

```
#!/bin/env python

import multiprocessing
import time

def func(msg):
    print "msg:", msg
    time.sleep(3)
    print "end"

if __name__ == "__main__":
    pool = multiprocessing.Pool(processes = 3)
    for i in xrange(3):
        msg = "hello %d" %(i)
        pool.apply(func, (msg, ))      

    print "Mark~ Mark~ Mark~~~~~~~~~~~~~~~~~~~~~~"
    pool.close()
    pool.join()    # behind close() or terminate()
    print "Sub-process(es) done."
```
# Exceptions
## 基本使用
```
>>> while True:
...     try:
...         x = int(input("Please enter a number: "))
...         break
...     except ValueError:
...         print("Oops!  That was no valid number.  Try again...")
...
```
主动抛出异常
`raise Exception("Failed to tag image ",targetImageFullName)`

