
 
# 创建ElasticSearch Docker镜像
 
## 目录结构

***

目录层1	层2	层3	说明	备注
build/	 	 	 	 
 	Dockerfile	 	 	 
 	build.sh	 	 	 
 	software/	 	 	 
 	 	jdk*.tar.gz	 	 
 	 	elasticsearch-*.tar.gz	ElasticSearch安装包	 
 	plugins/	 	 	 
 	 	analysis-ik.tar.gz	ik中文插件	 
 	 	analysis-pinyin.tar.gz	拼音插件	 
 	 	analysis-smartcn.tar.gz	中文插件	 
 	 	head.tar.gz	前端页面插件	 
 	 	bigdesk.tar.gz	集群监控插件	 
 	conf/	 	 	 
 	 	ik.tar.gz	ik中文词典	 
 	 	 	 	 
 	 	 	 	 
 
## Dockerfile
 
    # 
    FROM docker.gf.com.cn/gf-ubuntu
    # author
    MAINTAINER lihuafeng <lihuafeng@gf.com.cn>
    # vim
    # tools
    RUN apt-get install -y curl
    RUN apt-get install -y unzip
    # ssh
    RUN mkdir /var/run/sshd -p
    EXPOSE 22
    # jdk
    RUN mkdir /usr/local/java -p
    ADD ./software/jdk*.gz /usr/local/java
    ENV JAVA_HOME /usr/local/java/jdk1.7.0_25
    ENV PATH $JAVA_HOME/bin:$PATH
    RUN echo "export JAVA_HOME=$JAVA_HOME" >> /etc/profile
    RUN echo "export PATH=$PATH"  >> /etc/profile

    # elasticsearch
    RUN mkdir /opt/elasticsearch -p
    ADD ./software/elasticsearch*.gz /opt/elasticsearch
    WORKDIR /opt/elasticsearch
    RUN ln -s /opt/elasticsearch/elasticsearch-1.4.0 elasticsearch
    ENV ES_HOME /opt/elasticsearch/elasticsearch
    ENV PATH $ES_HOME/bin:$PATH
    RUN echo "export ES_HOME=$ES_HOME" >> /etc/profile
    RUN echo "export PATH=$PATH"  >> /etc/profile
    # plugins
    ADD ./plugins/analysis*.gz /opt/elasticsearch/elasticsearch/plugins/
    ADD ./plugins/bigdesk*.gz /opt/elasticsearch/elasticsearch/plugins/
    ADD ./plugins/head*.gz /opt/elasticsearch/elasticsearch/plugins/
    # conf
    ADD ./conf/ik*.gz /opt/elasticsearch/elasticsearch/config/
    #
    RUN mkdir /opt/es/data -p
    RUN mkdir /opt/es/work -p
    RUN mkdir /opt/es/logs -p
     
    EXPOSE 9200
    EXPOSE 9300
    WORKDIR /opt
    #
    CMD $ES_HOME/bin/elasticsearch -d && /usr/sbin/sshd && tail -f /etc/hosts
     

 
## 创建脚本
运行脚本即可创建一个docker image：  
$ sh build.sh
    # build.sh
    docker build -t elasticsearch .
 
 
# 启动ElasticSearch镜像实例
## 启动脚本
    # ElsaticSearch's docker image
    docker pull docker.gf.com.cn/elasticsearch
    #
    mkdir -p /opt/es/data
    mkdir -p /opt/es/logs
    mkdir -p /opt/es/work

    port=9200
    transport=9300
    ssh_port=22001
    host_data=/opt/es
    docker_data=/opt/es
    host_conf=/opt/elasticsearch/conf
    docker_conf=/opt/elasticsearch/elasticsearch/config
    name=es-datanode
    image=docker.gf.com.cn/elasticsearch
    docker run -d -p $ssh_port:22 -p $port:$port -p $transport:$transport \ 
    -v $host_data/data:$docker_data/data -v $host_data/logs:$docker_data/logs -v $host_data/work:$docker_data/work \
    -v $host_conf/elasticsearch.yml:$docker_conf/elasticsearch.yml --name $name $image
 
# 分离数据
从上面的脚本中看出，采用了磁盘卷映射的方式来实现数据的分离，即将ElasticSearch产生的数据文件、log文件等从docker container中分离出来，使得docker镜像实例里只包含干净的进程。
具体做法是：
* 在主机上创建目录  
    mkdir -p /opt/es/data
    mkdir -p /opt/es/logs
    mkdir -p /opt/es/work
* 用选项 -v 映射目录，比如：
    -v $host_data/data:$docker_data/data
* 另外，还需在ElasticSearch的配置文件里配置好这些目录的路径。
 
# 分离配置文件
同样地，配置文件也是采用磁盘卷映射的方式来实现分离，使得配置文件存放在host机上，用户可随时修改配置文件，并通过运行新的docker实例来达成新配置生效。
* 配置文件放在host机
      host_conf=/opt/elasticsearch/conf
* 映射到docker
-v $host_conf/elasticsearch.yml:$docker_conf/elasticsearch.yml
 
# 配置文件内容
 
# elasticsearch.yml

    ################################### Cluster ###################################
    # Cluster name identifies your cluster for auto-discovery. If you're running
    # multiple clusters on the same network, make sure you're using unique names.
    #
    cluster.name: genes-cluster
     
    # ...省略
     
    #################################### Paths ####################################
    #path.data: /path/to/data
    path.data: /opt/es/data
    #
    # Can optionally include more than one location, causing data to be striped across
    # the locations (a la RAID 0) on a file level, favouring locations with most free
    # space on creation. For example:
    #
    #path.data: /path/to/data1,/path/to/data2
    # Path to temporary files:
    #
    #path.work: /path/to/work
    path.work: /opt/es/work
    # Path to log files:
    #
    #path.logs: /path/to/logs
    path.logs: /opt/es/logs

    # ...省略
    ################################## analysis ###############################
    #
    #
    index:
        analysis:
            tokenizer:
                my_pinyin:
                    type: pinyin
                    first_letter: "prefix"
                    padding_char: ""
            filter:
                ngram_min_1:
                    max_gram: 10
                    min_gram: 1
                    type: nGram
            analyzer:
                ik:
                    alias: [ik_analyzer]
                    type: org.elasticsearch.index.analysis.IkAnalyzerProvider
                ik_max_word:
                    type: ik
                    use_smart: false
                ik_smart:
                    type: ik
                    use_smart: true
                standard:
                    type: standard
                pinyin_analyzer:
                    tokenizer: my_pinyin
                    filter: [standard, nGram]

 
 
# ElasticSearch集群
 
ElasticSearch集群的部署较为简单便捷。仅需修改配置文件，分别启动各个节点，节点间自动发现，自动选举并组成一个集群。
* 所有节点处在同一局域网段
* ElasticSearch实例监听相同的端口，默认为9200，9300
* 配置相同的cluster.name

## 用Docker组建ES集群的限制条件  
由于Docker的网络机制，docker内部运行环境处在一个新的局域网中，导致不同物理机上的ElasticSearch Docker跑在互相隔离的局域网段。
这时，ES的不能通过multicast发现节点，需通过unicast或者第三方discovery service（EC2, GCE）来发现。
修改ES配置文件：
* publish host设置为host的IP地址
network.publish_host: host1
* 关闭多播发现
discovery.zen.ping.multicast.enabled: false

* 指定其他ES节点所在Host的IP地址和端口
discovery.zen.ping.unicast.hosts: ["host2:9300"]
 
 
# 参考资料
* 【1】http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/index.html
* 【2】http://docs.docker.com/
 
 
