* https://knowledge.sakura.ad.jp/13265/

* swarm
  1. https://docs.docker.com/get-started/part4/#set-up-your-swarm
  2. http://yum.oracle.com/getting-started.html
  3. https://www.jianshu.com/p/25c529e3a3e6

* 常用命令
1. https://blog.csdn.net/yufei_java/article/details/78739667
* 阿里云Docker加速器
1. https://blog.csdn.net/u010716706/article/details/60962061

* sudo /sbin/vboxconfig
1. yum install gcc
2. sudo yum install "kernel-devel-uname-r == $(uname -r)"
3. https://blog.csdn.net/jiekou0376/article/details/80454808
4. https://blog.csdn.net/xjj1314/article/details/76697161

* run mysql image
  1. https://blog.csdn.net/xiaolyuh123/article/details/72629300
  2. 
  ```
   $ docker run --name some-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.6
   $ docker run --name some-mysql -p 3306:3306 -v /mysql/data:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.6
   $ sudo docker cp /root/xxx cae7ffe12ca5:/root/xxx
   $ docker exec -it some-mysql bash
   $ mysql -uroot -p123456
   mysql> CREATE USER 'test'@'localhost' IDENTIFIED BY 'test_0066';
   mysql> GRANT ALL PRIVILEGES ON  test.* TO 'test'@'localhost';
   $ mysql -utest -ptest_0066 test< /root/xxx/xxx.dump

  ```
* Docker镜像和容器的理解
  1. http://dockone.io/article/783
  2. https://blog.csdn.net/xfyimengweima1314/article/details/79046873
  3. https://www.cnblogs.com/adolfmc/p/7109342.html
  4. https://blog.csdn.net/nzyalj/article/details/79177291
* oracle镜像
  1. https://blog.csdn.net/zwx521515/article/details/77982884
  2. https://blog.csdn.net/qq_38380025/article/details/80647620
  3. https://hub.docker.com/r/mritschel/oracle12cr2_base/
  4. https://blog.csdn.net/ericleiy/article/details/78853519
  5. https://hub.docker.com/r/sath89/oracle-12c/
  6. https://blog.csdn.net/ericleiy/article/details/78853519
* 不足
  1. http://tekitoh-memdhoi.info/views/734

***
* https://blog.csdn.net/u012160319/article/details/81111289


***
1. https://www.cnblogs.com/sparkdev/p/9573248.html

***
https://www.cnblogs.com/LUA123/p/11428113.html
docker inspect <image id>