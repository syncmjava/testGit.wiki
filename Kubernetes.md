* etcd
   1. https://blog.csdn.net/dream_broken/article/details/52671344
   2. https://www.cnblogs.com/skymyyang/p/9067280.html
   3. https://etcd.readthedocs.io/en/latest/index.html
* flannel
   1. https://blog.csdn.net/kikajack/article/details/80427685
   2. https://blog.csdn.net/xxb249/article/details/79967665
* docker
* kube-apiserver
* kube-controller-manager 
* kube-scheduler 
* dns
k8s node节点需要安装：
kubelet 和 kube-proxy

* Kubernetes集群中共使用4台服务器：1台Master节点，3台Node节点，其中etcd/flannel/docker以在yum在线的方式的进行安装，kube-apiserver  kube-controller-manager kube-scheduler kube-proxy以Docker容器的方式运行，
* kubelete和kube-proxy以手动的方式下载可执行文件并编写启动脚本进行安装。

***
* yum localinstall -y docker-engine*
  1. docker-engine-1.12.5-1.el7.centos.x86_64.rpm
  2. docker-engine-selinux-1.12.5-1.el7.centos.noarch.rpm
*
3. exechealthz1.2.tar
4. grafana.tar
5. heapster.tar
6. influxdb.tar
7. kube-dnsmasq1.4.tar
8. kubedns1.8.tar
9. kubernetes-1.4.7.tar.gz

***

1. https://blog.csdn.net/u011641865/article/details/73845460

***
* Kubernetes在CentOS7下二进制文件离线安装
1. https://blog.csdn.net/qq_36349607/article/details/52987167

***
* kubernetes 1.8 单机部署
1. https://yq.aliyun.com/articles/523821?spm=5176.10695662.1996646101.searchclickresult.2171605cGdi1OL

***
* flanneld
1. https://segmentfault.com/a/1190000014939121?utm_source=index-hottest

***
* kubeadm
1. https://blog.csdn.net/u012570862/article/details/80150988

***
* Kubernetes-应用部署问题定位和处理
1. https://www.kubernetes.org.cn/4354.html
*
***
* kubernetes集群安装配置
1. http://blog.51cto.com/wwdhks/2154711  [ok]
2. https://blog.csdn.net/real_myth/article/details/78719244
3. https://m.aliyun.com/yunqi/articles/79486
4. https://www.cnblogs.com/zhenyuyaodidiao/p/6501434.html
5. https://blog.csdn.net/running_free/article/details/78388948
6. https://blog.csdn.net/u014042372/article/details/80582287
7. https://www.cnblogs.com/CloudMan6/p/8667779.html
8. kubectl describe pod PodName
9.k8s 安装报错details: (open /etc/docker/certs.d/registry.access.redhat.com/redhat-ca.crt: no such file or
    1. https://blog.csdn.net/qq_15206589/article/details/81513178

10. http://blog.51cto.com/ylw6006/2071845
11. alias kubectl=" kubectl -s http://192.168.196.133:8080"

***
* 搭建docker私有仓库，建立k8s集群 [实用]
    1. https://www.cnblogs.com/djhull/archive/2016/12/02/6125130.html
* Sidecar原理分析
    1. https://blog.csdn.net/chengqiuming/article/details/80860822

***
* 50+ Useful Kubernetes Tools
  1. https://caylent.com/50-useful-kubernetes-tools/
***

* k8s
  1. https://www.kubernetes.org.cn/4256.html
  2. https://blog.csdn.net/carter115/article/details/50986531
  3. https://qiita.com/mihirat/items/ebb0833d50c882398b0f
  4. https://kubernetes.io/docs/tasks/tools/install-kubectl/#configure-kubectl
  5. https://blog.csdn.net/liumiaocn/article/details/73913597
  6. https://yq.aliyun.com/articles/221687
  7. https://blog.csdn.net/nklinsirui/article/details/80581286#centos-rhel-fedora
  8. https://blog.csdn.net/u011394397/article/details/54584819

***
kubectl
* https://www.oschina.net/question/2601623_2159584
* https://yq.aliyun.com/articles/149595
* https://www.cnblogs.com/HCT118/p/5792244.html

***
* https://www.cnblogs.com/craigtaylor/archive/2019/06/04/10971231.html

***
window10 docker for desktop
* https://www.cnblogs.com/anhaogoon/p/11743389.html
access-control
* https://github.com/kubernetes/dashboard/tree/master/docs/user/access-control#authorization-header

* https://learnk8s.io/
* https://learnk8s.io/troubleshooting-deployments