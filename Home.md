## TBDS介绍
腾讯大数据处理套件（Tencent Big Data Suite，TBDS）是基于腾讯多年海量数据处理经验，对外提供的可靠、安全、易用的大数据处理平台。
## 开发手册
#### 开发环境准备
* [开发环境准备](https://github.com/TBDSUDC/tdbs-document/wiki/%E5%87%86%E5%A4%87%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83)
#### TBDS开发必读
* [TBDS开发必读](https://github.com/TBDSUDC/tdbs-document/wiki/TBDS%E5%BC%80%E5%8F%91%E5%89%8D%E5%BF%85%E8%AF%BB)
#### 创建项目
* [创建项目](https://github.com/TBDSUDC/tdbs-document/wiki/%E5%88%9B%E5%BB%BA%E4%B8%80%E4%B8%AAmaven%E9%A1%B9%E7%9B%AE)
* [配置pom.xml](https://github.com/TBDSUDC/tdbs-document/wiki/%E9%85%8D%E7%BD%AEpom.xml)
#### 开发案例
* **数据接入**
    * [TDBus接收接入案例-TBDS411版本](https://github.com/TBDSUDC/tdbs-document/wiki/TDBus%E6%95%B0%E6%8D%AE%E6%8E%A5%E5%85%A5%E5%BC%80%E5%8F%91)
    * [Hippo数据接入案例](https://github.com/TBDSUDC/tdbs-document/wiki/Hippo%E9%A1%B9%E7%9B%AE%E5%BC%80%E5%8F%91)
    * [Kafka数据加入(ps：java消费 Spark streaming消费kafka数据)](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet#downloader)
* **数据处理**
    * [hiveserver2做数据清洗案例](https://github.com/TBDSUDC/tdbs-document/wiki/hiveserver2%E5%81%9A%E6%95%B0%E6%8D%AE%E6%B8%85%E6%B4%97%E6%A1%88%E4%BE%8B)
    * [HDFS日常操作案例](https://github.com/TBDSUDC/tdbs-document/wiki/HDFS%E6%95%B0%E6%8D%AE%E8%AE%BF%E9%97%AE)
    * [spark-sql离线计算案例](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet#other-options)
    * [MR程序处理数据案例](https://github.com/onevcat/Kingfisher/wiki/Cheat-Sheet#prefetch)
* **实时计算**
    * [spark-streaming消费TBDS-Kafka数据案例](https://github.com/TBDSUDC/tdbs-document/wiki/Spark-streaming%E6%B6%88%E8%B4%B9TBDS-kafka%E4%BB%A3%E7%A0%81%E8%AE%B2%E8%A7%A3)
    * [spark-streaming消费Apache-kafka案例](https://github.com/TBDSUDC/tdbs-document/wiki/Spark%E6%B6%88%E8%B4%B9Apache-kafka%E4%BB%A3%E7%A0%81%E7%A4%BA%E4%BE%8B)
    * [Flink消费Tube数据案例](https://github.com/TBDSUDC/tdbs-document/wiki/Flink%E6%B6%88%E8%B4%B9tube%E7%9A%84%E7%A4%BA%E4%BE%8B)