

# 快速安装
## 安装JDK
略 
## 下载
https://download.elasticsearch.org/elasticsearch/elasticsearch/elasticsearch-1.3.2.tar.gz
## 解压并运行

`tar xvzf elasticsearch-1.3.2.tar.gz`      
`cd elasticsearch-1.3.2/bin`  
`./elasticsearch`  

# 配置
## 环境变量
可通过环境变量控制ES在JVM运行的参数。其中一个重要的JVM参数是堆内存大小：ES_HEAP_SIZE （等效于ES_MIN_MEM和ES_MAX_MEM设置相同的值）。
一般地，这个值设置为越大越好。
## 系统配置
### 文件描述符
Linux默认进程最大打开文件句柄数较小，需要增加至32k或64k。在系统配置文件/etc/security/limits.conf中添加：  
查看进程最大打开文件句柄数的命令：  
$ limit -n
(重新登录shell可使得配置生效)

### 虚拟内存
ES为了提供操作文件的效率，使用了mmap，读写文件就像操作内存一样，而不需在用户、内核空间间拷贝数据。增加mmap的允许数量，在系统配置文件/etc/sysctl.conf最后添加：  
vm.max_map_count = 262144  
执行命令使得配置生效：  
$ sysctl -p  

### 内存设置
内存swap会影响ES的效率。所以可以选择屏蔽swap或者锁住部分内存空间，以保障效率。
其中一种做法是：
在ES的配置文件config/elasticsearch.yml中设置：  
bootstrap.mlockall: true  
在这之前可能需要：  
1）不限制锁定内存大小  
$ ulimit -l unlimited  
2）临时目录有可执行权限，目录一般是/tmp  
查看mlockall是否生效的方法：    
curl   http://localhost:9200/_nodes/process?pretty  
## ES配置
配置文件  
ES_HOME/config/elasticsearch.yml  
一些常见的配置  
1）日志、数据、插件的路径           
`path.logs: /path/to/logs`  
`path.data: /path/to/data`  
`path.plugins: /path/to/plugins`  

2）集群名称  
cluster.name: my-es-cluster-name  
 
## log配置
配置文件  
ES_HOME/config/logging.yml  
 
# 参考资料
http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/setup-configuration.html
 
 