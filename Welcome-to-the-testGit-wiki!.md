Welcome to the testGit wiki!

	git config --global core.autocrlf false
	
	git config --global core.filemode false
	
	git config --global core.safecrlf true
	
	
	Merge remote-tracking branch 'origin/feat-testProjstatus' into feat-testProjstatus
	
	
	git remote -v
	
	git remote add upstrmtestProj git@github.jp.testtest.com:testProj-Q/testProj.git
	
	git fetch upstrmtestProj
	
	git merge upstrmtestProj/testProj-dev
	
	git push origin testProj-dev


ps -aux | grep -i java




在merge回主分支前，在本地做了rebase
1、git fetch origin
2、git rebase -i origin/master
3、选择 s 选项
4、git add
5、git rebase --continue
6、填写 commit message
7、git push origin feature
8、发起mr请求，source branch 为 feature, target branch 为master
9、发现会有冲突


https://www.gulpjs.com.cn/

* autot
  
   Capybara
* HttpAsyncClient的连接池使用
* Kibana

http://go-echo.org/middleware/ecsrf/

ProceedingJoinPoint

https://www.cnblogs.com/HigginCui/p/6309035.html


processon
xmind、axure


https://blog.csdn.net/Enl0ve/article/details/77838376?locationNum=3&fps=1


-spring.profiles.active

https://www.cnblogs.com/sghy/p/6840925.html

npm config set proxy=http://localhost:7001
npm config set registry=http://registry.npmjs.org




https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/


https://howtodoinjava.com/spring-boot/configure-logging-application-yml/

https://blog.csdn.net/YellowsuN_A/article/details/78939149

https://www.cnblogs.com/xingzc/p/5778090.html

http://editor.swagger.io/#

https://www.cnblogs.com/rainmer/p/8926991.html

https://blog.csdn.net/java2000_wl/article/details/8042010

https://www.cnblogs.com/lishijia/p/5897236.html

ps -aux | grep -i java
https://blog.csdn.net/chi1130/article/details/73382427

http://www.leftso.com/blog/111.html

htop(you can filter or collapse / uncollapse all threads under the same process)


nmon

https://www.cnblogs.com/topplay/p/3945013.html

Merge remote-tracking branch 'origin/feat-testtest' into feat-testtest

https://www.cnblogs.com/kidsitcn/p/5339382.html

https://blog.csdn.net/AnJingZuo/article/details/52785539

* ssh -L 6066:remoteip-proxy-an:6066 pcip -Nf

* -Dspring.profiles.active="dev"
* -Dspring.batch.job.names="JobId"  


* java -Djava.security.egd=file:/tt/urandom -Djava.net.preferIPv4Stack=true -XX:+UseG2GC -verbose:gc -Xloggc:/chm/logs
* sudo systemctl

http://man.linuxde.net/systemctl

http://man.linuxde.net/rpm