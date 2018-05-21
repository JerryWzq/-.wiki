# Lock和synchronized：
1. Lock是一个接口， 而synchronized是java 中的关键字， synchronized是内置的语言实现；
2. synchronized在发生异常时， 会自动释放线程占有的锁， 不会导致死锁现象发生； 而Lock在发生异常时， 如果没有主动通过unLock()去释放锁， 
 则很可能造成死锁现象， 因此使用Lock时需要在finally块中释放锁。
3. Lock可以让等待锁的线程响应中断， 而synchronized不行， 使用synchronized时，等待的线程会一直等待下去，不能够响应中断；
4. 通过Lock可以知道有没有成功获取锁， 而synchronized不行；
5. Lock可以提过对个线程进行读操作的效率。