
# 集群监控与分析 – Bigdesk
Live charts and statistics for Elasticsearch cluster.    
Github地址: https://github.com/lukas-vlcek/bigdesk
## 安装
### 在线安装:
$ <ElasticSearch_HOME>/bin/plugin -install lukas-vlcek/bigdesk/<bigdesk_version>
### 离线安装:
* 从Github上下载源代码包
* $ mkidr <ElasticSearch_HOME>/plugins/bigdesk/_site -p
* 将源代码包的内容解压到目录 <ElasticSearch_HOME>/plugins/bigdesk/_site 

### 使用
在浏览器打开:    
http://10.2.124.210:9200/_plugin/bigdesk/
 

# 集群Web前端 – head
a web front end for an ElasticSearch cluster.
Github地址: https://github.com/mobz/elasticsearch-head
## 安装
安装方法与bigdesk相似：    
 $ sudo elasticsearch/bin/plugin -install mobz/elasticsearch-head

## 使用
在浏览器打开：  
http://10.2.124.210:9200/_plugin/head/
 
# 其他插件
还有许多其他插件，可以在Github上找得到，比如：
* kopf
* marvel
* segmentspy





