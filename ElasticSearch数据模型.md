
 
# 数据的索引与类型
数据说明	  index	type  
新闻类资讯 geninfo news
 	 	 	 
 
 
# 数据结构的定义与映射模型
 
    {
        "news":{
            "_all":{
                    "indexAnalyzer": "ik",
                    "searchAnalyzer": "ik"
            },
            "properties":{
                "category":{"type":"string", "store":true, "index":"not_analyzed"},
                "title":{
                    "type":"string",
                    "store":true,
                    "index":"analyzed",
                    "null_value":"",
                    "indexAnalyzer": "ik",
                            "searchAnalyzer": "ik"
                    },
                        "subTitle":{
                    "type":"string",
                    "store":true,
                    "index":"analyzed",
                    "null_value":"",
                    "indexAnalyzer": "ik",
                            "searchAnalyzer": "ik"
                    },
                        "abst":{
                    "type":"string",
                    "store":true,
                    "index":"analyzed",
                    "null_value":"",
                    "indexAnalyzer": "ik",
                            "searchAnalyzer": "ik"
                    },
                    "content":{
                    "type":"string",
                    "store":true,
                    "index":"analyzed",
                    "null_value":"",
                    "indexAnalyzer": "ik",
                            "searchAnalyzer": "ik"
                    },
                        "author":{"type":"string", "store":true, "index":"not_analyzed"},
                        "org":{"type":"string", "store":true, "index":"not_analyzed"},
                        "media":{"type":"string", "store":true, "index":"not_analyzed"},
                        "publishAt":{"type":"date", "store":true},
                        "updateAt":{"type":"date", "store":true},
                        "createAt":{"type":"date" , "store":true},
                        "meta":{
                            "properties":{
                                    "annex":{
                                            "type":"nested",
                                                 "properties":{
                                                    "originId":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "uri":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "name":{
                                                        "type":"string",
                                                        "store":true,
                                                        "index":"analyzed",
                                                        "null_value":"",
                                                        "indexAnalyzer": "ik",
                                                        "searchAnalyzer": "ik"
                                                      },
                                                     "format":{"type":"string", "store":true,"index":"not_analyzed"},
                                                     "publishAt":{"type":"date", "store":true},
                                                    "updateAt":{"type":"date", "store":true},
                                                    "createAt":{"type":"date", "store":true},
                                                    "meta":{
                                                            "type":"object"
                                                     }
                                                 }
                                    },
                                    "secu":{
                                        "type":"nested",
                                            "properties":{
                                                    "secuCode":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "secuType":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "exchange":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "code":{"type":"string", "store":true, "index":"not_analyzed"},
                                                    "name":{"type":"string", "store":true, "index":"analyzed"},
                                                    "meta":{
                                                            "properties":{
                                                                    "eventDirect":{"type":"long", "store":true},
                                                                    "eventStrong":{"type":"double", "store":true}
                                                            }
                                                    }
                                            }
                                    },
                                    "source":{"type":"string", "store":true, "index":"not_analyzed"},
                                    "family":{"type":"string", "store":true, "index":"not_analyzed"},
                                    "originId":{"type":"string", "store":true, "index":"not_analyzed"},
                                    "score":{"type":"double", "store":true}
                            }
                        }
            }
        }
    }
     
 
 
 
 