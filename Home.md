Welcome to the reids-note wiki!
# redis模块
## redis数据结构
### dict
### zlist
### 跳表
### 链表
## redis网络模型
[redis事件循环](https://draveness.me/redis-eventloop)
### 多路复用技术 select/poll/epoll
#### blocking/no-blocking sync/async
#### 多路复用概念
#### 内核态/用户态文件拷贝
#### 三者之间的差异,三者优缺点.写三者demo 
#### select/poll实现细节
[select实现](http://zhangyafeikimi.iteye.com/blog/248815)
#### epoll实现细节
### redis reactor模式
#### 什么是reactor模式